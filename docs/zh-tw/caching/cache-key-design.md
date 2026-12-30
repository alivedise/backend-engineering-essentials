---
id: 9011
title: 快取鍵設計
state: draft
slug: cache-key-design
---

# [BEE-9011] 快取鍵設計

:::info
快取鍵是快取層與使用者之間的契約。鍵設計正確，命中率會上升、失效處理變得可行、多租戶隔離也能守住。鍵設計錯誤，每次請求都是 miss，或者一個租戶讀到另一個租戶的資料。
:::

## 背景

快取鍵是一個將請求屬性映射到字串的函式，該字串指向某個快取槽。這個函式決定了快取的三個關鍵性質：

- **命中率。** 兩個語意相等的請求必須映射到同一個鍵。否則快取會碎片化，每個請求看起來都像第一次進來。
- **失效可行性。** 一次寫入影響到哪些鍵必須是可以計算的。如果鍵的組成不透明，失效操作就會退化成全域清空。
- **隔離性。** 在共用的快取中，兩個不同的主體不應該在同一個鍵上發生碰撞。讀取路徑上的碰撞會變成資訊洩漏。

多數工程師會直接接受 HTTP 函式庫、CDN 或 Redis 客戶端預設給的快取鍵，直到下列三件事之一逼得必須正視：部署了 `Vary: User-Agent` 之後 CDN 命中率崩盤；共用的多租戶快取開始把 A 租戶的資料回給 B 租戶；回應格式遷移之後舊條目還卡在快取裡，無法原子地清掉。

本文處理快取鍵的組成與相關的營運決策。失效機制在 [BEE-9002](cache-invalidation-strategies.md) 中涵蓋；Cache-Control 與條件式再驗證則在 [BEE-9006](http-caching-and-conditional-requests.md)。兩篇文章都預設本文建立的鍵設計觀點。

## 快取鍵的組成

快取鍵的組成有三個層次。

**主要組件**是方法與目標 URI。RFC 9111 §2 將快取鍵定義為「快取用來挑選回應的資訊……至少由用於取得被儲存回應的請求方法與目標 URI 組成。」對實務上的 HTTP 快取而言，這會展開為 scheme、host、path 與 query string。Cloudflare 的預設快取鍵包含 scheme、host、帶查詢字串的 URI，以及一小組轉發的標頭（`Origin`、`X-Forwarded-Host`、`X-Forwarded-Scheme`）。Fastly 的預設雜湊則包含 `req.url` 與 `req.http.host`。

**次要組件**來自回應端的 `Vary` 標頭。源站宣告哪些請求標頭會進入這個特定表示的快取鍵。帶有 `Vary: Accept-Encoding` 的回應，會為客戶端 `Accept-Encoding` 標頭的每個相異值各建立一個快取槽。Vary 的運作細節見下文。

**營運者選擇的組件**是快取營運者明確加入的欄位。在 CDN 層，AWS CloudFront 的快取政策可以「指定 CloudFront 放入快取鍵中的 HTTP 標頭、Cookie 與查詢字串」。Cloudflare Cache Rules 暴露相同的三個軸，再加上 host 與裝置類型分類。Fastly 的 VCL 在 `vcl_hash` 子程式中把組件附加到 `req.hash`（開源版 Varnish 在同一步驟使用 `hash_data()`）。預設組成可以被替換或擴充：

```vcl
sub vcl_hash {
  set req.hash += req.url;
  set req.hash += req.http.host;
  set req.hash += req.http.X-Verified-Tenant;  # 營運者追加；由邊緣在驗證後設定
  set req.hash += req.vcl.generation;          # 讓 purge-all 正常運作
  return(hash);
}
```

租戶組件必須來自邊緣已驗證的身分，並先移除客戶端自行送來的同名標頭；詳見下方的租戶一節。Fastly 文件也說明，自訂雜湊必須包含 `req.vcl.generation`，purge-all 才能運作。

在應用層，相同的三個軸以不同名稱出現：Redis 鍵就是呼叫端傳給 `SET` 的字串；行程內快取吃 tuple 或組合好的字串。無論位於哪一層，下面的原則同樣適用。

## URL 與請求正規化

兩個逐位元不同的請求可能在語意上完全相同。好的快取會先把它們正規化到同一個鍵再雜湊。

**Scheme 與 host 轉小寫。** RFC 3986 指出「scheme 不區分大小寫，其正式形式為小寫」。host 也是如此：`HTTP://Example.COM/Path` 與 `http://example.com/Path` 是同一個資源。path 在多數伺服器上有大小寫區分，不要動。

