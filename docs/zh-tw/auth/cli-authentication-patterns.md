---
id: 1012
title: CLI 認證模式
state: draft
slug: cli-authentication-patterns
---

# [BEE-1012] CLI 認證模式

:::info
命令列工具是公開的 OAuth 用戶端（public client）：隨執行檔散布的任何內容都能被取出，所以它無法保管 client secret。CLI 與瀏覽器在同一台機器上時，使用授權碼流程搭配 PKCE 與 loopback redirect；device flow 只當作有限制的備援；取得的 token 則存放在作業系統的憑證儲存區。
:::

## 背景

要求輸入帳號密碼的 CLI 必須親自處理密碼，最後往往把密碼存下來，或換成長效 token。OAuth 把登入移到使用者的瀏覽器，CLI 只會接觸到可以限制範圍、設定期限並撤銷的 token。

相關規則來自四份規格：

- **RFC 8252**（2017，BCP 212）規範原生應用程式。它要求使用外部瀏覽器、禁止內嵌 user-agent，並說明三種 redirect 方式，其中包含 loopback 介面。
- **RFC 8628**（2019）定義 device authorization grant，適用於沒有瀏覽器或不便輸入文字的裝置。
- **RFC 9700**（2025，BCP 240）是目前的 OAuth 安全基準。公開用戶端 MUST 使用 PKCE；機密用戶端則為 RECOMMENDED。
- **RFC 10027**（2026 年 8 月，BCP 247）規範在一台裝置開始、在另一台裝置完成的流程，說明攻擊者如何以釣魚方式利用這類流程，以及哪些情況不應使用。

PKCE（Proof Key for Code Exchange，RFC 7636）保護的是瀏覽器流程。Device flow 不使用授權碼，PKCE 也無法防範下文說明的釣魚攻擊。

## 視覺化

授權碼流程搭配 PKCE 與 loopback redirect：

```mermaid
sequenceDiagram
    participant User as 使用者
    participant CLI
    participant Browser as 瀏覽器
    participant AS as 授權伺服器

    Note over CLI: 產生 code_verifier（32 個隨機位元組）<br/>code_challenge = S256(code_verifier)<br/>產生 state<br/>監聽 127.0.0.1，由作業系統指派 port P

    CLI->>Browser: 開啟授權 URL，帶上 code_challenge、<br/>state、redirect_uri=http://127.0.0.1:P/callback
    Browser->>AS: GET /authorize
    AS->>Browser: 登入與同意頁面
    User->>Browser: 核准
    AS->>Browser: 302 至 http://127.0.0.1:P/callback?code=...&state=...
    Browser->>CLI: GET /callback

    Note over CLI: state 不符就拒絕

    CLI->>AS: POST /token<br/>code、code_verifier、client_id、redirect_uri
    AS->>AS: 檢查 S256(code_verifier) == code_challenge
    AS-->>CLI: access_token、token_type、<br/>expires_in、refresh_token（選用）

    Note over CLI: 存入作業系統的憑證儲存區
```

Device authorization grant，用於沒有可用瀏覽器的機器：

```mermaid
sequenceDiagram
    participant User as 使用者
    participant CLI
    participant AS as 授權伺服器
    participant Other as 使用者的另一台裝置

    CLI->>AS: POST /device_authorization<br/>client_id、scope
    AS-->>CLI: device_code、user_code、verification_uri、<br/>interval、expires_in

    CLI->>User: 顯示 verification_uri、user_code，<br/>以及「只有自己發起登入時才繼續」

    loop 每隔 interval 秒
        CLI->>AS: POST /token<br/>grant_type=urn:ietf:params:oauth:grant-type:device_code<br/>device_code、client_id
        AS-->>CLI: authorization_pending<br/>（slow_down：interval 增加 5 秒）
    end

    User->>Other: 開啟 verification_uri，輸入 user_code
    Other->>AS: 登入、檢查請求內容、核准

    CLI->>AS: POST /token（下一次輪詢）
    AS-->>CLI: access_token、token_type、<br/>expires_in、refresh_token（選用）
```

## 範例

