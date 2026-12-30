---
id: 9008
title: 旁路快取與直通讀取模式
state: draft
slug: cache-aside-and-read-through-patterns
---

# [BEE-9008] 旁路快取與直通讀取模式

:::info
填入快取的邏輯放在哪裡，決定了失敗時的影響範圍。Cache-aside 把它放在應用層；read-through 把它推進快取函式庫。這個選擇也決定並發 miss 如何合併、經典的 stale-read 競態如何出現，以及正確性由誰負責。
:::

## 背景

每條讀路徑都要決定一件事：快取 miss 時，由誰去儲存層取值並把結果寫回。生產部署中有兩種常見的安排。

- **Cache-aside**（又稱 lookaside，AWS 的用詞是 "lazy loading"）把邏輯留在應用層。應用讀快取、看到 miss、讀儲存層、再寫回快取。填入的正確性由應用層負責。
- **Read-through** 把填入委派給快取函式庫。應用呼叫一個方法；miss 時，函式庫呼叫 `CacheLoader`，把回傳值寫入快取後回傳。填入的正確性由函式庫負責。

在單執行緒例子中兩個模式看起來可以互換，但在並發與失敗下就會顯著分歧。[BEE-9007](write-through-write-behind-write-around.md) 涵蓋寫路徑的對應篇章；本文是讀路徑的版本。快取鍵假設已經設計好，見 [BEE-9011](cache-key-design.md)。快取失效作為一個一般性主題在 [BEE-9002](cache-invalidation-strategies.md)，其中簡述了 stale-read 競態；本文從讀模式的角度延伸這個處理。

單一服務常常混用兩種模式：熱點的行程內讀路徑用 Caffeine read-through，背後共用的 Redis 則用 cache-aside。在部署中混用沒問題；在同一個鍵上混用才是 bug 的溫床。

## Cache-aside（旁路快取）

Cache-aside 把填入邏輯留在應用程式碼。形狀是三個步驟：

```
function get(key):
  value = cache.get(key)
  if value is null:              # miss
    value = store.read(key)
    cache.set(key, value, ttl)
  return value
```

AWS ElastiCache 以「lazy loading」這個名稱記載這個模式，定義為「只在需要時才把資料載入快取的快取策略」，並列出 miss 的代價：「每次快取 miss 會產生三趟往返」，也就是快取請求、資料庫查詢與快取寫入。AWS 也點出 [BEE-9002](cache-invalidation-strategies.md) 深入處理的陳舊風險，因為這個策略不會在資料庫變更時更新快取。

這個模式有不同名稱。實務上「cache-aside」與「lazy loading」常互換使用；AWS 文件預設用「lazy loading」。Ehcache 把相同形狀稱作「cache-aside」，與它自家的「cache-as-SoR」模式對照，後者是「把 SoR 讀寫活動委派給快取」的模式。

**應用層擁有什麼。** 快取邊界是兩個函式庫呼叫：`cache.get(key)` 與 `cache.set(key, value, ttl)`。其餘都是應用程式碼：儲存層讀取、錯誤處理、是否快取缺席結果、TTL 大小，以及同一鍵並發 miss 的 single-flight 合併。Cache-aside 給最大控制權，代價是要在每個呼叫點都把這套邏輯寫出來並測過。

**Miss 路徑跑在應用程式碼裡。** Cache-aside 的 miss 會在請求處理器裡發出儲存層讀取，跑在處理快取查詢的同一條執行緒上。儲存層逾時時，由應用決定回傳陳舊的快取值、預設值或錯誤。沒有函式庫預設會替應用做這個選擇。

**Single-flight 並非免費。** 同一個冷鍵上 N 個並發請求，在樸素的 cache-aside 裡會發出 N 次儲存層讀取。修法（每鍵 mutex 或 singleflight helper）必須明確寫出來並套到每個呼叫點。漏掉一條路徑，就是 cold-cache 重啟或熱點鍵到期時的 thundering herd。

## Read-through（直通讀取）

Read-through 把填入邏輯放進快取函式庫裡。應用呼叫一個方法：

```
value = cache.get(key)   // 函式庫內部處理 miss
```