**查詢參數排序。** `?b=2&a=1` 與 `?a=1&b=2` 指向同一個資源，但若快取把查詢字串當不透明字串處理，它們會雜湊到不同鍵。Cloudflare 提供 Query String Sort 選項。CloudFront 把參數順序不同的請求視為不同請求，文件建議一律以相同順序列出參數。只要源站沒有賦予參數順序特殊意義，雜湊前就先按字母排序。

**追蹤參數去除。** 像 `utm_source`、`utm_medium`、`fbclid`、`gclid` 這類參數並不會改變源站回傳的回應。把它們留在快取鍵中，每個活動進站點擊都會得到獨立的快取槽。雜湊前先剝除已知的追蹤前綴。

**Path 片段正規化。** RFC 3986 §6 指引實作者透過 §5.2.4 的演算法移除 `.` 與 `..` 片段。`/a/./b` 解析為 `/a/b`；`/a/../b` 解析為 `/b`。沒有做正規化的話，`/api/./users` 與 `/api/users` 會碎片化。結尾斜線也要與源站的路由一致地處理：如果源站把 `/users` 與 `/users/` 視為相同，快取也必須如此。

正規化只在快取邊界做一次，再做雜湊。在多個層次各自正規化不只浪費計算，還會在各層不一致時產生難以察覺的鍵偏移。

## Vary 標頭與次要鍵

RFC 9111 §4.1 規定「快取透過將某些原始請求的標頭欄位納入快取鍵來區分這些回應，所使用的資訊來自 Vary 回應標頭欄位。」源站控制 Vary，快取遵守它。

重用已快取回應時，快取「MUST NOT 在未重新驗證的情況下使用該被儲存回應，除非 Vary 欄位值中列出的所有請求標頭欄位，都與原始請求中對應的欄位吻合。」實務上這表示每個被列出的標頭的每個相異值，各佔一個快取槽。

Vary 欄位的基數決定了快取如何被切割。

**`Vary: Accept-Encoding`** 是典型的正確用法。客戶端會宣告 gzip、br、identity 以及少數幾個組合。原始標頭的變化比實際編碼種類多：下方引用的 Fastly 文章在 100,000 個請求的樣本中找到 44 個相異值。先把標頭正規化成源站能產生的少數編碼，快取就只需為每個編碼保留一份壓縮版本，並把對應編碼回給能解碼的客戶端。

**`Vary: User-Agent`** 是典型的反模式。Fastly 的工程部落格在同一份 100,000 個請求的樣本中，找到將近 8,000 個不同的 User-Agent 字串。快取因此被切成數千個幾乎相同的小片，命中率崩盤，源站負載飆升。該文章對 `Vary` 的整體評語是「常被錯誤使用，可能導致極糟的命中率」。

**`Vary: Cookie`** 更糟。Fastly 將它描述為「最獨特的請求標頭之一，因此非常糟糕」。任何 cookie 變動（session 輪替、追蹤像素、同意條款切換）都會產生新的快取槽。對共用快取而言，`Vary: Cookie` 實質上等於關閉快取。

規劃時可參考的基數粗估。User-Agent 一列與 Fastly 的樣本相符，其餘僅為示意，請以自己的流量實測：

| Vary 目標 | 典型相異值數量 | 碎片化影響 |
|---|---|---|
| `Accept-Encoding` | 正規化後 3-5 | 可接受 |
| `Accept-Language` | 10-30 | 正規化後可接受 |
| `User-Agent` | 1,000-10,000+ | 嚴重 |
| `Cookie` | 每使用者無上限 | 實質等於關閉快取 |

如果必須做個人化或裝置類型區分，在邊緣先把標頭正規化成低基數形式再交給 Vary：把 User-Agent 映射為值域為 `mobile`、`tablet`、`desktop` 的 `X-Device-Class` 標頭，然後 `Vary: X-Device-Class`。

## 租戶作用域與隔離

採用共用快取的多租戶系統面對一個明確的正確性風險：如果鍵沒有依租戶作用域區分，租戶 A 的寫入可能會填到一個被租戶 B 的讀取拿走的槽。快取變成跨租戶的資訊洩漏通道。

緩解方式是為每個鍵加上租戶識別前綴：

```
tenant:42:product-list:v3
tenant:99:product-list:v3
```

租戶識別碼 MUST 來自已驗證的來源：驗證過的 session 或 token，或由平台對應到租戶的主機名稱。客戶端送來的 `X-Tenant-Id` 這類標頭由攻擊者控制。若直接拿來組成鍵，呼叫者只要改一個值，就能讀到其他租戶的快取回應。邊緣若以標頭傳遞租戶，必須先移除客戶端送來的同名標頭，並在驗證後自行設定。

