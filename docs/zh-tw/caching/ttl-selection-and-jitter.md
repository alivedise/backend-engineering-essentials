---
id: 9010
title: TTL 選擇、抖動與機率式提前過期
state: draft
slug: ttl-selection-and-jitter
---

# [BEE-9010] TTL 選擇、抖動與機率式提前過期

:::info
TTL 看起來像效能設定，實際上決定正確性。它框住儲存層寫入與快取失效之間的陳舊窗口，決定同一秒內有多少鍵同時過期，也決定後端看到的是平滑的刷新負載還是同步的懸崖。Jitter 把懸崖攤平；機率式提前過期則縮小單一熱鍵的懸崖。
:::

## 背景

實務上挑 TTL 像挑期限。五分鐘感覺安全。十分鐘感覺慷慨。一小時感覺可疑。這個數字其實是陳舊預算：從寫入者更新儲存層到快取得知變更之間，讀取者最多會看到多久的舊值。

TTL 也會讓鍵的過期時間彼此同步。同一秒被寫入的 N 個鍵會在同一秒過期；原本穩定吸收五分鐘流量的快取瞬間停止吸收。[BEE-9005](cache-stampede-and-thundering-herd.md) 概述了六種緩解機制。本文深入其中兩種（jitter、XFetch），把 TTL 視為正確性決策，並對照 HTTP 與 DNS 協定層中反映相同取捨的 freshness 機制。

相鄰的操作槓桿：[BEE-9002](cache-invalidation-strategies.md) 把 TTL 當成一致性的 fallback 機制處理、[BEE-9009](negative-caching.md) 處理負向 TTL 的大小（以正向 TTL 為參照）、[BEE-9006](http-caching-and-conditional-requests.md) 處理 `Cache-Control` 與 `Age`、[BEE-9001](caching-fundamentals-and-cache-hierarchy.md) 介紹本文所特化的 TTL 概念。

## TTL 作為正確性決策

快取在時間 `T` 儲下一個觀察到的值。`T+δ` 的讀取者拿到的就是被快取的那份；儲存層的更新可能落在 `(T, T+δ)` 任何一點。TTL 限制 `δ`。庫存量的 5 分鐘 TTL 意味著顧客看到的數字最多可能過時 5 分鐘。選那個數字，就是選可接受的陳舊程度。

大小問題變成「陳舊讀取能忍多久？」商品標題可能是一小時。閃購情境下的庫存量可能是 2 秒。帳戶餘額是零，那它就不該放進快取。

兩條大小啟發法。第一，把 TTL 綁在觀察到的變更頻率上。若某個鍵大約每小時寫入一次，幾分鐘的 TTL 代表每次寫入後，讀取者最多只會在這幾分鐘內看到舊值；TTL 若接近一小時，多數快取讀取都可能是舊值。第二，把 TTL 對齊它必須回應的商業事件：整點上架的定價變更要讓條目在整點過期，避免舊價格在整點之後仍被提供；會讓計算快取失效的部署要設成比部署節奏短的 TTL，這樣即使失效事件掉了，最壞情況的陳舊讀取仍被下一次部署限制住。

TTL 也是後盾。事件驅動失效失敗時（message bus 延遲、事件掉包、consumer 設錯），TTL 是陳舊程度的上限。只做 invalidation-on-write、不配 TTL 的團隊，一旦失效失敗，陳舊時間就沒有上限；同時配上 24 小時 TTL 與事件驅動路徑，就把陳舊時間限制在一天內。

## Jitter：防止同步過期

N 個鍵共用同一個過期時間，N 個就會同時 miss。快取預熱作業、批次匯入、部署時預抓腳本都會製造這個形狀：腳本在一秒內以 `SET key value EX 300` 寫下 50,000 個鍵，五分鐘後同一秒看到 50,000 次 miss。

Jitter 把懸崖攤平。每個鍵的 TTL 從一個小的隨機區間抽取：

```
effective_ttl = base_ttl + uniform(-jitter_range, +jitter_range)
```

base TTL 的 5-20% 可以當作起點；沒有標準規定這個範圍。在 `base_ttl=300`、`jitter_range=30` 下，50,000 個鍵的過期會從 1 秒攤成 60 秒；峰值刷新率下降約 60 倍。

AWS Architecture Blog 的〈Exponential Backoff and Jitter〉在重試情境中比較 full、equal 與 decorrelated 三種 jitter，推理相同：加入隨機性，可以把同步尖峰變成大致穩定的速率。

