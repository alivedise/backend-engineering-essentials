---
id: 1012
title: CLI Authentication Patterns
state: draft
slug: cli-authentication-patterns
---

# [BEE-1012] CLI Authentication Patterns

:::info
A command-line tool is a public OAuth client: anything shipped in the binary can be extracted, so it cannot hold a client secret. Use the authorization code flow with PKCE and a loopback redirect when the CLI and the browser share a machine, treat the device flow as a restricted fallback, and keep the resulting tokens in the operating system's credential store.
:::

## Context

A CLI that asks for a username and password has to handle the password itself, and usually ends up storing it or trading it for a long-lived token. OAuth moves the login into the user's browser, so the CLI only ever sees tokens that can be scoped, expired, and revoked.

Four specifications set the rules for this:

- **RFC 8252** (2017, BCP 212) covers native apps. It requires an external browser, forbids embedded user-agents, and describes three redirect options, including the loopback interface.
- **RFC 8628** (2019) defines the device authorization grant for devices that lack a browser or a convenient way to type.
- **RFC 9700** (2025, BCP 240) is the current OAuth security baseline. Public clients MUST use PKCE. For confidential clients PKCE is RECOMMENDED.
- **RFC 10027** (August 2026, BCP 247) covers flows that start on one device and finish on another. It documents how attackers phish them and says when not to use them.

PKCE (Proof Key for Code Exchange, RFC 7636) protects the browser flow. The device flow does not use an authorization code, and PKCE does nothing against the phishing attack described below.

## Visual

The authorization code flow with PKCE and a loopback redirect:

```mermaid
sequenceDiagram
    participant User
    participant CLI
    participant Browser
    participant AS as Authorization Server

    Note over CLI: Generate code_verifier (32 random bytes)<br/>code_challenge = S256(code_verifier)<br/>Generate state<br/>Listen on 127.0.0.1, OS-assigned port P

    CLI->>Browser: Open authorize URL with code_challenge,<br/>state, redirect_uri=http://127.0.0.1:P/callback
    Browser->>AS: GET /authorize
    AS->>Browser: Login and consent page
    User->>Browser: Approve
    AS->>Browser: 302 to http://127.0.0.1:P/callback?code=...&state=...
    Browser->>CLI: GET /callback

    Note over CLI: Reject unless state matches

    CLI->>AS: POST /token<br/>code, code_verifier, client_id, redirect_uri
    AS->>AS: Check S256(code_verifier) == code_challenge
    AS-->>CLI: access_token, token_type,<br/>expires_in, refresh_token (optional)

    Note over CLI: Save to the OS credential store
```

The device authorization grant, for a CLI on a machine with no usable browser:

```mermaid
sequenceDiagram
    participant User
    participant CLI
    participant AS as Authorization Server
    participant Other as User's Other Device

    CLI->>AS: POST /device_authorization<br/>client_id, scope
    AS-->>CLI: device_code, user_code, verification_uri,<br/>interval, expires_in

    CLI->>User: Show verification_uri, user_code,<br/>and "only continue if you started this login"

    loop Every interval seconds
        CLI->>AS: POST /token<br/>grant_type=urn:ietf:params:oauth:grant-type:device_code<br/>device_code, client_id
        AS-->>CLI: authorization_pending<br/>(slow_down: add 5 seconds to interval)
    end

    User->>Other: Open verification_uri, enter user_code
    Other->>AS: Login, check the request details, approve

    CLI->>AS: POST /token (next poll)
    AS-->>CLI: access_token, token_type,<br/>expires_in, refresh_token (optional)
```

## Example

A CLI called `example-cli` signs in with the browser flow. The Python code uses only the standard library. `challenge_for` reproduces the test vector in RFC 7636 Appendix B.

### Step 1: Create the PKCE pair and get a code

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

Call it like this:

```python
verifier = b64url(secrets.token_bytes(32))  # 43 characters, 256 bits of entropy
code, redirect_uri = get_code(
    "https://auth.example.com/authorize", "example-cli",
    "projects:read", challenge_for(verifier))
```