Miss 時，函式庫呼叫建構時提供的 `CacheLoader`，把回傳值寫入快取後回傳。Caffeine 的 wiki 直接寫出形狀：「A `LoadingCache` is a `Cache` built with an attached `CacheLoader`」。Ehcache 3.x 以「cache-as-SoR」描述同一個形狀：「把快取當作主要的 system-of-record 使用」，其中「此模式把 SoR 讀寫活動委派給快取」。在 Ehcache 裡，loader 元件支撐 read-through、writer 元件支撐 write-through，兩者組成同一份設定。

**Single-flight 免費送。** Caffeine 的 `LoadingCache.get(K key)` Javadoc 寫道：「If another call to get is currently loading the value for the key, this thread simply waits for that thread to finish and returns its loaded value」以及「the entire method invocation is performed atomically, so the function is applied at most once per key」。同一鍵的並發 miss 合併為一次 loader 呼叫；應用層不必寫任何合併程式碼。

**非同步載入。** Caffeine 的 `AsyncCacheLoader` 處理回傳 `CompletableFuture` 的 loader；wiki 註記「當計算最適合以同步方式表達時，使用 `CacheLoader`；當計算以非同步方式表達時，使用 `AsyncCacheLoader`」。同樣的 single-flight 保證依然適用。

**函式庫擁有什麼。** 填入原子性、合併，以及是否呼叫 loader 的決定。但它不擁有 loader 的失敗政策。Loader 拋出例外時，Caffeine 會向外傳遞例外，而且不建立對應，所以失敗不會被快取。其他函式庫的行為可能不同；依賴任何一種行為之前，先讀該函式庫的 loader-exception 語義。

**應用仍擁有什麼。** 選擇 TTL、決定何時繞過快取、處理快取不可用的情境，以及把 loader 與重試、circuit breaker、fallback 組合起來。函式庫把繁文縟節拿掉；填入行為的形狀仍然由應用決定。

## Stale-read 競態

兩個模式都可能在讀取者的 miss-fill 與並發寫入者的失效撞在一起時回傳陳舊資料。[BEE-9002](cache-invalidation-strategies.md) 在失效層次勾勒了形狀；從讀模式的角度看，過程如下：

```
Reader A:                     Writer B:
1. cache.get(k) -> miss
2. store.read(k) -> v_old
3.                            store.write(k, v_new)
4.                            cache.delete(k)
5. cache.set(k, v_old, ttl)   # A 把陳舊值寫入快取
```

A 的儲存層讀取看到寫入前的值。B 的失效發生在 A 的 cache set 之前。快取現在握著 `v_old` 並帶著整段 TTL；除非手動刪除或 TTL 到期，不會消失。Azure 的 cache-aside 文件描述相關的寫入順序風險：「如果先移除快取項目，會有一小段時間客戶端可能在資料庫更新前抓到該項目……cache miss 讓應用去資料庫取得過時資料並寫回快取，這個序列導致快取中的陳舊資料」。

實務上有三種緩解手段。

**Leases。** Facebook memcache NSDI '13 論文在 §3.2.1 引入 lease 機制。Memcached 在 miss 時發一個 lease token 給讀取者；讀取者寫回填入值時必須出示 token。並發失效會撤銷 token，所以帶著過期 token 的填入會被拒絕。有篇實務文章 "Handling Stale Sets and Thundering Herds of Cache" 描述了機制：「A memcached instance gives a lease to a client to set data back into the cache when that client experiences a cache miss... verification can fail if memcached has invalidated the lease token due to receiving a delete request for that item」。論文還限制每個鍵每 10 秒只發出一個 token，處理下文提到的 cold-cache thundering herd。

**CAS token。** Memcached 基本的 `cas` 指令無法解決這個競態。協定把 `cas` 定義為「a check and set operation which means 'store this data but only if no one else has updated since I last fetched it'」，token 則是「a unique 64-bit value of an existing entry」。Miss 時項目並不存在，`gets` 不會回傳 token，也就沒有東西可以出示。`cas` 保護的是更新仍在快取中的項目：若其他客戶端改過它，寫入回傳 `EXISTS`；若它已被刪除，寫入回傳 `NOT_FOUND`。至於 miss 填入，memcached 的 meta 指令提供類似 lease 的流程。`mg` 加上 `N` 旗標會在 miss 時建立空的佔位項目，並以 `W` 旗標告知其中一個客戶端由它負責填入；再加上 `c` 旗標可取得佔位項目的 CAS 值。該客戶端讀取儲存層後，以 `ms` 搭配 `C(token)` 寫入。若佔位項目在這段期間被刪除，寫入會以 `NF` 失敗。