名為 `example-cli` 的 CLI 以瀏覽器流程登入。以下 Python 程式碼只用到標準函式庫。`challenge_for` 的結果與 RFC 7636 附錄 B 的測試向量一致。

### 步驟 1：建立 PKCE 組合並取得授權碼

```python
import base64, hashlib, secrets, time, urllib.parse, webbrowser
from http.server import BaseHTTPRequestHandler, HTTPServer

def b64url(raw: bytes) -> str:
    return base64.urlsafe_b64encode(raw).rstrip(b"=").decode("ascii")

def challenge_for(verifier: str) -> str:
    return b64url(hashlib.sha256(verifier.encode("ascii")).digest())

def get_code(authorize_url, client_id, scope, challenge, wait=300):
    state = b64url(secrets.token_bytes(32))
    result = {}

    class Callback(BaseHTTPRequestHandler):
        timeout = 5  # drop a connection that sends nothing

        def do_GET(self):
            url = urllib.parse.urlsplit(self.path)
            params = dict(urllib.parse.parse_qsl(url.query))
            ok = url.path == "/callback" and secrets.compare_digest(
                params.get("state", "").encode(), state.encode())
            self.send_response(200 if ok else 400)
            self.end_headers()
            self.wfile.write(b"You can close this tab." if ok else b"Invalid request.")
            if ok:
                result.update(params)

        def log_message(self, *args):
            pass  # keep the code out of the terminal

    with HTTPServer(("127.0.0.1", 0), Callback) as server:  # port 0: the OS picks one
        redirect_uri = f"http://127.0.0.1:{server.server_port}/callback"
        webbrowser.open(authorize_url + "?" + urllib.parse.urlencode({
            "response_type": "code",
            "client_id": client_id,
            "redirect_uri": redirect_uri,
            "scope": scope,
            "state": state,
            "code_challenge": challenge,
            "code_challenge_method": "S256",
        }))
        server.timeout = 1
        deadline = time.monotonic() + wait
        while not result and time.monotonic() < deadline:
            server.handle_request()

    if "code" not in result:
        raise RuntimeError(result.get("error", "login timed out"))
    return result["code"], redirect_uri
```

呼叫方式如下：

```python
verifier = b64url(secrets.token_bytes(32))  # 43 characters, 256 bits of entropy
code, redirect_uri = get_code(
    "https://auth.example.com/authorize", "example-cli",
    "projects:read", challenge_for(verifier))
```

Verifier 在送出 token 請求前只留在 CLI 的記憶體中，瀏覽器 URL 只會帶上 challenge。RFC 7636 §4.1 要求 verifier 為 43 到 128 個 unreserved 字元，§7.1 建議至少具備 256 bits 的熵，32 個隨機位元組即可滿足。

監聽端綁定 `127.0.0.1`，其他機器無法連線。它會忽略缺少 `state` 或 `state` 錯誤的 callback 並繼續等待，因此不相干的請求無法中斷登入，也無法注入授權碼。如果 CLI 會連到多個授權伺服器，還需要防範 mix-up 攻擊：RFC 9700 §2.1 建議檢查 RFC 9207 定義的 `iss` 參數。

### 步驟 2：交換授權碼

```http
POST /token HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code
&code=AC
&client_id=example-cli
&redirect_uri=http%3A%2F%2F127.0.0.1%3A61512%2Fcallback
&code_verifier=dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk
```

為了方便閱讀，請求內容分成多行顯示。伺服器計算 `code_verifier` 的雜湊，並與授權請求中的 `code_challenge` 比對；不相符時回傳 `invalid_grant`。成功時回傳：

```json
{
  "access_token": "2YotnFZFEjr1zCsicMWpAA",
  "token_type": "Bearer",
  "expires_in": 3600,
  "refresh_token": "tGzv3JOkF0XG5Qx2TlKWIA"
}
```

RFC 6749 §5.1 規定回應必須包含 `access_token` 與 `token_type`，refresh token 則為選用。CLI 只會把 access token 送到 API。

### 步驟 3：儲存 token