The verifier stays in the CLI's memory until the token request. Only the challenge goes into the browser URL. RFC 7636 §4.1 requires a verifier of 43 to 128 characters from the unreserved set, and §7.1 recommends at least 256 bits of entropy, which 32 random bytes provide.

The listener binds to `127.0.0.1`, so other machines cannot reach it. It ignores callbacks with a missing or wrong `state` and keeps waiting, so a stray request cannot end the login or inject a code. If the CLI can talk to more than one authorization server, it also needs a mix-up defense: RFC 9700 §2.1 recommends checking the `iss` parameter defined in RFC 9207.

### Step 2: Exchange the code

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

The body is shown on several lines for readability. The server hashes `code_verifier` and compares it with the `code_challenge` from the authorization request. If they differ, it returns `invalid_grant`. On success:

```json
{
  "access_token": "2YotnFZFEjr1zCsicMWpAA",
  "token_type": "Bearer",
  "expires_in": 3600,
  "refresh_token": "tGzv3JOkF0XG5Qx2TlKWIA"
}
```

RFC 6749 §5.1 requires `access_token` and `token_type`. A refresh token is optional. The CLI sends the access token to the API and nothing else.

### Step 3: Store the tokens

Save the tokens in the credential store of the operating system: Keychain on macOS, Credential Manager on Windows, or a Secret Service provider on Linux. If no store is available, for example in a container, tell the user and fall back to a file that only they can read:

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

`mkstemp` creates the file with mode 0600, so the tokens are never readable by other users, even briefly. The rename replaces the old file in one step. POSIX modes do not protect files on Windows, where the fallback has to rely on the access controls of the user's profile directory.

## Best Practices

### Signing in

- **MUST** treat the CLI as a public client. A `client_secret` in a distributed binary is not confidential (RFC 8252 §8.5).
- **MUST** use PKCE with `S256` for the browser flow, and create a new verifier for each login. Never fall back to `plain`.
- **MUST** open the user's own browser. RFC 8252 forbids embedded web views for authorization requests.
- **SHOULD** use a loopback redirect with the IP literal `127.0.0.1` or `[::1]` and a port chosen by the operating system. RFC 8252 §8.3 advises against `localhost`.
- **SHOULD** send `state` and check it on every callback.
- **SHOULD** offer the device flow only where a browser on the same machine is not possible, and only with the mitigations below.

### Handling tokens

- **SHOULD** store tokens in the OS credential store. Use a 0600 file only as a documented fallback, and tell the user when it happens.
- **MUST** call APIs with an access token issued for that API. **MUST NOT** use an ID token as an API credential.
- **SHOULD** request the narrowest scopes and short access-token lifetimes. Refresh tokens issued to public clients MUST be sender-constrained or rotated on use (RFC 9700 §2.2.2).
- **SHOULD** revoke the refresh token on logout as well as deleting it locally (RFC 7009).
- **SHOULD** use workload identity in CI instead of a human login. Where that is not available, use a scoped token with an expiry date, kept in the CI system's secret store.

### Common Mistakes

1. **Registering one fixed loopback port.** Two logins at once collide, and the login fails if another program holds the port. RFC 8252 §7.3 requires authorization servers to accept any port for loopback IP redirects. Provider support varies, so check yours: Google documents a random port on `127.0.0.1`, and Microsoft Entra documents ignoring the port for `localhost` redirects.

2. **Sending the `code_verifier` in the authorization URL.** Anyone who can read that URL can then redeem an intercepted code. Send only the challenge.

3. **Skipping the `state` check because PKCE is in use.** RFC 9700 §2.1 allows clients to rely on PKCE for CSRF protection only after they have made sure the authorization server supports PKCE. If the server silently ignores the challenge, nothing links the callback to this login, and an attacker can sign the CLI into the attacker's account. Checking `state` costs one comparison and also blocks the PKCE downgrade attack in RFC 9700 §4.8, where the attacker removes `code_challenge` from the request.