**版本防護。** 寫入者在儲存層寫入旁邊遞增版本計數；讀取者在儲存層讀取前記下版本；填入時只有在記錄的版本仍等於當前版本時，才寫入 `(value, version)`。比對與寫入必須是快取伺服器上的單一原子步驟，例如用 Redis Lua script 先比對版本鍵再寫入值。若在應用層檢查後才另外寫入，同樣的競態仍然存在。版本防護可與 [BEE-9011](cache-key-design.md) 的版本代模式自然組合。

Cache-aside 要自行挑選一種緩解手段，read-through 則沿用函式庫提供的能力。Caffeine 的 Javadoc 說明，`invalidate` 的行為「is undefined for an entry that is being loaded (or reloaded) and is otherwise not present」，這正是上述競態。因此 Caffeine read-through 部署要接受以 TTL 為上限的陳舊窗口，或在上層另加應用層的版本防護。

## 並發 miss 負載風暴

冷快取或熱點鍵到期會在同一鍵上產生 N 個同時 miss。沒有合併的話，每個 miss 各自發出儲存層讀取。對一筆 20 ms 的列與該鍵 10,000 req/s 的流量，未合併的到期會把一次 miss 變成大約 200 個同時查詢，直到第一個完成為止。

**Cache-aside 需要明確合併。** 選項：共用 map 裡的每鍵 mutex、把重複請求導向第一個 in-flight 載入的 single-flight helper，或客戶端層的請求合併。AWS Builders' Library 把這個當作一般模式處理：同一個未快取資源上的並發 miss，「確保對未快取資源的待處理請求只有一個」。

**Read-through 預設合併。** Caffeine 的每鍵原子性保證（「the function is applied at most once per key」）代表 N 個並發 `get(k)` 呼叫觸發一次 loader、N 條回傳路徑。依賴這項保證之前，先確認你使用的函式庫文件也有相同說明。

**跨行程合併兩個模式都不處理。** 兩個應用實例各自對共用快取呼叫 `cache.get(k)`，每個實例合併自己的執行緒，但彼此之間不協調。跨行程合併需要獨立機制：快取後端的 lease、請求合併代理，或到期前的背景刷新。完整的 stampede 緩解處理在 [BEE-9005](cache-stampede-and-thundering-herd.md)。

## 選擇指引

| 軸 | Cache-aside | Read-through |
|---|---|---|
| 填入邏輯所有權 | 應用層 | 快取函式庫 |
| 跨執行緒 single-flight | 手動（mutex 或 singleflight） | 文件有載明者為內建（Caffeine） |
| Loader 失敗政策彈性 | 全面（由應用決定） | 看函式庫 |
| 呼叫點一致性 | 仰賴紀律 | 函式庫邊界強制 |
| 填入路徑的可測性 | 直接（普通函式） | 要透過函式庫走 loader |
| 依賴重量 | 只要快取客戶端 | 帶 loader API 的快取函式庫 |
| 呼叫點間填入邏輯多變時的適配 | 自然 | 尷尬 |

**工作負載訊號。**

- **多呼叫點一致填入、JVM 棧、需要 single-flight**：read-through。Caffeine 的文件載明每鍵合併。
- **呼叫點間填入有差異、自訂錯誤處理、非 JVM 棧，或快取客戶端沒有 `CacheLoader` 風格的 API**（多數 Redis 與 Memcached 客戶端）：cache-aside。
- **寫後讀一致性是主要需求**：兩個模式單獨都不足以解決。把讀模式與 [BEE-9007](write-through-write-behind-write-around.md) 的寫模式，以及上一節的 stale-read 緩解手段搭配起來。
- **需要跨行程合併**：選一個獨立於讀模式的 stampede 預防機制。

分層形狀也行得通：行程內 Caffeine read-through、後面接共用 Redis cache-aside。JVM 內做 single-flight，Redis 邊界上由應用控制填入。

## 視覺化

```mermaid
flowchart LR
    subgraph CA[Cache-aside]
      CA_app[Application] --> CA_cache[Cache]
      CA_cache -.miss.-> CA_app
      CA_app -.on miss.-> CA_store[Store]
      CA_store -.value.-> CA_app
      CA_app -.fill.-> CA_cache
    end

    subgraph RT[Read-through]
      RT_app[Application] --> RT_cache[Cache library]
      RT_cache -.internal miss.-> RT_loader[CacheLoader]
      RT_loader --> RT_store[Store]
      RT_store -.fill.-> RT_cache
    end
```

