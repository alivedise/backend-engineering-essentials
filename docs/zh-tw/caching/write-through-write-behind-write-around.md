---
id: 9007
title: 寫入直達、寫入延遲與寫入繞過快取
state: draft
slug: write-through-write-behind-write-around
---

# [BEE-9007] 寫入直達、寫入延遲與寫入繞過快取

:::info
三種寫入路徑在「寫後讀一致性」、「寫入延遲」與「耐久性」之間各自選擇了不同的取捨。在設計快取其餘部分之前，先挑出符合工作負載的那一條路徑。
:::

## 背景

每個會變更狀態的請求都必須決定快取要怎麼處理它。文獻與實務部署中最常見的三條路徑：

- **寫入直達（write-through）**：同步寫入快取與儲存層；之後的讀取可以直接從快取取得新值。
- **寫入延遲（write-behind / write-back）**：同步寫入快取，非同步地把變更沖刷到儲存層；呼叫者在儲存層提交之前就收到 ack。
- **寫入繞過（write-around）**：只寫入儲存層，快取原則上不動，可以視需要使舊條目失效。

這個選擇看似只影響局部，實際上會左右整個系統。[BEE-9001](caching-fundamentals-and-cache-hierarchy.md) 在寫入模式總覽中簡介這三條路徑；[BEE-9002](cache-invalidation-strategies.md) 把 write-through 視為幾種失效策略之一。本文把三條路徑當作主要主題處理：它們的機制、它們的失敗模式，以及指向其中一條的工作負載訊號。快取鍵本身假設已經設計好，見 [BEE-9011](cache-key-design.md)。

單一部署常常會跨表或跨路由混用多條路徑：session 用 write-through、點擊計數用 write-behind、大量匯入用 write-around。依工作負載選擇、記錄選擇的理由，並在每個採用該模式的地方讓快取與儲存層的寫入順序保持明確。

## 寫入直達（write-through）

Write-through 在每次變更時，會等快取與儲存層都寫入完成，才回覆呼叫者。AWS ElastiCache 策略指南對這個模式的定義是：「write-through 策略在資料寫入資料庫時同時把資料加入或更新到快取」。Ehcache 專案從快取端描述相同的輪廓：「當快取被要求為一個鍵儲存值時，快取會呼叫 writer 把值寫入 SoR，同時也更新快取。」

機制是應用層、快取函式庫或內聯代理在每次寫入時執行的兩步提交：

```
function write(key, value):
  store.update(key, value)     # 權威來源優先
  cache.set(key, value, ttl)   # 之後更新快取
  return ack
```

寫入後的讀取可以直接由快取回應，不必再訪問儲存層。AWS ElastiCache 策略指南把這個優點寫成「快取中的資料永遠不會陳舊」。這句話只在同一個鍵的寫入沒有重疊、而且兩個步驟都成功時成立；接下來兩段說明例外情況。

**並發寫入者。** 寫儲存層與寫快取是兩個獨立步驟，因此同一個鍵的兩個寫入者可能交錯執行。A 先提交到儲存層，B 隨後提交，B 更新快取，最後 A 才更新快取。此時儲存層是 B 的值，快取卻是 A 的值，直到 TTL 到期或下一次寫入為止。解法是讓同一個鍵的寫入依序執行，或替值加上版本，並拒絕版本較舊的快取寫入。改成刪除鍵也能避開這個競態，但寫入路徑就變成 write-around。

**失敗模式。** 儲存層提交成功後，快取寫入可能失敗。應用有兩種選擇：回滾儲存層寫入（成本高，需要儲存層的交易支援），或者記錄分歧事件並讓短 TTL 限制陳舊視窗。第二種做法比較簡單，由 TTL 擔任後備。AWS 指南另外指出一個缺口：「當你由於節點失效或擴展而啟動新節點時，資料會是缺漏的」。Write-through 在寫入時填快取，卻不會在節點替換時填快取，所以針對已經不再寫入的鍵，新快取節點上一直不會有資料。

