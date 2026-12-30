---
id: 9013
title: 清除策略與代理鍵
state: draft
slug: purge-strategies-and-surrogate-keys
---

# [BEE-9013] 清除策略與代理鍵

:::info
清除（purge）是失效機制的執行層。[BEE-9002](cache-invalidation-strategies.md) 說明「何時」失效；本文說明「如何」執行清除，包括 URL、pattern 與代理鍵（surrogate key）三種機制、軟清除（soft purge）的位置，以及為何邊緣的清除是最終一致的。
:::

## 背景

[BEE-9002](cache-invalidation-strategies.md) §"Purge 與 Ban" 於表層區分兩個基本操作：purge 以確切 URL 刪除單一物件，ban 將符合某個模式的物件標記為無效。該表層處理是入口。大規模使用清除的營運者會遇到表層未回答的問題：一次寫入事件要如何使一批寫入方並不知道其 URL 的快取槽失效；熱門頁面被清除時，邊緣如何避免對源站發生 stampede；在清除發出後，某些邊緣仍會提供舊物件的時間窗口有多長；每小時一千次路徑失效的成本是多少。

本文涵蓋清除的粒度（URL、pattern、tag）、作為批次失效專用定址方案的代理鍵索引、與 RFC 5861 新鮮度擴充合成的軟清除、作為風險窗口的傳播延遲，以及決定哪種機制適合哪種工作負載的成本模型。

相關文章：[BEE-9011](cache-key-design.md) 涵蓋作為主要定址方案的快取鍵；代理鍵是為清除打造的平行定址方案。[BEE-9006](http-caching-and-conditional-requests.md) 涵蓋 HTTP 層的 `Cache-Control` 與 `stale-while-revalidate`。[BEE-9010](ttl-selection-and-jitter.md) 涵蓋作為每次清除失敗後兜底的 TTL。

## 清除粒度：URL、pattern、tag

實務上有三種粒度佔主導；每一種都在精度、批次大小與基礎設施成本之間取捨。

**URL 清除** 針對一個確切鍵。Fastly 的 `POST /purge/<cached_url>` 從每台快取伺服器移除該 URL 的物件。Cloudflare 的 `POST /zones/{zone_id}/purge_cache` 搭配 `{"files": [...]}` 做同樣的事。查詢是 O(1)，因為 URL 就是主鍵。這是精準工具：準確、便宜，並適用於寫入者明確知道哪個 URL 變更的情境。

**Pattern 清除** 以正規式、前綴或路徑 glob 匹配物件。Varnish 的 `ban` 指令（`ban req.url ~ "^/products/"`）與 CloudFront 的 invalidation paths（`/images/*`）是典型形式。評估成本在候選集合上為 O(N)；Varnish 把有效的 ban 放在清單中，查詢快取時以清單比對物件。背景執行緒 ban lurker 會提前比對物件並協助淘汰舊的 ban，但只能處理沒有引用請求內容的 ban。當子樹夠整齊到能以 pattern 表達時，pattern 清除適合「讓這個 URL 子樹失效」。

**Tag 清除** 透過側邊索引觸及物件。源站在回應上送出 `Surrogate-Key`（Fastly）、`Cache-Tag`（Cloudflare）或由營運者命名的 tag 標頭（CloudFront）；CDN 把每個物件連同其 tag 集合一起儲存；清除 `post-42` 就能用一次呼叫觸及所有被標記 `post-42` 的物件。查詢成本為 O(K)，其中 K 是該 tag 下的物件數。即使實體 X 沒有乾淨的 URL pattern，tag 清除也能做到「使衍生自 X 的所有東西失效」。

工作負載的形狀決定選擇。單一 URL 寫入適用 URL 清除；結構化子樹改寫適用 pattern 清除；衍生出多個視圖的實體寫入適用 tag 清除。許多團隊會混用：定點失效用 URL 清除，跨 URL pattern 的批次失效用代理鍵。

## 代理鍵與 cache tags

代理鍵是應用層提供的 tag，用來命名一組快取物件。源站在回應標頭中列出一或多個 tag；邊緣 CDN 以 tag 集合索引每個快取物件；清除時，tag 名稱透過索引解析為物件集合，每個物件被逐出或標為 stale。

Fastly 使用 `Surrogate-Key` 回應標頭，tags 以**空格分隔**（在傳送給客戶端之前會被剝除）。單一 key 最大 1,024 bytes；整個標頭值最大 16,384 bytes。解析時只要達到任一上限，Fastly 就會忽略目前的 key 與其後所有 key。清除 API 有兩種形式：`POST /service/<sid>/purge/<key>` 清除單一 key，`POST /service/<sid>/purge` 透過 JSON body 或 `Surrogate-Key` 請求標頭在一次批次請求中接受最多 256 個 key。