## 範例

一個使用者資料服務從 Postgres 背後的 Redis 或 Caffeine 拿 `profile:user:42`。呼叫端的介面一致；填入所有權不一樣。

**Redis 做 cache-aside。** HTTP 處理器呼叫 `GET profile:user:42`。Miss。它從 Postgres 跑 `SELECT * FROM profiles WHERE user_id = 42`、序列化那一列、再呼叫 `SET profile:user:42 "..." EX 300`。為了避免到期時的 thundering herd，處理器把儲存層讀取包進每鍵 `singleflight.Do` helper，讓並發 miss 共用一個查詢。並發寫入透過 `DEL profile:user:42` 失效；若失效撞上 miss 填入，陳舊值可能寫入快取，以 300 秒 TTL 框住。團隊可以加一層版本防護：在 payload 旁維護一個版本鍵，並透過 Lua script 填入，拒絕記錄版本已過時的填入。

**Caffeine 做 read-through。** 服務建構 `Caffeine.newBuilder().maximumSize(10_000).expireAfterWrite(Duration.ofMinutes(5)).build(userId -> profileRepository.load(userId))`。處理器呼叫 `cache.get(42)`。Miss 時，Caffeine 對並發執行緒只呼叫 loader 一次；等待中的執行緒拿到同一個載入結果。Loader 就是 cache-aside 版本會呼叫的同一個 `profileRepository.load`。Single-flight 的繁文縟節被函式庫契約取代。寫入端在儲存層提交後呼叫 `cache.invalidate(42)`；由於項目載入期間的失效行為未定義，陳舊時間的上限仍由五分鐘的 `expireAfterWrite` 決定。

兩邊的填入邏輯一模一樣。所有權、合併行為、錯誤處理預設各自不同。

## 最佳實踐

- **MUST** 定義同一個鍵的並發 miss 如何處理：合併為一次儲存層讀取，或允許重複載入並記錄額外負載。
- **MUST NOT** 讓 cache-aside 填入在沒有防護（lease，或與寫入同屬一個原子步驟的版本檢查）的情況下蓋過並發寫入的結果。沒有防護時，須載明以 TTL 作為陳舊上限。
- **MUST** 記錄 read-through loader 失敗時的行為：向外傳遞、重試，或回傳備援值。
- **MUST** 在快取不可用時退回權威儲存層，且不可讓呼叫路徑中斷。

### 常見錯誤

1. **意外把 loader 例外當作「缺席結果」快取。** 會快取 loader 例外的 read-through 函式庫（Caffeine 不會），把短暫的儲存層故障變成持久的錯誤答案。依賴前先讀該函式庫的 loader-exception 語義。若函式庫會快取例外，把 loader 包起來，讓短暫失敗轉成重試、只快取真正的缺席。完整的缺席結果處理在 [BEE-9009](negative-caching.md)。

2. **Cache-aside 在 cold-cache 重啟時沒有合併。** 部署清空快取後，第一波請求對每個熱鍵發出 N 次儲存層讀取。每個 cache-aside miss 路徑都必須把儲存層讀取包進 singleflight helper 或每鍵 mutex，不能只改作者記得的那幾條路徑。

3. **Read-through 與手動失效互相打架。** 團隊為熱讀加了 Caffeine read-through，又維持一條獨立的 `cache.invalidate(key)` 給寫入使用。若寫入路徑與讀取路徑拿到的不是同一個快取實例，失效打到一個快取，讀取從另一個回傳。透過 DI 或工廠明確把快取接線起來，並測試 invalidate-then-read 的路徑。

4. **以為 read-through 讓快取對寫入具備權威。** Read-through 只處理讀路徑。寫入仍然需要一條來自 [BEE-9007](write-through-write-behind-write-around.md) 的明確寫入模式。加了 Caffeine read-through 卻讓寫入直接打儲存層、不做任何失效的服務，會一直回傳陳舊資料直到 TTL 到期。

5. **Cache-aside 把每鍵 mutex 鎖住整段儲存層讀取。** 如果每個等待者拿到鎖之後都再讀一次儲存層，該鍵的並發讀取者就會逐一排隊執行，鎖也成為瓶頸。只有在等待者取得鎖之後重新檢查快取時，mutex 才有效。改用 singleflight 模式（一個載入 in-flight，其餘呼叫者等 future），避免 N 個讀取者排隊各自查詢。