前綴可以在應用層施加（呼叫 `SET` 或 `GET` 之前），也可以在邊緣層施加（透過邊緣在驗證後產生的組件）。只要一致執行，兩種做法都可以。如果有些程式碼路徑套了作用域、有些沒套，就會產生作用域前綴原本要防範的風險。

租戶作用域鍵比實體分離便宜的情境：當租戶共享工作負載時、當快取的熱資料集分散於各租戶時、以及當租戶數達到數千或數百萬時。實體分離較優的情境：當租戶的存取模式差異大到會壓垮共用 LRU 時、當單一大租戶會排擠較小租戶時，或當法規邊界明確要求時。

跨租戶的共用資源（公開目錄、系統提示、全域快取資產）是較困難的情境。兩個選項：維護一個平行的全域命名空間，並明確允許哪些路徑可以共享；或雙重快取（租戶作用域的熱槽加上全域的冷槽）並接受額外的記憶體成本。在兩者之間選一個並記錄邊界，比讓決策散落於每個呼叫點要好。

## 版本化鍵與零停機變更

回應格式會變。加入新欄位、枚舉值改名、日期表示從 epoch 秒換成 ISO-8601。變更前產生的快取條目在部署之後不再符合客戶端的預期。

「版本代」模式在鍵中嵌入版本前綴：

```
v3:tenant:42:product-list
v4:tenant:42:product-list   # schema 升版後
```

升版前綴會原子地使整個命名空間失效。升版後的寫入填入 `v4`；舊的 `v3` 條目變得不可達並透過各自的 TTL 逐漸汰除。不需要協調任何大量清除操作、不需要對快取節點做分散式掃描、也沒有部署與清除呼叫之間的競爭。

這個模式有兩個參數要決定。

**版本粒度。** 單一全域前綴會在每次 schema 變更時使所有東西失效（簡單但粗暴）。每資源類型一個前綴（`product:v4`、`user:v7`）只會使受影響的命名空間失效（較精確，但需要維護映射）。對多數系統而言，每資源類型一個前綴是較平衡的選擇。

**轉換視窗。** 版本升級後的最初幾分鐘，快取同時保有 `v3` 與 `v4` 條目。熱資料集短暫加倍。快取容量必須能容納這個暫時的加倍，否則部署會擠掉不相關的熱資料。

這個模式與租戶作用域透過慣例組合：`<version>:tenant:<id>:...`。版本放最前面，讓全域 schema 變更能以單一前綴替換表達；租戶放其次，讓租戶層級的操作（新增、移除、清空租戶）保持在局部。順序反過來也能運作，但會讓全域 schema 變更實作起來更貴。

## 雜湊碰撞與鍵長度

有些快取會對鍵做內部雜湊。Varnish 的 `vcl_hash` 以一個或多個 `hash_data()` 條目組成雜湊；分片的客戶端快取雜湊後路由到分片。另一些則把鍵原樣當作槽識別字儲存。兩種模式各有自己的容量與安全限制。

**雜湊寬度。** 64-bit 雜湊在大約 50 億個相異鍵時，至少發生一次碰撞的機率達到 50%（生日界）。3 億個鍵時約為 0.24%。如果碰撞會跨越租戶邊界，而這個機率仍然太高，就改用 128-bit，或把完整的鍵與值一起儲存並在讀取時比對。超過這個規模，升到 128-bit。如果快取需要抵抗密碼學層次的碰撞（例如鍵同時作為能力憑證），使用 SHA-256 或更強；像 xxHash 這類非密碼學雜湊速度快，但在對抗攻擊者時不具備碰撞抵抗性。

**後端的鍵長度。** Memcached 的協定文件記載「鍵的長度上限設為 250 個字元」以及「鍵不得包含控制字元或空白」。Redis 的鍵最大可達 512 MB。碰到 Memcached 250-byte 上限的部署必須在儲存前對應用層鍵做雜湊；Redis 部署則有數個數量級的餘裕，但每存一個位元組都要付出記憶體。

**記憶體成本。** 每個鍵都和它的值一起佔用記憶體。對於容納 1 億筆小條目的快取，32-byte 鍵與 128-byte 鍵之間的差距約為 10 GB 額外 RAM。短而結構化的鍵（`v3:t:42:p:987`）在大規模下優於冗長的 JSON 編碼鍵。

