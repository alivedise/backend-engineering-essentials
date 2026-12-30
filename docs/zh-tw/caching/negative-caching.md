---
id: 9009
title: 負向快取
state: draft
slug: negative-caching
---

# [BEE-9009] 負向快取

:::info
只記得成功查詢的快取只做了一半的工作。負向快取把「缺席」本身存下來，配上一個短 TTL，把重複的「不存在」答覆變成便宜的 hit。關鍵槓桿是 TTL 大小：長到足以吸收查詢負載，短到讓新建立的資源能迅速被看見。
:::

## 背景

每個快取討論都假設儲存層有一個答案。但在生產系統中，有一部分流量問的是根本不存在的東西。

- **DNS 解析器**收到不存在網域的查詢。沒有負向快取，每個對 `nonexistent.example.com` 的查詢都要走完完整解析鏈到權威的 NXDOMAIN。
- **HTTP API** 對未知或已下架的資源回傳 404 Not Found 與 410 Gone。沒有可快取性，每個對已刪除商品的請求都會再次進入應用。
- **應用層快取**在資料庫前會看到從未存在、已被刪除或授權拒絕的 ID 查詢。每次 miss 都付完整的儲存層往返。

負向快取把缺席當成一個獨立條目存下來：一個 sentinel 值，用同一個查詢鍵索引，配一個短 TTL 來框住「缺席的東西稍後被建立」這個窗口下的陳舊風險。讀路徑把快取到的缺席當成 hit。對同一個不存在的鍵重複查詢時，每個 TTL 期間大約只會讀取儲存層一次。

本文從三個協定層並列（DNS、HTTP、應用層）、TTL 大小問題，以及兩個攻擊面（cache-filling DoS 與負向快取投毒）展開。讀模式在 [BEE-9008](cache-aside-and-read-through-patterns.md)；HTTP 快取機制在 [BEE-9006](http-caching-and-conditional-requests.md)；快取鍵設計在 [BEE-9011](cache-key-design.md)。

## 哪些算是負向結果

三種形狀符合負向快取的候選條件。

**「那個東西不存在」。** DNS NXDOMAIN 與 NODATA；HTTP 404 與 410；查詢結果零列的資料庫查詢；授權拒絕且該資源對呼叫者真的不可見。答案是命名空間本身的屬性。

**「答案在協定層是 final 的」。** RFC 9110 把 404、405、410、414、501 定義為 heuristically cacheable（`A 404 response is heuristically cacheable; i.e., unless otherwise indicated by the method definition or explicit cache controls`）。快取可以不需要明確的 `Cache-Control` opt-in 就儲存這些回應。

**「一個確定性檢查失敗了」。** 授權檢查對 `(使用者 U, 資源 R)` 回傳 deny，是直到 U 的權限或 R 改變前的負向快取候選。鍵必須同時編碼檢查的兩邊；權限變更時的失效，就是正確性槓桿。

暫時性失敗無法證明資源不存在。500 反映了請求當下的來源狀態，重試時可能會成功。連線逾時是網路事件；它無法說明命名空間的內容。RFC 9111 §3 要求儲存條件為 final 的狀態碼加上明確的 freshness 或 heuristic cacheability，這讓多數 5xx 被排除在外，除非來源明確 opt-in。失敗仍然可以用「失敗」的身分短暫快取，並與「不存在」分開。DNS 對此有強制規定：RFC 9520 要求解析器快取解析失敗至少 1 秒，最長 5 分鐘。AWS Builders' Library 也建議考慮以獨立 TTL 快取錯誤，避免對已經吃力的相依服務重複發出相同查詢。

## TTL 大小：太長 / 太短的取捨

負向 TTL 是「缺席」的陳舊窗口。使用者在時間 `T` 建立一個資源；讀取者在 `T+δ` 查詢。如果 `δ` 比前次快取的負向 TTL 視窗還短，讀取者就算資源已經存在，仍會看到「不存在」。選 TTL 就是選可接受的 `δ`。