把 token 存入作業系統的憑證儲存區：macOS 的 Keychain、Windows 的 Credential Manager，或 Linux 上的 Secret Service 提供者。若沒有可用的儲存區（例如在容器中），應告知使用者，並退回到只有使用者本人能讀取的檔案：

```python
import json, os, tempfile

def save_fallback(path, tokens):
    folder = os.path.dirname(path)
    os.makedirs(folder, mode=0o700, exist_ok=True)
    os.chmod(folder, 0o700)
    fd, tmp = tempfile.mkstemp(dir=folder)  # created with mode 0600
    try:
        with os.fdopen(fd, "w") as f:
            json.dump(tokens, f)
        os.replace(tmp, path)
    except BaseException:
        os.unlink(tmp)
        raise
```

`mkstemp` 建立的檔案權限就是 0600，其他使用者在任何時間點都無法讀取 token。重新命名會一次取代舊檔案。POSIX 權限無法保護 Windows 上的檔案，在 Windows 使用備援檔案時，只能依靠使用者設定檔目錄的存取控制。

## 最佳實踐

### 登入

- **MUST** 把 CLI 視為公開用戶端。隨執行檔散布的 `client_secret` 不具機密性（RFC 8252 §8.5）。
- **MUST** 在瀏覽器流程使用 PKCE 與 `S256`，每次登入都建立新的 verifier，絕不退回 `plain`。
- **MUST** 開啟使用者自己的瀏覽器。RFC 8252 禁止以內嵌 web view 進行授權請求。
- **SHOULD** 使用 loopback redirect，採用 IP 字面值 `127.0.0.1` 或 `[::1]`，並由作業系統指派 port。RFC 8252 §8.3 不建議使用 `localhost`。
- **SHOULD** 送出 `state`，並在每次 callback 時檢查。
- **SHOULD** 只在同一台機器上無法使用瀏覽器時提供 device flow，並且必須搭配下文的緩解措施。

### 處理 token

- **SHOULD** 把 token 存入作業系統的憑證儲存區。權限 0600 的檔案只能作為文件載明的備援，使用時應告知使用者。
- **MUST** 以核發給該 API 的 access token 呼叫 API。**MUST NOT** 把 ID token 當作 API 憑證。
- **SHOULD** 要求最小的 scope 與較短的 access token 效期。核發給公開用戶端的 refresh token MUST 綁定持有者，或在每次使用時輪替（RFC 9700 §2.2.2）。
- **SHOULD** 在登出時撤銷 refresh token，並同時刪除本機副本（RFC 7009）。
- **SHOULD** 在 CI 中使用工作負載身分（workload identity）取代真人登入。無法使用時，改用限定範圍且有到期日的 token，並存放在 CI 系統的機密儲存區。

### 常見錯誤

1. **只註冊一個固定的 loopback port。** 兩個登入同時進行時會衝突，port 被其他程式占用時登入也會失敗。RFC 8252 §7.3 要求授權伺服器接受 loopback IP redirect 使用任何 port。各家支援程度不同，請自行確認：Google 的文件說明可在 `127.0.0.1` 使用隨機 port；Microsoft Entra 的文件說明比對 `localhost` redirect 時會忽略 port。

2. **在授權 URL 中送出 `code_verifier`。** 能讀到該 URL 的人就能兌換攔截到的授權碼。只能送出 challenge。

3. **因為用了 PKCE 就省略 `state` 檢查。** RFC 9700 §2.1 允許用戶端依靠 PKCE 防範 CSRF，但前提是已確認授權伺服器支援 PKCE。如果伺服器默默忽略 challenge，callback 與這次登入之間就沒有任何關聯，攻擊者可以讓 CLI 登入攻擊者的帳號。檢查 `state` 只需要一次比對，還能阻擋 RFC 9700 §4.8 的 PKCE 降級攻擊，也就是攻擊者從請求中移除 `code_challenge`。

4. **以命令列參數或 export 傳遞 token。** 參數會出現在程序清單中，兩者也都會留在 shell 歷史紀錄裡。環境變數還會由所有子程序繼承。應從標準輸入或憑證儲存區讀取 token。

5. **兩個程序同時更新 token。** 使用 refresh token 輪替時，第二個程序送出的 token 已經用過。伺服器可能視為遭竊，並撤銷有效的 token。更新前先取得鎖，取得後再重新讀取已儲存的 token。