Cloudflare 使用 `Cache-Tag`，tags 以**逗號分隔**。每個快取資源上限為 1,000 個 tag，單一 tag 最長 1,024 bytes，且所有回應標頭合計不得超過 128 KB。超出的 tag 不會阻止回應被快取，但以該 tag 清除時可能漏掉這個物件。清除 API 為 `POST /zones/{zone_id}/purge_cache` 附帶 `tags` 欄位，預設每次請求最多 100 個 tag。Cache tag 清除在 Free、Pro、Business 與 Enterprise 方案均可使用，各有不同的速率限制（Free：每分鐘 5 次；Enterprise：每秒 50 次）。

CloudFront 在 2026 年 4 月加入以 cache tag 失效的功能。Distribution 透過 `CacheTagConfig` 指定承載逗號分隔 tag 的回應標頭，失效項目則是加上 `#` 前綴的 tag，例如 `#post-42`。CloudFront 只使用標頭的前 50 個項目與前 8,192 bytes；單一 tag 最長 256 字元，比對時不分大小寫。未設定 `CacheTagConfig` 的 distribution 會忽略這個標頭。

關於 tag 基數的設計建議：

- **每個物件的 tag 數**：平均維持在十到數十個的低段。常見形狀是 entity、parent、type、listing：`post-42 author-7 type-post listing-homepage listing-tag-rust`。超出供應商上限的 tag 無法可靠地用於清除，而 CloudFront 的上限是 50 個。
- **每個 tag 下的物件數**：每個符合的物件在下次請求時都要重新取得，因此涵蓋大半個網站的 tag，對源站的影響等同於全清除。這類 tag 應該拆分，或改用軟清除。
- **tag 命名**：使用來自資料模型的穩定識別子。`post-<id>` 在重構後依然存活；`homepage-en-2026-04` 每次版面變更都會換掉，留下孤兒 tag。
- **孤兒 tag**：tag 只有在至少一個快取物件引用它時才存在。對不存在的 tag 發出清除為 no-op，所以淘汰 tag 不花成本。

應用端的發送是機械化的。回應寫入者收集對回應有貢獻的實體 ID，然後把它們拼入標頭：

```python
def emit_post_page(post_id):
    post = db.fetch_post(post_id)
    tags = [f"post-{post_id}", f"author-{post.author_id}", "type-post"]
    response.headers["Surrogate-Key"] = " ".join(tags)
    return render(post)
```

該 post 被編輯時，應用發出一次 `post-42` 清除，所有引用到 post 42 的快取視圖就一起失效。

## 軟清除與 RFC 5861 合成

硬清除立即把物件從快取中移除。該 URL 的下次請求會未命中並打到源站。若清除當下該物件有 N 個同時讀取者，每個都會變成未命中；源站看到與讀取量成正比的爆發。這就是被營運者動作按需觸發的 [BEE-9005](cache-stampede-and-thundering-herd.md) thundering-herd 形狀。

軟清除把物件標為 stale 而非移除，藉此避免爆發。若回應也允許提供 stale 內容，後續請求會先取得 stale 物件，快取則在背景向源站重新驗證。原本的爆發變成背景刷新，使用者感受到的延遲仍是快取命中的延遲。

HTTP 層的機制是 RFC 5861 的 `stale-while-revalidate=<seconds>` Cache-Control 擴充。該 RFC 把它定義為：「快取 MAY 在回應變 stale 後，在所指示的秒數內仍提供該回應。」帶有 `Cache-Control: max-age=600, stale-while-revalidate=30` 的回應保持新鮮 600 秒，然後在額外 30 秒內可作為 stale 提供，而重新驗證請求在背景執行。`stale-if-error=<seconds>` 則與 500/502/503/504 錯誤組合：若源站回傳錯誤，stale 物件可在過期後 N 秒內仍滿足請求。

軟清除把營運者發起的失效接進同一個機制。Fastly 的 API 以 `fastly-soft-purge: 1` 標頭在清除請求上觸發；該操作把受影響的物件標為 stale 而非不可存取，所以物件仍可使用。只標記為 stale 還不夠：Fastly 建議使用軟清除之前，先設定 `stale_while_revalidate`，並同時設定 `stale_if_error`。若沒有 stale-while-revalidate 窗口，下一個請求就得等待源站重新驗證。關於標準涵蓋的一個註記：RFC 9111 §4.2.4 定義快取可提供 stale 回應的一般條件，但並未規範性地納入 RFC 5861；實作軟清除的快取要仰賴該擴充取得 stale-while-revalidate 語意。