**DNS 立下了基本模式。** RFC 2308 §4 把 SOA MINIMUM 欄位重新定義為負向回應的 TTL。§5 給了實務範圍：`Values of one to three hours have been found to work well and would make sensible a default. Values exceeding one day have been found to be problematic.`

**把 TTL 綁在 provisioning 延遲上。** 如果新資源從建立到讀取者可見在兩分鐘內，一個兩分鐘的負向 TTL 就把陳舊缺席窗口卡在自然的上限。比這短得多的 TTL 等於丟掉快取卻沒拿到 freshness；比這長得多的 TTL 則會建立一個叫「我的資源不存在，請稍候」的支援管道。

**讓負向 TTL 小於正向 TTL。** 正向 TTL 框住既存資料的陳舊；負向 TTL 框住新資料被發現的延遲。正向 TTL 的 10-30% 可以當作調整的起點；這個比例沒有標準依據，應以前述的 provisioning 延遲為優先。

**對抗惡意流量時，短 TTL 是防禦槓桿。** 快取填塞攻擊者想要長的負向 TTL，讓垃圾條目占用記憶體更久；防守方想要短 TTL，讓條目在 LRU 壓力下快速老化。在不受信任的輸入上，短的贏。

## 協定模式：DNS vs HTTP

DNS 與 HTTP 的負向快取在規格中以不同路線登場，機制也反映了這個差異。

**DNS：寫進了協定本身。** RFC 2308 跨 NXDOMAIN（RCODE 3）與 NODATA（NOERROR 但回覆區為空）定義負向快取。SOA MINIMUM 欄位攜帶負向 TTL，並受 SOA 自身 TTL 限制。RFC 8767 為韌性加入陳舊服務：`If the data is unable to be authoritatively refreshed when the TTL expires, the record MAY be used as though it is unexpired.` 建議的最大陳舊窗口是 `between 1 and 3 days`，並建議對沒有回應的權威伺服器，重試頻率不要高於每 30 秒一次。失敗快取另有限制：RFC 9520 規定解析失敗至少快取 1 秒、最長 5 分鐘，與 RFC 2308 §7 的 5 分鐘上限一致。RFC 8198 透過 NSEC/NSEC3 加入 aggressive negative caching：經過驗證的解析器可針對已被證明不存在的區間直接合成否定答覆，把一筆快取中的 NSEC 紀錄變成整個被證明區間的覆蓋範圍。

**HTTP：交給 Cache-Control。** RFC 9111 §3 允許儲存任何 `status code is final` 且具有明確 freshness（`max-age`、`Expires`、`s-maxage`）或屬於 `defined as heuristically cacheable` 的回應。RFC 9110 逐一定義後者：404、405、410、414、501 是 heuristically cacheable；其餘 4xx 與 5xx 不是。來源以 `Cache-Control: max-age=30` 控制 404 的快取時間；前面的 CDN 則用邊緣設定做同一件事。

Cloudflare 的預設快取行為顯示了邊緣操作者的視角。對於預設會快取的資源，若來源沒有送出 `Cache-Control` 或 `Expires` 標頭：200/206/301 快取 120 分鐘、302/303 快取 20 分鐘、404/410 快取 3 分鐘。404/410 預設 3 分鐘符合「短到讓新資源能迅速出現」這個經驗法則。在應用語義允許時，操作者可以透過 Cache Rules 把快取範圍擴及 4xx 與 5xx。

## 濫用與緩解

負向快取引入兩個「僅有正向快取」版本不存在的攻擊面。

**Cache-filling DoS。** 攻擊者針對一連串不同的不存在名稱生成查詢（隨機 subdomain、隨機 ID、隨機路徑）。每次查詢都 miss、寫入一筆負向快取條目，並在 LRU 壓力下驅逐一筆合法的正向條目。真實流量上的命中率崩跌。