TTL jitter 的問題更簡單：每個鍵在寫入時抽一次，範圍很小。`base + uniform(0, jitter_range)`不會縮短 TTL，但最壞情況的陳舊時間會增加 `jitter_range`；對稱的 `±jitter_range` 讓平均值維持在 `base_ttl`，最壞情況相同。兩種變體都能攤開同步過期。

調整範圍。如果寫入本來就分散在數十秒內，小範圍就夠。部署預熱或排程批次讓寫入集中在一秒內時，適合較大的範圍。最長的有效 TTL（`base_ttl + jitter_range`）MUST 落在陳舊預算內，最短的有效 TTL 則 MUST 長到足以讓快取吸收負載。

Jitter 處理同步寫入的形狀。單一熱鍵只有一個過期時刻，在那一刻所有並行請求仍全部 miss；那個情境要用 [BEE-9005](cache-stampede-and-thundering-herd.md) 的 stampede 緩解機制（mutex、singleflight、XFetch、stale-while-revalidate）。Jitter 與單鍵 stampede 防護處理的是不同問題。

## 機率式提前過期（XFetch）

Vattani、Chierichetti、Lowenstein（〈Optimal Probabilistic Cache Stampede Prevention〉，VLDB 2015）針對單一熱鍵縮小過期懸崖的方式，是讓一部分刷新提前發生。每次讀取做一次隨機抽樣；如果抽樣越過一個隨著到期逼近而升高的門檻，讀取者就立刻刷新而不等過期。那個門檻會被重算成本加權，因此昂貴的重算會更早觸發，後端只會看到少數重疊的重算，不會每個等待中的讀取者各觸發一次。

決策規則（論文 Figure 3，此處採用 Wikipedia〈Cache stampede〉的寫法）：

```
if (!value || (time() - delta * beta * log(rand(0, 1))) >= expiry) {
  recompute()
}
```

- `delta` -- 上次實際重算花的時間，和值一起存。
- `beta` -- 調整常數，預設 `1.0`。
- `log(rand(0, 1))` -- 介於 `(0, 1]` 的均勻隨機數的自然對數，不會是正值；減掉 `delta * beta * log(U)` 等於把比對點往前推。偏移量的期望值隨 `delta` 放大，所以昂貴的重算會更早觸發。
- `expiry` -- 絕對過期時間戳。

論文證明，從指數分佈抽取提前量在漸近意義下是最優的：在提前量同樣短的條件下，其他分佈無法讓 stampede 明顯更小。採用預設的 `beta = 1` 時，論文給出繁忙鍵的 stampede 期望值約為 2.4 個行程，不隨讀取者數量增加。`beta` 越大，重疊重算越少，但刷新越早；`beta` 越小則相反。

**替自己的鍵估算數字。** 假設某個鍵的讀取是每秒 `r` 次的 Poisson 過程。到期前 `t` 秒抵達的讀取，觸發刷新的機率為 `e^(-t / (beta * delta))`。對整個窗口積分可得三個結果，這些是本文的推導，並非引自論文：

- 到期前沒有任何讀取觸發刷新、第一次刷新就是硬性 miss 的機率為 `e^(-r * beta * delta)`。
- 當 `r * beta * delta` 明顯大於 1 時，第一次刷新大約發生在到期前 `beta * delta * (ln(r * beta * delta) + 0.58)` 秒。
- 在這類繁忙鍵上，第一次重算完成前開始的重算次數（含第一次）期望值為 `e^(1/beta)`：`beta = 1` 時約 2.7，2 時約 1.6，4 時約 1.3，0.5 時約 7.4。`beta = 1` 的結果略高於論文的 2.4。

提前量與重算時間成正比，對讀取速率只呈對數成長，而且與 TTL 無關。

```python
import math, random, time

def read_xfetch(key, recompute_fn, ttl_seconds, beta=1.0):
    entry = cache.get_with_metadata(key)  # {value, expiry, delta}
    now = time.time()

    if entry and now - entry["delta"] * beta * math.log(1.0 - random.random()) < entry["expiry"]:
        return entry["value"]

    start = time.time()
    value = recompute_fn()
    delta = time.time() - start
    cache.set_with_metadata(key, value, expiry=time.time() + ttl_seconds, delta=delta)
    return value
```

`r * beta * delta` 是一次重算期間抵達的讀取數再乘上 `beta`。這個值至少約為 3 時，XFetch 才能發揮作用，此時硬性 miss 的機率不超過 5%。以每秒 100 次讀取、重算 150 ms 的鍵為例，乘積為 15，第一次刷新大約發生在到期前 0.5 秒，也就是 300 秒 TTL 的最後 0.2%。對每分鐘 1 次讀取的鍵，抽樣在過期前幾乎不會觸發；改用 singleflight 或 mutex。