當源站重新計算昂貴，或被清除的 URL 有大量同時讀取時，軟清除是正確的預設。當舊值錯到連重新驗證完成前都不能再提供時（價格錯誤、權限過期、安全相關內容），硬清除才合適。

## 清除傳播延遲

清除在邊緣之間是最終一致的。清除 API 回 200 的那一刻，只有清除調度器知道這個消息。每個邊緣快取必須接收指令並更新本地索引，才會停止提供舊物件。API 回應與全域傳播之間的窗口就是風險。

Fastly 的工程部落格指出，URL 或 surrogate key 清除在所有 POP 上「大約 150ms 內應可完成」，而且「幾乎總是在 250ms 內完成」。CloudFront 文件說明，失效請求會在「數秒內」轉送到所有邊緣位置；AWS 在 2026 年公布的數字是，失效在 P95 下 5 秒內生效，包含狀態回報的端到端完成時間在 P95 下為 25 秒內。Cloudflare 則描述其清除架構以低於 150 ms 為設計目標。這些都是供應商對一般情況的描述，並非保證，請從自己的服務區域實測。

對系統設計有三個後果。**與使用者可見事件賽跑。** 12:00:00 的價格變更搭配 12:00:00.000 發出的清除，在某些邊緣仍可能繼續提供舊價格：Fastly 上不到一秒，CloudFront 上可能有數秒。必須在整點準時顯示新價格的促銷頁，必須提早幾秒發出清除，並接受某些邊緣會提早顯示新價格。**多邊緣驗證。** 對正確性要求高的清除，會以多個邊緣 POP 重新請求驗證，確認每個都回傳新物件；驗證窗口本身就是「清除何時算完成」的下界。**軟清除緩和的是負載，陳舊時間反而較長。** 邊緣收到軟清除後，仍可在重新驗證期間再提供一次舊物件，因此每個邊緣會按自己的速度收斂，不會出現硬清除造成的未命中爆發，但舊值可見的時間也會延長。

## 視覺化

```mermaid
flowchart LR
    Write[寫入事件：<br/>post-42 被編輯]
    Purge["發出清除：<br/>POST /service/&lt;sid&gt;/purge/post-42<br/>搭配 fastly-soft-purge: 1"]
    Dispatcher[CDN 清除調度器]
    Index[Tag 索引：<br/>post-42 → 物件]
    Edge1[邊緣 PoP 1]
    Edge2[邊緣 PoP 2]
    Edge3[邊緣 PoP 3]
    Read["讀取者在傳播期間<br/>打到邊緣 N"]
    Stale[提供 stale +<br/>觸發背景重新驗證]
    Fresh[從源站提供 fresh<br/>重新快取、清除 stale 旗標]

    Write --> Purge --> Dispatcher
    Dispatcher --> Index
    Index --> Edge1
    Index --> Edge2
    Index --> Edge3
    Read --> Stale --> Fresh
```

## 範例

一個部落格平台把文章頁、作者頁、tag 列表與首頁都放在 CDN 後面。每個回應都送出代理鍵集合：

| URL | Surrogate keys |
| --- | --- |
| `/posts/42` | `post-42 author-7 type-post` |
| `/authors/7` | `author-7 post-42 post-37 type-author-profile` |
| `/tags/rust` | `listing-tag-rust post-42 post-40 type-listing` |
| `/`（首頁） | `listing-homepage post-42 post-41 type-listing` |
| `/posts/42/comments` | `post-42 comments-of-post-42` |

每個列表都帶有它所顯示文章的 key，所以編輯 post 42 只需要清除 `post-42` 一次。這次清除會觸及文章頁、留言、作者頁、tag 列表與首頁，包括所有顯示文章標題的地方。清除請求帶有 `Fastly-Soft-Purge: 1`，回應也設定了 `stale-while-revalidate`，因此受影響的 URL 不會變成硬未命中；每個邊緣在背景重新驗證時，仍會提供 stale 版本。顯示大量文章的列表需要分頁，才能維持在供應商的 tag 上限內。

列表成員改變時需要另一個 key。post 42 新增 `rust` tag 時，該列表還沒有 `post-42`，所以應用也要清除 `listing-tag-rust`。基於同樣的理由，發布新文章時要清除 `listing-homepage` 與作者的 key。