RFC 9156 是 QNAME minimisation 的標準，其中提到一種 DNS 變體：一個帶有大量 label 的查詢，會讓採用 minimisation 的解析器為每個 label 各送一次查詢：`By using random labels, the attacker can bypass the cache and always require the resolver to send many queries upstream.` RFC 9156 的對策是限制 minimisation 的迭代次數，並指出 RFC 8198 可在部分情況下限制這種攻擊。一般的緩解手段可以疊加：有上限的快取容量配 LRU 驅逐、「not-found 路徑」上的每來源速率限制，以及對於 DNSSEC 簽署的 zone，透過 NSEC 紀錄做 aggressive negative caching（RFC 8198）。應用層快取沿用同一模式：把負向分區與正向分區分開設置上限、對 not-found 路徑做速率限制，並在查詢前拒絕格式不合法的識別碼。不要把無上限的鍵壓縮到很小的雜湊空間：碰撞的兩個輸入會共用同一筆條目，攻擊者就能讓真實存在的資源看起來不存在。

**負向快取投毒。** 攻擊者讓快取為一個真實存在的資源儲下一筆假的「不存在」；合法客戶端在整段負向 TTL 內都會看到該資源消失。DNS 投毒歷史上是透過偽造的 UDP 回覆夾帶假 SOA 紀錄；HTTP 投毒則透過 response-splitting 或上游被攻陷而把原本 200 的回應變成 404。DNSSEC 會簽署否定答覆（NSEC/NSEC3），所以解析器會拒絕未簽署的偽 NXDOMAIN。HTTP 對 404 沒有等價簽章，所以防禦是結構性的：在 CDN 與來源之間使用已認證通道，對來自不受信任路徑的負向回應保持短 TTL。TTL 越短，一次成功投毒的爆炸半徑越小。

## 應用層快取的實作模式

資料庫前的應用層快取（Redis、Memcached、行程內 map）需要一種能與「cache miss」區分的「負向結果」編碼。

**Sentinel 值。** 最單純的編碼是存一個 marker：空物件 `{}`、typed `NotFound` marker、或指定字串 `"__NEG__"`。miss 路徑寫入 sentinel 並配短 TTL；讀路徑在把回應當 hit 之前先檢查 sentinel：

```
cached = cache.get(key)
if cached is NEG_SENTINEL:
  return not_found
if cached is None:        # 真正的 miss
  value = store.read(key)
  if value is None:
    cache.set(key, NEG_SENTINEL, negative_ttl)
    return not_found
  cache.set(key, value, positive_ttl)
  return value
return cached
```

**Null-vs-missing 紀律。** 若快取函式庫對「無條目」與「條目值為 null」都回傳 `null`，兩者會被合流。Sentinel 必須在語法上和函式庫的 miss 訊號可區分。用 typed envelope 包起來（`{"kind": "negative"}` vs `{"kind": "value", "data": ...}`）能在序列化層面消除模糊。

**與 cache-aside、read-through 的互動。** [BEE-9008](cache-aside-and-read-through-patterns.md) 是「loader 丟例外」這個問題浮上檯面的地方。對 not-found 回傳 `None`、對暫時性錯誤丟例外的 cache-aside loader，可以被包起來只快取前者。會快取 loader 例外的 read-through 函式庫（Caffeine 不會）必須被設定成只快取真正的缺席，跳過剛好落在呼叫路徑上的 `StoreTimeoutException`。在固定快取大小下，每一筆負向條目就等於少存一筆正向條目；明確設定負向分區的大小，就能把這個取捨放在可見處。

## 視覺化

```mermaid
flowchart LR
    Req[Request for key]
    Lookup{Cache lookup}
    NegHit[Negative hit:\nreturn not-found]
    PosHit[Positive hit:\nreturn value]
    Miss[Miss: query store]
    StoreChk{Store has key?}
    Found[Cache value,\nreturn value]
    Absent[Cache sentinel\nwith short TTL,\nreturn not-found]

    Req --> Lookup
    Lookup -->|negative sentinel| NegHit
    Lookup -->|value| PosHit
    Lookup -->|miss| Miss
    Miss --> StoreChk
    StoreChk -->|yes| Found
    StoreChk -->|no| Absent
```

## 範例

API endpoint `GET /api/products/:id` 以 Redis 擋在 Postgres 前面。未知 ID 回傳 404。沒有負向快取，掃站流量（抓取者對 ID 範圍做迭代）會持續打到 Postgres。