依情境調整：

- **預設（`beta = 1`）** -- 作者的預設值；高讀取速率下約有二到三次重疊重算。
- **昂貴重算（`beta = 2` 到 `4`）** -- 提前量至少增加相同倍數；重疊重算降到約 1.6 與 1.3 次。
- **低 `beta`（0.5 或更低）** -- 刷新更接近到期點；`beta = 0.5` 時約有 7 次重疊重算。只適合便宜到可以重疊執行的重算。

XFetch 與 jitter 可以疊加：jitter 處理 N 鍵的同步寫入形狀，XFetch 處理單一熱鍵的 stampede。兩種形狀都有的團隊兩者都套用。

## 依變動性調整的 Adaptive TTL

變動性因鍵而異。商品標題一季更新一次；同一項商品的庫存量每結帳更新一次。對兩者套用同一個 TTL 會在標題上浪費命中、在庫存上產生陳舊讀取。

Adaptive TTL 依每個鍵的觀察或宣告變更率來決定過期時間。兩種實作：

**Declared volatility。** 寫入者在每筆紀錄標上 `volatility_class`（`static`、`slow`、`volatile`、`hot`）；快取層把 class 映射到 TTL（1 小時、10 分鐘、1 分鐘、10 秒）。鍵的 TTL 只在其 class 變更時才變。

**Observed volatility。** 快取維護 inter-write 間隔的指數移動平均（EMA），並把 TTL 設為當前 EMA 的某個比例（例如 30%）。每秒變更一次的鍵收斂到 ~300ms；每天變更一次的鍵收斂到 ~7 小時。成本：每次更新一次 bookkeeping 寫入加上每鍵狀態。

Observed 下，繁忙鍵的 TTL 可能崩向零，快取不再吸收負載。Adaptive TTL MUST 設下獨立於觀察間隔的下限（例如 100ms-1s），也 MUST 設上限，讓少寫鍵不會累積無上限陳舊。

DynamoDB DAX 在函式庫層展示了 declared volatility 的樣貌：item cache 預設 5 分鐘 TTL，透過 `record-ttl-millis` 與 `query-ttl-millis` 參數與 query cache 的 5 分鐘 TTL 分開設定。操作者為 item 讀取與 query 結果分別挑 TTL，對齊各自的變更率。

## 協定層 freshness：HTTP 與 DNS

HTTP 與 DNS 在協定層對 TTL 使用同一套框架。

**HTTP。** RFC 9111 §4.2 把 freshness lifetime 定義為「回應產生到過期」之間的時間長度。§4.2.1 給出優先順序：共用快取優先看 `s-maxage`、接著 `max-age`、接著 `Expires - Date`、最後 heuristic。§4.2.2 把 heuristic freshness 限制為「some fraction of the interval since that time. A typical setting of this fraction might be 10%」，綁在 `Last-Modified` 上。`Age` 回應標頭攜帶「the cache's estimate of the number of seconds since the origin server generated or validated the response」，下游快取不必再問來源就能算出剩餘 freshness。`s-maxage` 覆蓋 `max-age` 的模式，讓操作者對 CDN 發較長的共用 TTL，同時把瀏覽器端的私有 TTL 留得較短。來源端 jitter 的套路相同：一批回應可能帶略微不同的 `max-age` 值，避免 CDN 同步過期。

**DNS。** 每筆紀錄帶一個以秒為單位的正向 TTL；否定答覆用 RFC 2308 的 SOA MINIMUM 欄位（見 [BEE-9009](negative-caching.md)）。正向 TTL 沿用同一套陳舊預算：部署時可能變的紀錄要短 TTL，一年變一次的紀錄可以長。本文引用的 DNS 規格沒有定義 XFetch 的對應機制。

Memcached 的 `exptime` 有個陷阱：數值不超過 30 天（`60*60*24*30 = 2592000` 秒）時，解讀為「從現在起多少秒」，超過時解讀為絕對 Unix epoch。團隊想設定 1000 小時的 TTL 而送出 `set key 0 3600000 <bytes>`，實際寫下的是 1970 年就過期的條目。相對值應維持在 30 天以內，需要更長時間時直接傳絕對 Unix 時間戳。Redis 的 `EX` 選項沒有這種切換，永遠是相對秒數。

## 視覺化