團隊的監控在清除 API 回傳之後的 250ms 由三個地理上遠隔的邊緣重新請求每個受影響 URL，藉此追蹤清除到全域觀測的延遲。這個時間與 Fastly 公布的數字一致。CloudFront 則從 30 秒開始，略高於公布的端到端完成時間 P95，再依實測結果調整。

## 最佳實踐

- **MUST** 讓清除操作具備冪等性，重試與重複執行都不會改變結果。
- **SHOULD** 在同步未命中爆發會傷害源站時，優先使用已設定 stale-while-revalidate 窗口的軟清除。若再提供一次舊值就會造成傷害，則使用硬清除。
- **MUST** 把每個物件的代理鍵數量控制在供應商上限以下。
- **MUST** 把清除傳播視為最終一致，並讓讀取能容忍部分邊緣仍提供舊物件。
- **SHOULD** 在每次清除之外保留 TTL，避免遺失一次清除就讓舊物件永遠留存。

### 常見錯誤

1. **每個物件無上界的 tag 基數。** 頁面為每個訪客段別送出一個代理鍵：`user-123 user-456 user-789 ...`。標頭超過供應商上限（Fastly 為 16 KB，Cloudflare 為 1,000 個 tag，CloudFront 為 50 個 tag）。回應仍會被快取，但超出上限的 tag 不起作用，之後清除時會漏掉物件，而且不會出現錯誤。把每個物件的 tag 數控制在十到數十個的低段，並以客群或實體作為 tag，不要以個別使用者作為 tag。

2. **使用者請求尺度上的 pattern 清除。** 部署 hook 在每次目錄更新時都跑 `ban req.url ~ "^/products/"`，一小時數千次。Varnish 的 ban list 會變長，查詢快取時要比對更多 ban，消耗更多 CPU。ban lurker 在這裡幫不上忙：它沒有請求物件，無法評估 `req.*`。批次清空時，應把 URL 複製到回應標頭（`set beresp.http.url = bereq.url;`），再對 `obj.http.url` 下 ban，ban lurker 就能處理。把實體級失效改成代理鍵；保留 pattern 清除給批次清空。

3. **熱讀取 URL 上使用硬清除。** 部署視窗期間首頁被硬清除每分鐘兩次。每次清除都跟著一陣同時未命中暴增，可能讓源站 CPU 飽和。改用帶 `stale-while-revalidate=60` 的軟清除；使用者可感知的延遲保持平穩，源站每個邊緣看到一次刷新，不會每個同時請求各觸發一次。

4. **把清除傳播當成同步的。** 管線發出 `PURGE` 後立即發布連結到該商品的「價格已更新」社群貼文。在清除傳播完成前點擊連結的使用者，仍可能落在仍提供舊價格的邊緣。在使用者可見事件之前先發清除，或先請求多個邊緣驗證傳播完成。

5. **事件驅動量下的 CloudFront 按路徑 invalidation。** 一個團隊每次編輯失效 50 條路徑，每小時 200 次編輯：每小時 10,000 條，每天 240,000 條，而免費額度是每月 1,000 條。可以用結尾萬用字元合併（`/products/42/*` 算一條路徑），或改用 cache tag 失效；一個 tag 項目無論符合多少物件都只算一條，並與路徑共用每月 1,000 條的額度。

## 相關 BEE

- [BEE-9002](cache-invalidation-strategies.md) -- Cache Invalidation Strategies：框定 when；本文涵蓋 how。Purge vs. Ban 在該處引入、在此處具體化。
- [BEE-9005](cache-stampede-and-thundering-herd.md) -- Cache Stampede and Thundering Herd：軟清除是營運者發起的 stampede 緩解，與讀取端機制（mutex、singleflight、XFetch）處理同一種形狀。
- [BEE-9006](http-caching-and-conditional-requests.md) -- HTTP Caching and Conditional Requests：`Cache-Control`、`stale-while-revalidate` 與 `stale-if-error` 是軟清除合成的協定層槓桿。
- [BEE-9010](ttl-selection-and-jitter.md) -- TTL Selection, Jitter, and Probabilistic Early Expiration：TTL 兜底每次清除；若清除事件遺失，TTL 界定陳舊窗口。
- [BEE-9011](cache-key-design.md) -- Cache Key Design：URL 清除定址的是主要快取鍵；代理鍵是為批次失效平行打造的定址方案。

## 參考資料