團隊在 Redis 層加上負向快取，鍵的形狀是 `product:{id}`。miss 時處理器讀 `SELECT * FROM products WHERE id = $1`；列不存在時寫入 `SET product:{id} "__NEG__" EX 60` 並回 404。之後同一個 ID 的讀取，`GET product:{id}` 會回傳 `"__NEG__"`，處理器直接回 404 而不碰 Postgres。60 秒 TTL 對應團隊「新商品建立到可見最多一分鐘」的目標。

建立流程在 Postgres insert 提交之後發出 `DEL product:{new_id}`，可以縮短新 ID 的陳舊缺席窗口，但無法完全關閉它。在提交前查過 Postgres 的讀取者，仍可能在 `DEL` 之後才寫入 sentinel，這筆條目會留到 60 秒 TTL 到期。這就是 [BEE-9008](cache-aside-and-read-through-patterns.md) 的 stale-read 競態，可用相同的版本防護解決。在 ID 1..10M 範圍的掃站壓力下，負向分區可能塞入數百萬筆短 TTL 條目；團隊用 `maxmemory-policy allkeys-lru` 限制 Redis 的鍵空間，若負向條目開始驅逐正向條目，就把負向 TTL 再往下調。

## 最佳實踐

- **MUST** 讓負向 TTL 不超過新資源可容忍的最長「不存在」窗口。
- **MUST** 讓負向 hit 的編碼不會與 cache miss 混淆。
- **MUST NOT** 在沒有容量上限或 not-found 路徑速率限制的情況下，用不受信任的輸入填入負向快取。
- **MUST NOT** 把暫時性錯誤（5xx、逾時、連線失敗）記錄成「不存在」。若要快取失敗，應標示為失敗並使用獨立的短 TTL；依 RFC 9520，DNS 解析器 MUST 這麼做。

### 常見錯誤

1. **負向 TTL 超出 provisioning 窗口。** 團隊把 404 回應快取一小時，但商品建立管線讓新商品在一分鐘內就可見。管理員建立 SKU 後立刻下單的使用者，會在剩下的一小時內都看到 404。把負向 TTL 設在團隊願意承擔的 provisioning 延遲上。

2. **把 5xx 當 4xx 快取。** 設成快取「all non-2xx」的 CDN 把 502 存下來配十分鐘 TTL；即使上游已經恢復，客戶端仍會收到被快取的 502。依 RFC 9111 §3，儲存需要 final 狀態碼加上明確 freshness 或 heuristic cacheability；501 以外的 5xx 在沒有來源明確 opt-in 的情況下，通常兩者都不具備。若要快取失敗以保護來源，請以錯誤的形式儲存，TTL 設在數秒。

3. **未設上限的負向快取鍵空間。** 應用把使用者提供的路徑直接雜湊為負向快取鍵。攻擊者以數百萬條隨機路徑迭代；負向快取塞滿、驅逐合法條目、正向命中率崩跌。把負向分區設上限、對每來源的 not-found 路徑做速率限制，並在路徑進入快取前拒絕不可能有效的輸入。

4. **快取編碼中 null 與 missing 混淆。** 快取客戶端對「無條目」與「條目值為 null」都回 `null`，而應用把 `null` 當成 not-found sentinel。從第二次查詢起，每次都把 sentinel 當作 miss 又去打儲存層。用一個在語法上與客戶端 miss 訊號絕不衝突的 sentinel。

5. **授權拒絕被快取但沒有權限變更失效。** 服務把 `authz:deny:{user}:{resource}` 快取十分鐘；管理員授予權限後，使用者在剩下的 TTL 內仍看到 deny。讓權限變更路徑把那筆負向鍵失效，或把授權拒絕 TTL 壓到團隊能接受的最差 grant-to-effect 延遲之內。

## 相關 BEE