## 選擇登入流程

| 情境 | 流程 |
|---|---|
| CLI 與瀏覽器在同一台機器上 | 授權碼流程，搭配 PKCE 與 loopback redirect |
| CLI 透過 SSH 執行，使用者本機有瀏覽器 | 同一流程，以 SSH 轉送 loopback port；port 必須事先得知 |
| 沒有瀏覽器，也無法轉送 port | Device authorization grant，搭配下文的緩解措施 |
| CI 或其他無人在場的工作 | 工作負載身分聯合，或限定範圍且會到期的 token |

RFC 8252 §7.2 在平台支援的情況下，優先建議使用 claimed `https` redirect，因為作業系統會驗證 URL 的擁有者。該機制是為已安裝的應用程式設計，能開啟本機 port 的 CLI 通常使用 loopback。Loopback 也有限制：RFC 8252 §8.1 提醒，在某些系統上，其他應用程式可以存取同一個 loopback 介面並攔截授權碼，因此這種方式同樣必須使用 PKCE。

有些供應商的行為與「公開用戶端不需要 secret」的規則不同。Google 的桌面應用程式指南把 token 請求中的 `client_secret` 列為選用，並說明用戶端無法保密。開發者則在 Google 論壇回報，缺少這個值時 token endpoint 仍會拒絕請求。截至 2026-12-30，我們沒有找到能釐清此事的官方說明，請以自己的 client 測試。如果必須隨程式散布這個值，就把它當作公開資訊。

### 現行 CLI 的做法

以下內容於 2026-12-30 對照各工具的文件。預設值會變動，引用任何一列之前請先查看連結。