## 相關 BEE

- [BEE-9001](caching-fundamentals-and-cache-hierarchy.md) -- Caching Fundamentals and Cache Hierarchy：在模式總覽中介紹 cache-aside 與 read-through；本文把兩者各自做深入處理。
- [BEE-9002](cache-invalidation-strategies.md) -- Cache Invalidation Strategies：本文涵蓋的 stale-read 競態是 BEE-9002 一般失效處理在讀路徑上的對應篇章。
- [BEE-9005](cache-stampede-and-thundering-herd.md) -- Cache Stampede and Thundering Herd：本文的並發 miss 負載風暴是 stampede 的讀模式視角；完整緩解模式在那邊。
- [BEE-9007](write-through-write-behind-write-around.md) -- 寫入直達、寫入延遲與寫入繞過快取：本文的讀路徑選擇，在寫路徑上的對應篇章。
- [BEE-9009](negative-caching.md) -- 負向快取：loader 例外的快取以及「缺席」本身可快取的情況；解了本文 Common Mistake #1 的前向引用。
- [BEE-9011](cache-key-design.md) -- Cache Key Design：兩個模式都建立在 BEE-9011 設計的鍵之上；版本防護與 BEE-9011 的版本代模式自然組合。

## 參考資料

- [Caffeine wiki -- Population](https://github.com/ben-manes/caffeine/wiki/Population) -- `LoadingCache` 是「a Cache built with an attached CacheLoader」；`AsyncCacheLoader` 處理回傳 `CompletableFuture` 的 loader。
- [Caffeine Javadoc -- LoadingCache.get(K key)](https://javadoc.io/doc/com.github.ben-manes.caffeine/caffeine/latest/com.github.benmanes.caffeine/com/github/benmanes/caffeine/cache/LoadingCache.html) -- 每鍵原子 loader 呼叫，以及載入期間 `invalidate` 行為未定義：「If another call to get is currently loading the value for the key, this thread simply waits for that thread to finish」；「the function is applied at most once per key」。
- [Ehcache 3.10 -- Caching patterns](https://www.ehcache.org/documentation/3.10/caching-patterns.html) -- 區分 cache-aside（「application code uses the cache directly」）與 cache-as-SoR（「using the cache as though it were the primary system-of-record」，其中「此模式把 SoR 讀寫活動委派給快取」）。
- [AWS -- ElastiCache Caching strategies](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Strategies.html) -- 把 cache-aside 記載為 "lazy loading"，定義為「只在需要時才把資料載入快取的快取策略」，並列出三往返的 miss 成本與陳舊資料風險。
- [Azure Architecture Center -- Cache-Aside Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside) -- 記錄寫入順序風險：「如果先移除快取項目……cache miss 讓應用去資料庫取得過時資料並寫回快取」。
- [Scaling Memcache at Facebook -- NSDI 2013 (USENIX)](https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf) -- §3.2.1 引入 lease 機制：memcached 在 miss 時發出 token、在並發 delete 時撤銷 token，並拒絕 token 不符的陳舊寫入。
- [Handling Stale Sets and Thundering Herds of Cache -- DEV Community（NSDI '13 §3.2 的實務改寫）](https://dev.to/lazypro/handling-stale-sets-and-thundering-herds-of-cache-170c) -- 以實務語言描述 stale-set 競態與 lease 緩解：「A memcached instance gives a lease to a client to set data back into the cache... verification can fail if memcached has invalidated the lease token due to receiving a delete request for that item」。
- [Memcached -- Protocol documentation](https://github.com/memcached/memcached/blob/master/doc/protocol.txt) -- `cas` 是「a check and set operation which means 'store this data but only if no one else has updated since I last fetched it'」；`<cas unique>` 是「a unique 64-bit value of an existing entry」；meta 指令 `mg`（`N`、`c`、`W` 旗標）與 `ms`（`C` 旗標）可用於有防護的 miss 填入。
- [AWS Builders' Library -- Caching challenges and strategies](https://aws.amazon.com/builders-library/caching-challenges-and-strategies/) -- 並發 miss 上的請求合併一般性指引：「確保對未快取資源的待處理請求只有一個」。