**安全。** 快取鍵會出現在日誌、指標、追蹤與錯誤訊息中。它們 MUST NOT 包含機密：session token、bearer token 與認證標頭都不可放入。如果使用者身分必須參與鍵，使用雜湊過的識別字或不透明的內部 ID。

## 視覺化

```mermaid
flowchart LR
    Req[原始 HTTP 請求]
    Canon["正規化：<br/>小寫 host、排序 query、<br/>去除追蹤參數、<br/>解析 path dot 片段"]
    Tenant["加上租戶前綴：<br/>tenant:t_id:..."]
    Ver["加上版本代前綴：<br/>v3:tenant:t_id:..."]
    Vary["附加 Vary 選定的<br/>請求標頭"]
    Hash["雜湊或截斷<br/>到後端限制"]
    Slot[(快取槽)]

    Req --> Canon --> Tenant --> Ver --> Vary --> Hash --> Slot
```

## 範例

一個多租戶 SaaS 目錄 API 把 `GET /api/projects` 放在 CDN 與 Redis 之後做快取。邊緣驗證 bearer token，確認它屬於租戶 42。一個典型的進站請求帶著雜訊：

```
GET /api/projects?utm_source=newsletter&limit=20&sort=name&offset=0
Host: EXAMPLE.COM
Accept-Encoding: gzip, br
Authorization: Bearer <token>
```

邊緣先把 URL 正規化：host 轉小寫、剝除 `utm_*` 參數、其餘查詢參數按字母排序：

```
https://example.com/api/projects?limit=20&offset=0&sort=name
```

接著加上 schema 版本前綴，以及從已驗證 token 取得的租戶，並把協商出來的編碼作為 Vary 組件附加上去：

```
v3:tenant:42:https://example.com/api/projects?limit=20&offset=0&sort=name|ae=gzip
```

雜湊後這會變成約 40 bytes 的 Redis 鍵：`v3:42:ps:ab7f2e...`。Redis GET 要嘛回傳已快取的 payload，要嘛未命中並從源站填入槽。下次部署引入 schema 變更時，把全域前綴從 `v3` 升為 `v4` 就能原子地使每個 project 條目失效，完全不必直接操作 Redis。

## 最佳實踐

- **MUST** 讓每個鍵只對應一個語意上獨立的值，並 **SHOULD** 保持精簡，因為每多一個組件都會放大基數。
- **MUST** 在雜湊前先正規化，讓只差在查詢參數順序、host 大小寫或編碼的請求產生相同的鍵。
- **MUST** 從已驗證的憑證取得租戶或使用者組件，絕不使用未驗證的客戶端標頭。
- **SHOULD** 內嵌作用域前綴（schema 版本、租戶），以支援隔離與安全演進。
- **MUST NOT** 在鍵中放入機密，因為鍵經常會出現在日誌與追蹤中。

### 常見錯誤

1. **為了區分 mobile 與 desktop 而預設使用 `Vary: User-Agent`。** User-Agent 字串的基數達到數千；快取因此被切成數千個幾乎相同的小片，命中率崩盤。在邊緣正規化成低基數的 `X-Device-Class` 標頭，再對它套 Vary。

2. **在共用快取中忘記租戶作用域。** 沒有租戶前綴的話，租戶 A 的寫入可能會填到一個被租戶 B 的讀取拿走的槽。這個缺陷躲在一次只覆蓋一個租戶的測試裡，直到生產環境兩個租戶第一次打到同一條路徑時才爆開。以取自已驗證憑證的租戶身分一致地套用作用域，或使用實體分離的快取實例。

3. **沒有把查詢參數正規化就做快取。** `?a=1&b=2`、`?b=2&a=1`、`?a=1&b=2&utm_source=x` 的每一種排列都會雜湊到不同的槽。快取無聲無息地碎片化，唯一的症狀就是未命中率。雜湊前先排序並剝除。

4. **把 session token 或認證標頭放進快取鍵。** 快取鍵會出現在日誌、追蹤與錯誤回報中。把 bearer token 放進鍵中，就會把它洩漏到整個技術棧中的每一個觀測面。對身分做雜湊，或使用不透明的內部 ID。

5. **在擁有數億個鍵的快取中使用 32-bit 雜湊。** 依生日界計算，32-bit 雜湊只要約 77,000 個鍵，發生碰撞的機率就達到 50%。一次碰撞就會把錯誤的值回給使用者；在收到支援工單之前，你不會注意到。至少使用 64-bit 雜湊，大型快取用 128-bit，需要對抗攻擊者的碰撞抵抗性時用 SHA-256。

## 相關 BEE