| CLI | 互動式登入 | 憑證存放位置 |
|---|---|---|
| [GitHub CLI](https://cli.github.com/manual/gh_auth_login) | 文件稱為瀏覽器流程；其 [OAuth 函式庫](https://github.com/cli/oauth)先嘗試 device flow，再退回 web application flow | 系統憑證儲存區，備援為明文檔案 |
| [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html)（`aws configure sso`） | 自 2.22.0 起預設使用 PKCE；加上 `--use-device-code` 則使用 device authorization | `~/.aws/sso/cache` 下的檔案，或 AWS credential daemon |
| [Codex CLI](https://learn.chatgpt.com/docs/auth) | 瀏覽器搭配 localhost callback；device code 登入為測試版 | 檔案或作業系統憑證儲存區，由設定決定 |
| [Claude Code](https://code.claude.com/docs/en/authentication) | 瀏覽器；redirect 無法運作時改為貼上代碼 | macOS 使用 Keychain；Linux 使用權限 0600 的檔案 |
| [Stripe CLI](https://docs.stripe.com/cli/login) | 瀏覽器，由使用者確認配對碼 | 可用時存入作業系統憑證儲存區 |
| [Vercel CLI](https://vercel.com/changelog/new-vercel-cli-login-flow) | OAuth 2.0 device flow | 引用頁面未說明 |
| [npm](https://blog.github.com/changelog/2025-12-09-npm-classic-tokens-revoked-session-based-auth-and-cli-token-management-now-available/) | `npm login` 核發效期兩小時的 session token | [`.npmrc` 檔案](https://docs.npmjs.com/cli/v11/commands/npm-login) |

`gcloud auth login --no-browser` 有時會被誤認為 device flow。它會印出一段指令，必須在[另一台裝有瀏覽器與 gcloud CLI 的機器](https://docs.cloud.google.com/sdk/gcloud/reference/auth/login)上執行。

## Device Flow 的釣魚風險

:::warning
在 device flow 中，核准登入的人可能與發起登入的人不同。攻擊者在自己的機器上發起登入，把 user code 傳給受害者，然後等待。受害者開啟真正的登入頁、通過 MFA 並核准，token 就會送到攻擊者的 CLI。
:::

RFC 8628 §5.4 稱之為遠端釣魚（remote phishing）。登入頁是真的，檢查網址沒有幫助，受害者還會替攻擊者完成 MFA。2025 年 2 月，Microsoft 說明了代號 Storm-2372 的組織以這種手法攻擊政府與企業。Microsoft 建議盡可能封鎖 device code flow。

RFC 10027 §6.2.1.5 對這個 grant 的使用設下限制：

- 只有在其他跨裝置協定都不可行時才使用。
- 受保護的資源屬於敏感、高價值或業務關鍵時，避免使用。
- 一律搭配額外的緩解措施，例如鄰近性檢查或預先註冊的裝置。
- CLI 與瀏覽器在同一台裝置上時，不要使用。

如果你的 CLI 確實需要 device flow，兩端都要負責。沒有任何單一措施足以應付。

**CLI 端：**

- 預設使用 loopback 流程，device flow 則由使用者以 `--device` 之類的選項明確啟用。
- 顯示驗證網址與 user code 時一併警告：「只有自己發起這次登入時才繼續。絕對不要輸入別人傳給你的代碼。」
- 即使提供會自動帶入代碼的連結或 QR code，仍要顯示 user code。這是 RFC 8628 §3.3.1 的要求。
- 只要求指令所需的 scope。

**授權伺服器端：**

- 顯示提出請求的應用程式、來源位置與要求的權限。請使用者確認是自己發起請求，且代碼與自己裝置上顯示的相同。「拒絕」至少要和「核准」一樣明顯。
- User code 的效期要短且只能使用一次，並對代碼的申請與輸入都設速率限制。短效期可以削弱以電子郵件寄送的代碼，但擋不住正在與受害者即時對話的攻擊者。
- 限制誰能發起流程：逐一為 client 啟用，並在可行時限定受信任的裝置或網路。
- 核發的 scope 與 token 效期都應比瀏覽器流程更嚴格。綁定持有者的 token（例如 RFC 9449 的 DPoP）會讓竊得的 token 難以搬到其他機器。不過在這種攻擊中，金鑰本來就在攻擊者的裝置上，所以無法阻止攻擊。
- 記錄 device flow 的核准事件、對異常情況發出警示，並確保能迅速撤銷由此核發的 token。

把授權碼從瀏覽器貼到終端機也屬於跨裝置流程。攻擊者可以要求受害者唸出或傳送代碼，因此應提供同樣的警告。

## Access Token、ID Token 與服務端 Session

ID token 告訴用戶端登入的人是誰。OpenID Connect Core §2 把它定義為關於使用者身分驗證的陳述，其 `aud` claim 包含要求登入之應用程式的 `client_id`。它的對象並非你的 API，也沒有授予呼叫 API 的權限。接受 ID token 的 API，等於信任一個發給別人的 token；如果又沒有檢查 audience，就會接受同一個身分提供者發給任何其他應用程式的 token。

應使用 audience 為你的 API 的 access token。對於 JWT 格式的 access token，RFC 9068 §4 要求 API 至少檢查：

- `typ` header 為 `at+jwt`，這也會排除 ID token；
- `iss` 與預期的核發者相符；
- `aud` 包含 API 自己的識別碼；
- 簽章有效，且 `alg` 不是 `none`；
- 尚未超過 `exp`。

如果使用者透過外部身分提供者登入，應在提供者與 CLI 之間設置自己的授權伺服器。CLI 對你的伺服器執行瀏覽器流程；你的伺服器透過提供者讓使用者登入、驗證提供者的 ID token，再向 CLI 核發自己的 token。API 只需要信任你核發的 token，你也能列出、命名並撤銷每個 session。代價是必須維運一台授權伺服器與 session 儲存。

如果 CLI 自己要求 ID token，例如用來顯示目前登入的帳號，就 MUST 依 OpenID Connect Core §3.1.3.7 驗證，並且不得用於其他用途。

### 為何優先使用憑證儲存區

權限 0600 的檔案可以擋住同一台機器上沒有特權的其他使用者。它擋不住以同一位使用者身分執行的惡意程式或惡意套件，也可能被複製到備份、dotfiles repository 或容器映像檔中。Google 的 gcloud 文件對其憑證檔案也有同樣的提醒：能存取檔案系統的人就能使用這些憑證。憑證儲存區可以避免把 token 留在一般檔案中，例如 macOS 的 Keychain 就有加密。它同樣不是完整的防護，因為以使用者身分執行的程式碼仍可能查詢到內容。不論採用哪一種方式，較短的 token 效期與迅速撤銷都能限制損害。

## 相關 BEE

- [BEE-1002：基於令牌的認證](token-based-authentication.md) -- token 的結構、驗證與生命週期。
- [BEE-1003：OAuth 2.0 與 OpenID Connect](oauth-openid-connect.md) -- 本文所依據的 grant 與角色。
- [BEE-1006：API 金鑰管理](api-key-management.md) -- 無法使用 OAuth 時，如何處理長效 token。
- [BEE-1009：跨裝置認證（Hybrid Transport）](cross-device-authentication.md) -- 會檢查鄰近性的跨裝置登入，RFC 10027 建議優先採用這類方式。

## 參考資料

- Denniss, W. and Bradley, J., "OAuth 2.0 for Native Apps," RFC 8252 / BCP 212 (2017). https://www.rfc-editor.org/rfc/rfc8252.html
- Sakimura, N. et al., "Proof Key for Code Exchange by OAuth Public Clients," RFC 7636 (2015). https://www.rfc-editor.org/rfc/rfc7636.html
- Denniss, W. et al., "OAuth 2.0 Device Authorization Grant," RFC 8628 (2019). https://www.rfc-editor.org/rfc/rfc8628.html
- Lodderstedt, T. et al., "Best Current Practice for OAuth 2.0 Security," RFC 9700 / BCP 240 (2025). https://www.rfc-editor.org/rfc/rfc9700.html
- Kasselman, P. et al., "Best Current Practice for Security of Cross-Device Flows," RFC 10027 / BCP 247 (2026). https://www.rfc-editor.org/rfc/rfc10027.html
- Hardt, D. (ed.), "The OAuth 2.0 Authorization Framework," RFC 6749 (2012). https://www.rfc-editor.org/rfc/rfc6749.html
- Lodderstedt, T. et al., "OAuth 2.0 Token Revocation," RFC 7009 (2013). https://www.rfc-editor.org/rfc/rfc7009.html
- Bertocci, V., "JSON Web Token (JWT) Profile for OAuth 2.0 Access Tokens," RFC 9068 (2021). https://www.rfc-editor.org/rfc/rfc9068.html
- Meyer zu Selhausen, K. and Fett, D., "OAuth 2.0 Authorization Server Issuer Identification," RFC 9207 (2022). https://www.rfc-editor.org/rfc/rfc9207.html
- Fett, D. et al., "OAuth 2.0 Demonstrating Proof of Possession (DPoP)," RFC 9449 (2023). https://www.rfc-editor.org/rfc/rfc9449.html
- Sakimura, N. et al., "OpenID Connect Core 1.0." https://openid.net/specs/openid-connect-core-1_0.html
- Microsoft Threat Intelligence, "Storm-2372 conducts device code phishing campaign" (2025). https://www.microsoft.com/en-us/security/blog/2025/02/13/storm-2372-conducts-device-code-phishing-campaign/
- Microsoft, "Authentication flows as a condition in Conditional Access policy." https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-authentication-flows
- Microsoft, "Redirect URI (reply URL) best practices and limitations." https://learn.microsoft.com/en-us/entra/identity-platform/reply-url
- Google, "OAuth 2.0 for Desktop Apps." https://developers.google.com/identity/protocols/oauth2/native-app
- Google Developer forums, "Desktop OAuth PKCE exchange returns invalid_request after successful loopback callback, with no client secret." https://discuss.google.dev/t/desktop-oauth-pkce-exchange-returns-invalid-request-after-successful-loopback-callback-with-no-client-secret/390526
- Google Cloud, "Authenticate for the gcloud CLI." https://docs.cloud.google.com/sdk/docs/authenticate
- GitHub, "OpenID Connect" for GitHub Actions. https://docs.github.com/en/actions/concepts/security/openid-connect
- npm, "Trusted publishing for npm packages." https://docs.npmjs.com/trusted-publishers