- [Fastly Documentation -- Working with surrogate keys](https://www.fastly.com/documentation/guides/full-site-delivery/purging/working-with-surrogate-keys/) -- 代理鍵為空格分隔，放在 `Surrogate-Key` 回應標頭；每個 key 上限 1,024 bytes；整個標頭值上限 16,384 bytes；達到上限後，目前的 key 與其後所有 key 都會被忽略。
- [Fastly Documentation -- Getting started with purging](https://www.fastly.com/documentation/guides/full-site-delivery/purging/getting-started-with-purging/) -- 清除類型，以及軟清除與硬清除的差異。
- [Fastly Documentation -- Soft purges](https://www.fastly.com/documentation/guides/full-site-delivery/purging/soft-purges/) -- 建議使用軟清除前先設定 `stale_while_revalidate` 與 `stale_if_error`。
- [Fastly Blog -- Is purging still the hardest problem in computer science?](https://www.fastly.com/blog/is-purging-still-the-hardest-problem-in-computer-science) -- 清除傳播約 150ms，幾乎總是在 250ms 內完成。
- [Fastly Documentation -- Purging API reference](https://www.fastly.com/documentation/reference/api/purging/) -- `POST /purge/<cached_url>` 做 URL 清除，`POST /service/<sid>/purge/<key>` 做單鍵清除，`POST /service/<sid>/purge` 做最多 256 個 key 的批次；`fastly-soft-purge: 1` 標頭觸發軟清除。
- [Cloudflare Docs -- Cache Tags purge](https://developers.cloudflare.com/cache/how-to/purge-cache/purge-by-tags/) -- `Cache-Tag` 是逗號分隔的回應標頭；每個快取資源 1,000 個 tag，單一 tag 1,024 bytes；超出的 tag 不影響快取，但清除時可能被漏掉。
- [Cloudflare Docs -- Purge cache](https://developers.cloudflare.com/cache/how-to/purge-cache/) -- 按 tag、hostname、prefix 清除在 Free、Pro、Business、Enterprise 均可使用，各方案有不同的速率限制（Free：每分鐘 5 次；Enterprise：每秒 50 次）。
- [Cloudflare Blog -- Instant Purge for all](https://blog.cloudflare.com/instant-purge-for-all/) -- 說明以低於 150 ms 為目標的清除架構。
- [Cloudflare API -- Zone purge endpoint](https://developers.cloudflare.com/api/cache/methods/purge/) -- `POST /zones/{zone_id}/purge_cache` 接受 `tags`、`hosts`、`prefixes`、`files` 或 `purge_everything`。
- [AWS -- Invalidating files (CloudFront Developer Guide)](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation.html) -- CloudFront 透過 invalidation paths 在 TTL 到期前移除快取內容；萬用字元路徑（`/images/*`）計費上算一條。
- [AWS -- Invalidating content by cache tags](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/invalidation-by-tags.html) 與 [What you need to know when invalidating tags](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/invalidation-specifying-tags.html) -- `CacheTagConfig`、`#` 前綴，以及 50 個項目、8,192 bytes、256 字元的上限。
- [AWS -- Invalidate files](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation_Requests.html) -- 失效請求會在數秒內轉送到所有邊緣位置。
- [AWS Networking Blog -- Manage caches with precision using CloudFront invalidation by cache tag](https://aws.amazon.com/blogs/networking-and-content-delivery/manage-caches-with-precision-using-amazon-cloudfront-invalidation-by-cache-tag/)（2026）-- 生效時間與端到端完成時間的 P95 數字。
- [AWS -- Paying for file invalidation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/PayingForInvalidation.html) -- 每個 AWS 帳戶每月免費 1,000 條失效路徑；超過後每條路徑獨立計費，無論匹配多少檔案；tag 項目共用同一額度。
- [Varnish Users Guide -- Purging and banning](https://www.varnish.org/docs/users-guide/purging/) -- ban list、ban lurker，以及為何應避免在 ban 中使用 `req.*`。
- [RFC 5861 -- HTTP Cache-Control Extensions for Stale Content](https://www.rfc-editor.org/rfc/rfc5861.html) -- 將 `stale-while-revalidate=<seconds>` 定義為「快取 MAY 在回應變 stale 後，在所指示的秒數內仍提供該回應」；`stale-if-error=<seconds>` 適用於 500、502、503、504 錯誤；兩者皆與 `max-age` 加法合成。
- [RFC 9111 -- §4.2.4 Serving Stale Responses](https://www.rfc-editor.org/rfc/rfc9111.html#name-serving-stale-responses) -- 若被 `no-cache`、`must-revalidate`、`s-maxage` 或 `proxy-revalidate` 禁止，快取 MUST NOT 提供 stale；在斷線、客戶端 `max-stale` 或擴充指令下允許；RFC 5861 僅以參考方式（informative reference）提及。