- [BEE-9001](caching-fundamentals-and-cache-hierarchy.md) -- Caching Fundamentals and Cache Hierarchy：鍵存在於每一層，每一層的限制都會塑造合理鍵的樣子。
- [BEE-9002](cache-invalidation-strategies.md) -- Cache Invalidation Strategies：鍵是失效操作所使用的定址方案；本文涵蓋的版本代模式是其中一種失效策略。
- [BEE-9006](http-caching-and-conditional-requests.md) -- HTTP Caching and Conditional Requests：Cache-Control 與條件式再驗證建立在本文涵蓋的快取鍵組成之上，Vary 則是兩者間的明確橋樑。
- [BEE-9007](write-through-write-behind-write-around.md) -- 寫入直達、寫入延遲與寫入繞過快取：每一條寫入路徑都建立在本文設計的鍵之上。
- [BEE-9008](cache-aside-and-read-through-patterns.md) -- 旁路快取與直通讀取模式：兩種讀模式都建立在本文設計的鍵之上；版本代模式與 stale-read 競態的版本防護緩解手段自然組合。
- [BEE-9013](purge-strategies-and-surrogate-keys.md) -- 清除策略與代理鍵：代理鍵是與本文涵蓋的主要快取鍵平行的側索引定址方案，專為批次失效而設。

## 參考資料

- [RFC 9111 -- HTTP Caching, §2 Overview of Cache Operation](https://www.rfc-editor.org/rfc/rfc9111.html#name-overview-of-cache-operation) -- 將快取鍵定義為「快取用來挑選回應的資訊……至少由請求方法與目標 URI 組成」。
- [RFC 9111 -- HTTP Caching, §4.1 Calculating Cache Keys with the Vary Header Field](https://www.rfc-editor.org/rfc/rfc9111.html#name-calculating-cache-keys-with) -- 規範快取透過將 Vary 列出的請求標頭欄位納入快取鍵來區分回應。
- [RFC 3986 -- URI Generic Syntax, §6 Normalization and Comparison](https://www.rfc-editor.org/rfc/rfc3986.html#section-6) -- scheme 不區分大小寫且正式形式為小寫；dot 片段移除程序見 §5.2.4。
- [MDN -- Vary HTTP response header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Vary) -- 定義 Vary 並指出同一 URL 的所有回應必須使用相同的 Vary 值。
- [Fastly VCL -- vcl_hash subroutine](https://www.fastly.com/documentation/reference/vcl/subroutines/hash/) -- 預設雜湊包含 `req.url` 與 `req.http.host`，以及支援 purge-all 的 generation 值。
- [Fastly VCL -- req.hash](https://www.fastly.com/documentation/reference/vcl/variables/cache-object/req-hash/) -- 以 `set req.hash +=` 附加組件；必須包含 `req.vcl.generation`，purge-all 才能運作。
- [Varnish Users Guide -- Hashing](https://www.varnish.org/docs/users-guide/vcl-hashing/) -- 開源版 Varnish 以 `hash_data()` 組成雜湊。
- [Fastly Engineering Blog -- Best Practices: Using the Vary Header](https://www.fastly.com/blog/best-practices-using-vary-header) -- 關於 Vary: User-Agent 基數爆炸（10 萬筆請求中將近 8,000 個相異值）、同一樣本中 44 種原始 Accept-Encoding 值，與 Vary: Cookie 是「最獨特的請求標頭之一」的實務來源。
- [Cloudflare Docs -- Cache keys](https://developers.cloudflare.com/cache/how-to/cache-keys/) -- 預設快取鍵組成，以及 Cache Rules 如何自訂查詢字串、標頭、Cookie、host 與裝置類型組件。
- [Cloudflare Docs -- Query String Sort](https://developers.cloudflare.com/cache/advanced-configuration/query-string-sort/) -- 查詢快取前先把查詢字串排成一致的順序。
- [AWS -- Controlling the cache key with CloudFront cache policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/controlling-the-cache-key.html) -- CloudFront 快取政策指定哪些 HTTP 標頭、Cookie 與查詢字串進入快取鍵。
- [AWS -- Caching content based on query string parameters](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/QueryStringParameters.html) -- 參數順序與大小寫會影響快取；建議以一致的順序列出參數。
- [Memcached -- Protocol documentation](https://github.com/memcached/memcached/blob/master/doc/protocol.txt) -- 「鍵的長度上限設為 250 個字元……鍵不得包含控制字元或空白」。
- [Redis -- Keys and values](https://redis.io/docs/latest/develop/using-commands/keyspace/) -- 載明鍵的大小上限為 512 MB。