```mermaid
flowchart LR
    Now[Now: time = t]
    Expiry["Expiry: time = t + TTL"]
    Read[Read arrives]
    Draw["Draw U ~ uniform(0,1]<br/>compute d*beta*ln(U)"]
    Gate{"now - d*beta*ln(U)<br/>>= expiry?"}
    Serve[Serve cached value]
    Refresh[Refresh now<br/>re-cache with new TTL]

    Read --> Draw --> Gate
    Gate -- "no (most of the TTL)" --> Serve
    Gate -- "yes (probability rises as<br/>time approaches expiry)" --> Refresh
    Now -.-> Expiry
```

## 範例

商品推薦快取擋在一個每次計算 ~150ms 的推薦服務前面。團隊用 Redis、5 分鐘 base TTL。尖峰時段，~10,000 個熱門商品鍵每個每秒被讀 5-20 次，另有一個首頁鍵每秒被讀 1,000 次。

一次未加防護的部署在 2 秒的預熱窗口內把全部 10,000 個鍵填進快取。5 分鐘後，10,000 個鍵在同樣的 2 秒內同時過期；推薦服務在預期 ~33 RPS 的基準上看到 ~5,000 RPS 的尖峰，tail latency 隨之升高。

修正方式疊加兩層機制。寫入時 jitter 把每個鍵的 TTL 設成 `300 + uniform(-30, +30)` 秒，過期範圍從 2 秒擴大到約 62 秒，峰值刷新率降到 ~160 RPS。每次刷新都會重新抽取偏移量，所以後續週期會越來越分散，逐漸接近 ~33 RPS 的基準。XFetch 處理的是單一鍵的重疊重算，不會改變整體刷新率。首頁鍵若毫無協調地過期，會產生約 150 次重疊重算（每秒 1,000 次讀取、持續 150 ms）；使用 `beta = 1` 時期望值約為 2.7 次，並在到期前約 0.8 秒開始。XFetch 對一般鍵的幫助較小：每秒 20 次讀取時，仍有 5% 的窗口以硬性 miss 結束；每秒 5 次讀取時則有 47%。這些鍵在到期時原本就只有約二到四次重疊重算，所以團隊改用 singleflight 處理。帳戶餘額查詢不套用這兩個機制，因為陳舊預算是零，根本不進快取。

上述數字由前面的公式算出，並與模擬結果相符。模擬每種情況各跑 20,000 個到期窗口（Poisson 到達、TTL 300 秒、重算固定 150 ms）：每秒 5 次讀取的硬性 miss 率為 47%，每秒 20 次為 5%；每秒 100 次與 1,000 次讀取的重疊重算皆為 2.7 次。

## 最佳實踐

- **MUST** 設定正向 TTL，讓可觀察到的陳舊時間落在團隊願意承擔的窗口內。協定層 TTL（HTTP `max-age`、DNS 紀錄 TTL 與 SOA MINIMUM）也適用同一規則。
- **SHOULD** 在大量鍵同時寫入時加上 jitter，避免它們同時過期。
- **MAY** 對重算昂貴的熱鍵使用機率式提前過期（XFetch）。從作者預設的 `beta = 1` 開始；想減少重疊重算時調高，代價是更早刷新。
- **SHOULD** 在事件驅動失效之外保留 TTL，避免遺失一次事件就讓條目永遠陳舊。

### 常見錯誤

1. **大量填充時每個快取條目使用相同 TTL。** 預熱腳本把 50,000 個鍵設為 `EX 300`；5 分鐘後它們在同一秒全部過期，後端吸收 50,000 次 miss 的突發。寫入時套 jitter：每鍵 5-20% 的隨機偏移，把懸崖變成攤開。

2. **昂貴重算上把 XFetch `beta` 設得太低。** 團隊選 `beta=0.3`，希望不要太早刷新。在 2 秒重算、每秒 1 次讀取的情況下，55% 的窗口直到過期都沒有提前刷新，`beta=1` 時則為 14%。在更繁忙的鍵上，重疊重算的期望值會升到約 28 次。預設用 `beta=1`；重算昂貴、重疊工作會壓垮後端時再往上調。

3. **Memcached `exptime` 超過 30 天。** `set key 0 7776000 <bytes>`（90 天）被解讀成落在 1970 年的絕對 Unix 時間戳；條目在寫入當下就已過期。相對值應維持在 `2592000` 秒以內，或對更長 horizon 傳入絕對 Unix epoch。