4. **Passing tokens as command-line arguments or exports.** Arguments show up in process listings, and both end up in shell history. Environment variables are also inherited by every child process. Read a token from standard input or from the credential store.

5. **Refreshing from two processes at once.** With refresh token rotation, the second process presents a token that has already been used. The server can treat that as theft and revoke the active token. Take a lock around the refresh, and read the stored token again after getting the lock.

## Choosing a Login Flow

| Situation | Flow |
|---|---|
| The CLI and a browser run on the same machine | Authorization code with PKCE and a loopback redirect |
| The CLI runs over SSH, and the user has a browser locally | The same flow, with the loopback port forwarded over SSH. This needs a port that is known in advance |
| No browser and no port forwarding | Device authorization grant, with the mitigations below |
| CI or another job with no person present | Workload identity federation, or a scoped and expiring token |

RFC 8252 §7.2 prefers claimed `https` redirects over the other options where the platform supports them, because the operating system verifies who owns the URL. That mechanism is built for installed apps, and a CLI that can open a local port normally uses loopback. Loopback has a limit too. RFC 8252 §8.1 warns that on some systems other apps can access the same loopback interface and intercept the code, which is why PKCE is required there as well.

Some providers deviate from the rule that public clients need no secret. Google's guide for desktop apps lists `client_secret` as optional in the token request and says the client cannot keep it confidential. Developers have reported on Google's forum that the token endpoint still rejects requests without it. As of 2026-12-30 we found no official statement that settles the question, so test it with your own client. If you have to ship such a value, treat it as public.

### What current CLIs do

Checked against each tool's documentation on 2026-12-30. Defaults change, so follow the links before relying on a row.