**寫入放大。** 每次寫入都要付兩個 round-trip。在寫入密集的負載下，快取會變成除了儲存層之外的第二個瓶頸。AWS 指南指出：在不挑對工作負載的情況下套用 write-through，「大部分資料永遠不會被讀取，形成資源浪費」。

**使用時機。** 寫後讀一致性是主要訊號：session 建立、組態更新、feature flag 編輯，任何在寫入後幾毫秒內發出的讀取都必須看到新值的地方。若寫入者可能重疊，還要加上前述的同鍵寫入排序。寫入量必須是可承受的（每次變更付兩次寫入），並且寫入的資料必須被重讀的頻率足以攤提填快取的成本。

## 寫入延遲（write-behind / write-back）

Write-behind 同步提交到快取，透過佇列或背景 worker 非同步沖刷到儲存層。Ehcache 直接描述這個取捨：「write-behind 把資料排入佇列稍後寫出。這讓使用者的執行緒更快移動，代價是 SoR 的更新有一段落差時間。」Prisma Data Guide 補充：若快取在延遲寫入抵達資料庫之前故障，資料可能遺失。

機制把一個佇列放在快取與儲存層之間：

```
function write(key, value):
  cache.set(key, value)                 # 讀取者立即可見新值
  queue.enqueue(WriteJob(key, value))   # 回覆 ack 前必須已持久化
  return ack

function flushWorker():
  while true:
    job = queue.dequeueBatch()
    store.updateBatch(job)              # 合併後的寫入打到儲存層
```

寫入延遲降為一次快取寫入加一次入列；呼叫者不等儲存層。批次可以合併對同一鍵的重複寫入（計數器模式），把 N 次快取寫入變成一次儲存層寫入。

**耐久性失敗模式。** 快取並非權威儲存。在 ack 與沖刷之間，已經回覆 ack 的寫入只存在於快取與沖刷佇列。如果兩者都沒有持久化，快取程序又在沖刷前掛掉，這個寫入就會遺失。Redis 的持久化文件說明了各種設定的遺失範圍：建議預設值 `appendfsync everysec` 代表「在災難發生時，你可能會遺失 1 秒的資料」；`appendfsync always` 「非常非常慢、非常安全」；`appendfsync no` 把耐久性交給作業系統，文件說明 Linux 在此設定下通常每 30 秒 flush 一次。以 Redis 作為 write-behind 快取的部署，資料遺失的範圍就由 `appendfsync` 設定決定，再加上到真正儲存層的沖刷佇列延遲。

**批次沖刷的 thundering herd。** 在快取或 worker 停機之後，沖刷佇列會堆積。AWS Builders' Library 的佇列積壓指南指出，佇列系統有兩種運作模式：「一旦故障或非預期的負載使到達率超過處理率，它很快就會落入更險惡的運作模式」，此時延遲持續升高，積壓也需要很久才能消化。當 worker 回來時，它會全速把積壓沖向儲存層；而儲存層是依穩態負載規模做容量規劃，未為追趕尖峰預留餘裕。如果儲存層在這波尖峰下變慢，佇列的成長速度可能超過排空速度。應把 worker 的排空速率限制在儲存層能承受的範圍內。

**Write-behind 的耐久性後備。** 生產等級的 write-behind 會把快取與耐久佇列（Kafka、SQS、WAL 支撐的訊息匯流排）配對，讓寫入在快取崩潰後倖存。單靠快取耐久性（AOF `always`）能得到單節點安全，但會付掉 write-behind 原本想避免的大部分延遲成本。

**使用時機。** 高寫入量、每次寫入都小且可合併的工作負載（點擊計數、觀看次數、last-seen 時間戳、leaderboard 增量），且應用能接受儲存層上一段有界的陳舊視窗。沒有明確耐久性計畫的 write-behind 不該上線。

## 寫入繞過（write-around）

Write-around 寫入儲存層而不動快取，通常伴隨對受影響鍵的失效操作，以避免後續讀取回傳陳舊資料。Prisma Data Guide 定義它為：「資料總是寫入資料庫，被讀取的資料才進入快取」，並說明最適合的情境是資料只寫一次、不再更新，而且很少或完全不會被讀取。