4. **把 TTL 當效能旋鈕。** 團隊把 TTL 從 5 分鐘拉長到 2 小時，因為「命中率上升」。陳舊窗口也變成原來的 24 倍；使用者打開商品頁看到的是 100 分鐘前的價格。TTL 延長 MUST 以團隊願意承擔的陳舊窗口為準。命中率是下游指標；真正被花用的預算是 freshness。想提升命中率，請加 XFetch 或做快取預熱。

5. **Adaptive TTL 沒有下限。** Observed volatility 把 TTL 設成 EMA inter-write 間隔的 30%。寫入在重試迴圈中卡住的鍵每秒寫 1,000 次；TTL 收斂到 0.3ms，快取停止吸收讀取，後端承受全部讀取負載。把 adaptive TTL 釘在操作者指定的下限（100ms-1s），並加上上限（小時等級），讓兩端都有界。

## 相關 BEE

- [BEE-9001](caching-fundamentals-and-cache-hierarchy.md) -- 快取基礎與快取層級：介紹本文為操作調校所特化的 TTL 概念。
- [BEE-9002](cache-invalidation-strategies.md) -- 快取失效策略：事件驅動失效漏掉時，TTL 是 fallback 機制；本文處理這個 fallback 的大小。
- [BEE-9005](cache-stampede-and-thundering-herd.md) -- 快取踩踏與驚群效應：掃過緩解機制；本文針對 jitter 與 XFetch 往下挖數學。
- [BEE-9006](http-caching-and-conditional-requests.md) -- HTTP 快取與條件式請求：同一套 freshness-lifetime 框架在 HTTP 層的表達，包含 `Cache-Control`、`Age` 以及 s-maxage 優先序。
- [BEE-9009](negative-caching.md) -- 負向快取：負向 TTL 的大小參考正向 TTL；本文提供正向 TTL 那一側的取捨。
- [BEE-9013](purge-strategies-and-surrogate-keys.md) -- 清除策略與代理鍵：清除是切短本文所設 TTL 窗口的營運者動作；軟清除與以本文框架設定大小的 `stale-while-revalidate` 自然組合。

## 參考資料

- [Vattani, Chierichetti, and Lowenstein -- "Optimal Probabilistic Cache Stampede Prevention" (VLDB 2015)](https://www.vldb.org/pvldb/vol8/p886-vattani.pdf) -- XFetch 演算法與最適性分析的原始論文。Theorem 7 給出 stampede 大小的結果，Theorem 8 給出最優性結果，Figure 3 列出演算法與預設值 `beta = 1`。
- [Cache stampede -- Wikipedia](https://en.wikipedia.org/wiki/Cache_stampede) -- 次級來源，逐字載明 XFetch 規則：`if (!value || (time() - delta * beta * log(rand(0, 1))) >= expiry)`；註明 `beta=1`「works well in practice」、`beta > 1`「favour earlier recomputations」。
- [Avoiding Cache Stampede with XFetch -- pjatk.in](https://pjatk.in/avoiding-cache-stampede.html) -- 實作分析：`beta > 1.0`「favours earlier recomputations」、`beta < 1.0`「favours later recomputations」。
- [RFC 9111 -- HTTP Caching, §4.2 Freshness](https://www.rfc-editor.org/rfc/rfc9111.html#name-freshness) -- freshness lifetime、優先序（`s-maxage > max-age > Expires > heuristic`）、`Age` 標頭語意，以及綁在 `Last-Modified` 的 10% heuristic fallback。
- [Memcached protocol -- exptime semantics](https://github.com/memcached/memcached/blob/master/doc/protocol.txt) -- `exptime` 在不超過 `60*60*24*30 = 2592000` 時解讀為「從現在起多少秒」，超過時解讀為絕對 Unix epoch。
- [DynamoDB DAX -- Cluster management](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DAX.cluster-management.html) -- item cache 與 query cache 預設 5 分鐘 TTL，透過 `record-ttl-millis` 與 `query-ttl-millis` 分開設定。
- [DynamoDB DAX -- Concepts](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DAX.concepts.html) -- 「The item cache has a Time to Live (TTL) setting, which is 5 minutes by default」；TTL 為零會關閉時間式過期。
- [Exponential Backoff and Jitter -- AWS Architecture Blog](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/) -- 比較 full、equal 與 decorrelated jitter，並說明攤開同步重試的原理；同一套推理適用於 TTL 過期。
- [Timeouts, Retries, and Backoff with Jitter -- AWS Builders' Library](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) -- 「Jitter adds some amount of randomness to the backoff to spread the retries around in time」；同步客戶端否則會「line up and trigger their requests at the same time」。