| CLI | Interactive login | Where credentials are kept |
|---|---|---|
| [GitHub CLI](https://cli.github.com/manual/gh_auth_login) | "Web-based browser flow." Its [OAuth library](https://github.com/cli/oauth) tries the device flow first and falls back to the web application flow | System credential store, with a plain text file as fallback |
| [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html) (`aws configure sso`) | PKCE by default since 2.22.0; device authorization with `--use-device-code` | Files in `~/.aws/sso/cache`, or the AWS credential daemon |
| [Codex CLI](https://learn.chatgpt.com/docs/auth) | Browser with a localhost callback; device code sign-in is in beta | A file or the OS credential store, chosen in configuration |
| [Claude Code](https://code.claude.com/docs/en/authentication) | Browser, with a code to paste when the redirect does not work | Keychain on macOS; a 0600 file on Linux |
| [Stripe CLI](https://docs.stripe.com/cli/login) | Browser, where the user confirms a pairing code | OS credential store when available |
| [Vercel CLI](https://vercel.com/changelog/new-vercel-cli-login-flow) | OAuth 2.0 device flow | Not stated on the cited page |
| [npm](https://blog.github.com/changelog/2025-12-09-npm-classic-tokens-revoked-session-based-auth-and-cli-token-management-now-available/) | `npm login` issues a session token that lasts two hours | [`.npmrc` file](https://docs.npmjs.com/cli/v11/commands/npm-login) |

`gcloud auth login --no-browser` is sometimes mistaken for the device flow. It prints a command that has to be run on [a second machine with a browser and the gcloud CLI installed](https://docs.cloud.google.com/sdk/gcloud/reference/auth/login).

## Phishing Risk in the Device Flow

:::warning
In the device flow, the person who approves a login may not be the person who started it. An attacker starts a login on their own machine, sends the user code to a victim, and waits. The victim opens the genuine login page, passes MFA, and approves. The attacker's CLI then receives the tokens.
:::

RFC 8628 §5.4 calls this remote phishing. The page is real, so checking the URL does not help, and the victim completes MFA on the attacker's behalf. In February 2025 Microsoft described a campaign by a group it tracks as Storm-2372 that used the technique against governments and companies. Microsoft recommends blocking the device code flow wherever possible.

RFC 10027 §6.2.1.5 gives the limits for using this grant:

- Use it only if other cross-device protocols are not viable.
- Avoid it when the protected resources are sensitive, high value, or business critical.
- Always deploy additional mitigations, such as proximity checks or pre-registered devices.
- Do not use it when the CLI and the browser are on the same device.

If your CLI does need the device flow, split the work between both sides. No single measure is enough.

**In the CLI:**

- Default to the loopback flow, and make the device flow an explicit option such as `--device`.
- Print the verification address and the user code together with a warning: "Only continue if you started this login yourself. Never enter a code that someone sent you."
- Keep showing the user code even if you also offer a link or QR code that fills it in. RFC 8628 §3.3.1 requires this.
- Request only the scopes the command needs.

**On the authorization server:**

- Show which application is asking, from where, and for what. Ask the user to confirm that they started the request and that the code matches the one on their own device. Make "decline" at least as prominent as "approve."
- Keep user codes short-lived and single-use, and rate-limit both code requests and code entry. Short lifetimes weaken codes sent by email. They do not stop an attacker who is talking to the victim in real time.
- Restrict who can start the flow: enable it per client, and limit it to trusted devices or networks where you can.
- Issue narrower scopes and shorter token lifetimes than in the browser flow. Sender-constrained tokens, such as DPoP (RFC 9449), make stolen tokens harder to move to another machine. The attacker's own device still holds the key in this attack, so they do not prevent it.
- Log device-flow approvals, alert on unusual ones, and be able to revoke the resulting tokens quickly.

Pasting an authorization code from a browser into a terminal is also a cross-device flow. An attacker can ask the victim to read the code out or send it. Give it the same kind of warning.

## Access Tokens, ID Tokens, and Service Sessions

An ID token tells the client who signed in. OpenID Connect Core §2 defines it as a statement about the authentication of the user, and its `aud` claim contains the `client_id` of the application that requested the login. It is not addressed to your API and carries no permission to call it. An API that accepts ID tokens has to trust a token meant for someone else, and if it skips the audience check, it accepts tokens issued to any other application of the same identity provider.

Use an access token whose audience is your API. For JWT access tokens, RFC 9068 §4 requires the API to check at least:

- the `typ` header is `at+jwt`, which also rejects ID tokens;
- `iss` matches the expected issuer;
- `aud` contains the API's own identifier;
- the signature is valid, and `alg` is not `none`;
- `exp` has not passed.

If users sign in through an external identity provider, put your own authorization server between that provider and the CLI. The CLI runs the browser flow against your server. Your server signs the user in with the provider, validates the provider's ID token, and issues its own tokens to the CLI. The API then depends only on tokens you issue, and you can list, name, and revoke each session. The cost is an authorization server and a session store to operate.

If the CLI itself requests an ID token, for example to print the signed-in account, it MUST validate it as OpenID Connect Core §3.1.3.7 describes and use it for nothing else.

### Why the credential store comes first

A 0600 file keeps out other unprivileged users of the machine. It does not keep out malware or a malicious package running as the same user, and it can be copied into backups, dotfile repositories, or container images. Google's gcloud documentation carries the same caution about its credential files: anyone with access to the file system can use them. A credential store avoids leaving tokens in an ordinary file; the macOS Keychain, for example, is encrypted. It is not a full defense either, because code running as the user may still be able to query it. Short token lifetimes and quick revocation limit the damage in both cases.

## Related Topics

- [BEE-1002: Token-Based Authentication](token-based-authentication.md) -- structure, validation, and lifecycle of tokens.
- [BEE-1003: OAuth 2.0 and OpenID Connect](oauth-openid-connect.md) -- the grants and roles this article builds on.
- [BEE-1006: API Key Management](api-key-management.md) -- handling long-lived tokens where OAuth is not available.
- [BEE-1009: Cross-Device Authentication (Hybrid Transport)](cross-device-authentication.md) -- a cross-device login that checks proximity, which RFC 10027 recommends over the device flow.

## References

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