機制是三者中最便宜的：

```
function write(key, value):
  store.update(key, value)
  cache.delete(key)            # 可選；使陳舊副本失效
  return ack
```

對已填入的鍵，讀取命中快取。對以 write-around 寫入的鍵，讀取 miss，穿透到儲存層，然後依系統選定的讀路徑策略填入快取以備後續讀取（[BEE-9008](cache-aside-and-read-through-patterns.md) 處理 cache-aside 與 read-through；本文假設讀路徑已經選定）。

**大量寫入後的 read-miss 風暴。** 一次 N 個鍵的批次寫入會同時使 N 個快取條目失效。如果這些鍵很熱，下一波請求就會以 N 個並發 miss 打到儲存層。批次越大，形成的 herd 越大。大量匯入、夜間 ETL、schema 遷移看起來都是這個形狀。緩解方式與 [BEE-9005](cache-stampede-and-thundering-herd.md) 涵蓋的 stampede 模式重疊：錯開失效、miss 上的請求合併，或在失效落地前用暖身流程預先填入快取。

**近期寫入資料的冷快取代價。** 以 write-around 寫入的資料，在有人讀它之前都不在快取中。如果工作負載是「寫入後幾秒內讀取」（session 建立、訂單下達、通知派送），write-around 會在三種模式中給出最差的冷讀延遲。Write-through 是這個形狀的自然選擇。

**使用時機。** 寫入呈批次、稀疏，或短期內不太會被重讀的工作負載。日誌攝取、分析事件批次處理、歷史資料載入、管理端的批次更新。Write-around 讓快取的熱資料集集中在讀密集的鍵上，不會被冷的批次寫入 payload 塞滿。

## 比較與選擇

三條路徑在四個與工作負載訊號對應的軸上有明顯差異。

| 軸 | Write-through | Write-behind | Write-around |
|---|---|---|---|
| 寫後讀一致性 | 同一鍵的寫入依序執行時為強一致；否則快取可能留下較舊的值 | 儲存層最終一致（落後 ≤ flush 延遲） | 儲存層強一致，快取冷 |
| 寫入延遲 | 快取 + 儲存 RTT | 快取 + 入列 RTT | 僅儲存 RTT |
| 耐久性風險 | 低（儲存層為權威） | 沖刷前有快取崩潰視窗 | 低（儲存層為權威） |
| 營運複雜度 | 低 | 高（佇列、worker、積壓 SLO） | 低到中 |
| 寫入時的快取 churn | 高（每次寫入都填） | 高 | 低（寫入跳過快取） |

**工作負載訊號。**

- **寫後讀重要、寫入量中等、資料很快會被重讀**：write-through。Session、feature flag、組態、使用者資料編輯。
- **寫入量高、寫入可合併、儲存層可接受有界陳舊**：配耐久佇列的 write-behind。計數器、點擊追蹤、觀看次數、遙測聚合。
- **批次或低頻寫入、讀取稀疏或延遲**：write-around。日誌攝取、ETL、批次匯入、封存更新。
- **混合**：按表或按路由分別選擇。按資料類別記錄選擇，比一個全域預設好。

比較時應把耐久性風險與寫入延遲放在一起衡量。Write-through 用寫入延遲換耐久性與一致性；write-behind 用「快取崩潰的耐久性視窗」換呼叫者可見的延遲；write-around 用近期寫入鍵的冷讀延遲換精簡的快取。在任何真實系統中，這三者都會對至少一種工作負載是錯的選擇。

## 視覺化

```mermaid
flowchart LR
    subgraph WT[Write-through]
      WT_req[Client write] --> WT_store[Store]
      WT_store --> WT_cache[Cache]
      WT_cache --> WT_ack[Ack]
    end

    subgraph WB[Write-behind]
      WB_req[Client write] --> WB_cache[Cache]
      WB_cache --> WB_ack[Ack]
      WB_cache --> WB_queue[Flush queue]
      WB_queue -.async.-> WB_store[Store]
    end

    subgraph WA[Write-around]
      WA_req[Client write] --> WA_store[Store]
      WA_store --> WA_ack[Ack]
      WA_req -.invalidate.-> WA_cache[Cache]
    end
```