- [BEE-9001](caching-fundamentals-and-cache-hierarchy.md) -- 快取基礎與快取層級：正向與負向 TTL 的區分是該篇 TTL 概念的特化。
- [BEE-9002](cache-invalidation-strategies.md) -- 快取失效策略：「建立時失效」能縮短新資源出現前的等待時間。
- [BEE-9006](http-caching-and-conditional-requests.md) -- HTTP 快取與條件式請求：本文把處理擴及 heuristically cacheable 的 non-2xx 狀態碼（404、410）。
- [BEE-9008](cache-aside-and-read-through-patterns.md) -- 旁路快取與直通讀取模式：負向快取解了 BEE-9008 Common Mistakes #1 提的「要不要快取 loader 例外」這個問題。
- [BEE-9011](cache-key-design.md) -- 快取鍵設計：負向條目與正向條目共用同一鍵空間，並沿用 canonicalization、tenant-scoping、版本代等模式。
- [BEE-9010](ttl-selection-and-jitter.md) -- TTL 選擇、抖動與機率式提前過期：說明正向 TTL 的大小設定，本文的負向 TTL 即以此為參照。

## 參考資料

- [RFC 2308 -- Negative Caching of DNS Queries (DNS NCACHE)](https://www.rfc-editor.org/rfc/rfc2308.html) -- 定義 NXDOMAIN 與 NODATA 的負向快取，把 SOA MINIMUM 重新解釋為負向 TTL（§4-§5），並給出實務範圍（一到三小時合理，超過一天會出問題）。
- [RFC 8767 -- Serving Stale Data to Improve DNS Resiliency](https://www.rfc-editor.org/rfc/rfc8767.html) -- 為負向快取加入陳舊服務窗口，建議最大陳舊 TTL「between 1 and 3 days」，並建議對失敗的權威伺服器，重新檢查的頻率不要高於每 30 秒一次。
- [RFC 9520 -- Negative Caching of DNS Resolution Failures](https://www.rfc-editor.org/rfc/rfc9520.html) -- 更新 RFC 2308；解析器 MUST 快取解析失敗至少 1 秒，且 MUST NOT 超過 5 分鐘。
- [RFC 8198 -- Aggressive Use of DNSSEC-Validated Cache](https://www.rfc-editor.org/rfc/rfc8198.html) -- 經驗證的解析器可透過快取的 NSEC/NSEC3 紀錄合成「已證明不存在」區間的否定答覆；能緩解 random-QNAME flooding。
- [RFC 9156 -- DNS Query Name Minimisation to Improve Privacy](https://www.rfc-editor.org/rfc/rfc9156.html) -- 說明 QNAME minimisation 把一次查詢拆成多次時，攻擊者可用隨機 label「bypass the cache and always require the resolver to send many queries upstream」；限制迭代次數，並引用 RFC 8198。
- [RFC 9111 -- HTTP Caching, §3 Storing Responses in Caches](https://www.rfc-editor.org/rfc/rfc9111.html#name-storing-responses-in-caches) -- 儲存需要「final」狀態碼加上明確 freshness 或「defined as heuristically cacheable」的狀態碼。
- [RFC 9110 -- HTTP Semantics, §15.5.5 404 Not Found and §15.5.11 410 Gone](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.5.5) -- 404 與 410 是「heuristically cacheable; i.e., unless otherwise indicated by the method definition or explicit cache controls」；405、414、501 屬同一分類。
- [Cloudflare -- Default Cache Behavior](https://developers.cloudflare.com/cache/concepts/default-cache-behavior/) -- 預設快取 200/206/301 為 120 分鐘、302/303 為 20 分鐘、404/410 為 3 分鐘；適用於回應沒有 `Cache-Control` 或 `Expires` 標頭時。
- [Cloudflare -- Cache by status code](https://developers.cloudflare.com/cache/how-to/configure-cache-status-code/) -- 操作者可依狀態碼或範圍設定快取 TTL，包括 4xx 與 5xx。
- [AWS Builders' Library -- Caching challenges and strategies](https://aws.amazon.com/builders-library/caching-challenges-and-strategies/) -- 建議考慮以有別於正向條目的 TTL，對下游錯誤做負向快取。