## 範例

一個電商購物車在三種模式下各寫入一次。快取是 Redis，儲存層是 Postgres。

**Write-through。** 結帳服務在購物車中新增一個品項。它先對 Postgres 跑 `UPDATE cart SET items = ... WHERE cart_id = 42`，接著對 Redis 跑 `SET cart:42 "..." EX 3600`，再回 200 給客戶端。客戶端下一次 `GET /cart/42` 命中 Redis，直接看到新品項，完全不必動 Postgres。若 Redis `SET` 在 Postgres 提交後失敗，服務就記錄一次快取分歧事件，讓 3600 秒的 TTL 限制陳舊視窗。

**Write-behind。** 分析服務統計 product 987 的觀看次數。它在同一個 `MULTI`/`EXEC` 交易中執行 `INCR product:987:views` 供讀取使用，並以 `XADD views * product 987 delta 1` 把這次變更記到 Redis stream，然後回 200。背景 flush worker 每秒透過 consumer group（`XREADGROUP`）讀取 stream，按商品加總增量，對 Postgres 發一次 `UPDATE analytics SET views = views + N WHERE product_id = 987`，提交後再呼叫 `XACK`。這個 stream 就是沖刷佇列，所以它的耐久性等於 Redis 的耐久性：使用 AOF `everysec` 時，崩潰可能遺失約一秒內已回覆的觀看次數，服務對計數資料接受這個損失。如果 worker 在提交後、`XACK` 前崩潰，同一批資料會重播並重複計算；服務可以接受這個誤差，或在同一個 Postgres 交易中記下最後套用的 stream ID，重播時略過。

**Write-around。** 目錄服務每晚匯入 50,000 筆商品。它把每一筆直接寫入 Postgres，同時對 Redis 發 `DEL product:<id>`，讓任何仍被快取的陳舊副本失效。快取的填充發生在隔天每個商品被首次讀取時，速度取決於使用者流量，與匯入批次無關。

## 最佳實踐

- **MUST** 依明確的耐久性與延遲需求選擇寫入路徑，不可直接沿用函式庫預設值。
- **MUST** 定義 write-through 在儲存層已提交、快取寫入失敗時的處理方式，以及同一個鍵的並發寫入如何排序。
- **MUST** 讓 write-behind 搭配耐久佇列，或搭配持久化程度符合資料遺失預算的快取。沖刷前發生崩潰時，MUST NOT 在沒有告警的情況下遺失超出預算的已回覆寫入。
- **SHOULD** 在 write-around 寫入時使該鍵失效，避免後續讀取取得陳舊副本。
- **MUST** 在快取不可用時維持權威儲存層可用：讀取改走儲存層，write-behind 則直接寫入儲存層或拒絕寫入。

### 常見錯誤

1. **沒有耐久性後備就上線 write-behind。** 單純的 in-memory Redis 配上同進程的 worker 佇列，雖有 write-behind 的低寫入延遲，兩邊卻都沒有耐久性。快取在 ack 與 flush 之間崩潰，寫入就消失了。把 write-behind 與耐久佇列（Kafka、SQS、WAL 支撐的匯流排）配對，或讓快取持久化層級對齊你的資料遺失 SLO，並把 flush 延遲當成主要的 SLO 去監控。

2. **以為 write-through 讓快取變耐久。** 快取仍然只是快取。驅逐、重啟與記憶體壓力都可能把剛剛透過 write-through 填入的條目清掉。AWS 指南指出「當你啟動新節點 [...] 資料會是缺漏的」：新快取節點從未看過原本的寫入。永遠把儲存層當作權威來源，並以熱資料集為容量基準。

3. **對會被立即重讀的資料用 write-around。** Session 建立後的首頁載入、訂單下達後的確認頁渲染，以及類似「寫入後幾秒內讀取」的形狀，在 write-around 下都會付滿冷讀代價。寫後短期重讀的工作負載，write-through 才是對的模式。

4. **Write-around 寫入時忘了做失效。** 若寫入路徑只寫儲存層、不動快取，任何陳舊快取條目會持續被回傳，直到它的 TTL 到期。寫入時明確 `DEL` 才是讓 write-around 安全的關鍵動作；短 TTL 只能限制陳舊視窗。

5. **沒有為 write-behind 的積壓恢復做規模規劃。** 穩態的沖刷速率必須以餘裕超過穩態到達速率，儲存層必須能夠在停機後吸收追趕尖峰，避免落入 AWS Builders' Library 指南警告的積壓模式。測試恢復路徑；不要假設佇列會乾淨地排空。

## 相關 BEE

- [BEE-9001](caching-fundamentals-and-cache-hierarchy.md) -- Caching Fundamentals and Cache Hierarchy：在寫入模式總覽中介紹這三條路徑；本文對每一條都做完整處理。
- [BEE-9002](cache-invalidation-strategies.md) -- Cache Invalidation Strategies：write-through 是其中一種失效策略；本文完整涵蓋 write-through 的機制與失敗模式，並把 write-behind 與 write-around 作為夥伴模式一併討論。
- [BEE-9005](cache-stampede-and-thundering-herd.md) -- Cache Stampede and Thundering Herd：write-around 在大量寫入後觸發的 read-miss 風暴就是 stampede；緩解手段在那邊。
- [BEE-9008](cache-aside-and-read-through-patterns.md) -- 旁路快取與直通讀取模式：本文涵蓋的寫路徑選擇，在讀路徑上的對應篇章。
- [BEE-9011](cache-key-design.md) -- Cache Key Design：每一條寫入路徑都建立在 BEE-9011 涵蓋的鍵組成之上。

## 參考資料

- [AWS -- ElastiCache Caching strategies](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Strategies.html) -- 定義 write-through（「在資料寫入資料庫時同時把資料加入或更新到快取」）與 lazy loading；涵蓋優缺點與 TTL 組合。
- [AWS Builders' Library -- Avoiding insurmountable queue backlogs](https://aws.amazon.com/builders-library/avoiding-insurmountable-queue-backlogs/) -- 說明佇列型系統的兩種運作模式，以及積壓需要多久才能消化。
- [Azure Architecture Center -- Cache-Aside Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside) -- 將 cache-aside 與商用快取的 read-through、write-through/write-behind 能力對照；涵蓋「先失效再寫儲存」會讓陳舊資料重新被填入的寫入順序競態。
- [Ehcache 3.10 -- Caching patterns](https://www.ehcache.org/documentation/3.10/caching-patterns.html) -- 權威定義：write-through「呼叫 writer 把值寫入 SoR，同時更新快取」；write-behind「把資料排入佇列稍後寫出 [...] 代價是更新時間的落差」。
- [Redis -- Persistence documentation](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/) -- AOF `appendfsync` 選項（`always`、`everysec`、`no`）；`everysec` 代表「在災難時你可能遺失 1 秒的資料」；`no` 交由核心決定，Linux 通常每 30 秒 flush 一次。
- [Prisma Data Guide -- Introduction to database caching](https://www.prisma.io/dataguide/managing-databases/introduction-database-caching) -- 三方定義：write-through、write-back / write-behind（「延遲後寫入」，並提到快取先故障時的資料遺失風險）與 write-around（「資料總是寫入資料庫，被讀取的資料才進入快取」）。
- [Scaling Memcache at Facebook -- NSDI 2013 (USENIX)](https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf) -- §3 描述 Facebook 的 demand-filled look-aside 架構與基於 lease 的陳舊寫入預防；§2 說明寫入時選擇刪除快取資料的理由是 delete 具備冪等性。
- [Engineering at Meta -- Cache Made Consistent (2022)](https://engineering.fb.com/2022/06/08/core-infra/cache-made-consistent/) -- 說明失效處理不當如何在快取中留下不一致的值，以及 Meta 如何量測並修正。
