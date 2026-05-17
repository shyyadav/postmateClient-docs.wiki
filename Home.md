# Postmate Client — Manual QA Checklist (with inputs)

Walk top-to-bottom. Every step has a ready-to-paste input.

**Test servers used:**
- `https://httpbin.org` — echoes requests, supports auth, delays, status codes
- `https://countries.trevorblades.com/` — public GraphQL API
- `https://petstore3.swagger.io/api/v3/openapi.json` — OpenAPI 3.0 spec
- `https://petstore.swagger.io/v2/swagger.json` — Swagger 2.0 spec

---

## 0. Install & First Launch

- [ ] Install from VS Code Marketplace → search **Postmate Client** (publisher: PostMate-lab)
- [ ] Postmate Client icon visible in Activity Bar
- [ ] Side panel opens with no errors
- [ ] No login / signup prompt
- [ ] (Optional) Run `lsof -i -P | grep -i code` while idle — no connections to postmate domains

---

## 1. First Request — REST basics

### 1a. GET
- [ ] **URL:** `https://httpbin.org/get`
- [ ] **Method:** GET → expect 200, JSON body with `url`, `headers`, `origin`

### 1b. POST raw JSON
- [ ] **URL:** `https://httpbin.org/post`
- [ ] **Method:** POST
- [ ] **Body → raw → JSON:**
  ```json
  { "name": "Alice", "role": "qa", "active": true }
  ```
- [ ] Response `json` field echoes your body

### 1c. POST form-data
- [ ] **URL:** `https://httpbin.org/post`
- [ ] **Body → form-data:** `file=<pick any small file>`, `description=test upload`
- [ ] Response shows `files` and `form` populated

### 1d. POST x-www-form-urlencoded
- [ ] **URL:** `https://httpbin.org/post`
- [ ] **Body → x-www-form-urlencoded:** `username=admin`, `password=secret`
- [ ] Response `form` shows both fields

### 1e. Query params
- [ ] **URL:** `https://httpbin.org/get`
- [ ] **Params:** `page=2`, `limit=50`, `sort=desc`
- [ ] URL bar shows `?page=2&limit=50&sort=desc`; response `args` echoes them

### 1f. Custom headers
- [ ] **URL:** `https://httpbin.org/headers`
- [ ] **Headers:** `X-Test-Header: postmate-qa`, `X-Request-Id: 12345`
- [ ] Response `headers` includes both

### 1g. Other methods
- [ ] PUT → `https://httpbin.org/put` with JSON body `{"updated": true}`
- [ ] PATCH → `https://httpbin.org/patch` with `{"patched": true}`
- [ ] DELETE → `https://httpbin.org/delete`
- [ ] HEAD → `https://httpbin.org/get` (no body, headers only)
- [ ] OPTIONS → `https://httpbin.org/get` (check `Allow` header)

---

## 2. Auth

### 2a. Basic Auth
- [ ] **URL:** `https://httpbin.org/basic-auth/alice/wonderland`
- [ ] **Auth → Basic:** user `alice`, password `wonderland` → expect 200
- [ ] Wrong password → expect 401

### 2b. Bearer Token
- [ ] **URL:** `https://httpbin.org/bearer`
- [ ] **Auth → Bearer:** token `abc123anything` → expect 200, response shows `token`
- [ ] No token → expect 401

### 2c. API Key — header
- [ ] **URL:** `https://httpbin.org/headers`
- [ ] **Auth → API Key:** key `X-Api-Key`, value `my-secret-key`, location: header
- [ ] Response shows `X-Api-Key` in headers

### 2d. API Key — query
- [ ] **URL:** `https://httpbin.org/get`
- [ ] Same key/value, location: query
- [ ] Response `args` shows `X-Api-Key=my-secret-key`

---

## 3. Collections & Folders

- [ ] Create collection **"QA Suite"**
- [ ] Save current request as **"Get httpbin"**
- [ ] Create folder **"Auth"** inside it
- [ ] Move basic-auth request into **Auth**
- [ ] Rename **"Get httpbin"** → **"Smoke - GET"**
- [ ] Duplicate it → **"Smoke - GET copy"**
- [ ] Delete the copy
- [ ] Close VS Code, reopen → collection still there with same structure

---

## 4. Environments & Variables

### 4a. Set up envs
Create three environments with one variable each:

| Env       | Variable   | Value                  |
|-----------|------------|------------------------|
| dev       | `base_url` | `https://httpbin.org`  |
| staging   | `base_url` | `https://httpbin.org`  |
| prod      | `base_url` | `https://httpbin.org`  |

(Same target on purpose — diff comes in section 11.)

- [ ] All three envs created
- [ ] Use **URL:** `{{base_url}}/get` → works in all three
- [ ] Autocomplete suggests `base_url` when typing `{{ba`
- [ ] Autocomplete works in headers and body too — try header `X-Env: {{base_url}}`

### 4b. Dynamic variables
- [ ] **URL:** `https://httpbin.org/get?ts={{$timestamp}}&uuid={{$randomUUID}}`
- [ ] Send twice — `ts` and `uuid` differ each time

---

## 5. GraphQL

- [ ] Switch request to GraphQL mode
- [ ] **URL:** `https://countries.trevorblades.com/`
- [ ] **Query pane:**
  ```graphql
  query GetCountry($code: ID!) {
    country(code: $code) {
      name
      capital
      currency
      languages { name }
    }
  }
  ```
- [ ] **Variables pane:**
  ```json
  { "code": "IN" }
  ```
- [ ] Expect response with India, New Delhi, INR, Hindi/English
- [ ] Change `code` to `JP` → Japan, Tokyo, JPY
- [ ] Autocomplete works inside Query pane (try typing `cou`)

---

## 5b. WebSocket

**Test servers:**
- `wss://echo.websocket.org` — echoes anything back
- `wss://ws.postman-echo.com/raw` — same, Postman-hosted backup
- `wss://stream.binance.com:9443/ws/btcusdt@trade` — live BTC trade stream (read-only, good for high-frequency message rendering)

### 5b-i. Connect
- [ ] New request → switch to **WebSocket** mode
- [ ] **URL:** `wss://echo.websocket.org`
- [ ] Click **Connect** → status flips to **Connected** (green/badge of some kind)
- [ ] Connection log shows handshake (101 Switching Protocols, if exposed)

### 5b-ii. Send & receive — text
- [ ] **Message:** `hello postmate`
- [ ] Send → outbound shown in log
- [ ] Server echoes `hello postmate` back, marked as inbound
- [ ] Inbound/outbound visually distinguishable (color, alignment, or icon)
- [ ] Timestamps on every message

### 5b-iii. Send JSON
- [ ] **Message:**
  ```json
  { "type": "ping", "payload": { "id": 1, "ts": 1700000000 } }
  ```
- [ ] Echoed back; JSON pretty-prints in the log (not a single-line blob)
- [ ] Toggle between raw / pretty view if offered

### 5b-iv. Send binary (if supported)
- [ ] Switch message type to binary → paste hex `48 65 6c 6c 6f` (= "Hello")
- [ ] Server echoes 5 bytes back
- [ ] Inbound shown as hex + ASCII preview

### 5b-v. Custom headers on handshake
- [ ] Disconnect, add headers:
  - `X-Test-Source: postmate-qa`
  - `Sec-WebSocket-Protocol: chat, superchat`
- [ ] Reconnect → still 101, headers sent (verify in dev tools if possible)

### 5b-vi. Query params in URL
- [ ] **URL:** `wss://echo.websocket.org?token=abc123&room=lobby`
- [ ] Connects; params survive the upgrade

### 5b-vii. High-frequency stream
- [ ] **URL:** `wss://stream.binance.com:9443/ws/btcusdt@trade`
- [ ] Connect → messages arrive every few hundred ms
- [ ] UI doesn't freeze; log auto-scrolls (and toggle to pause auto-scroll exists)
- [ ] Message counter or rate indicator updates live
- [ ] Stop / disconnect actually halts the stream

### 5b-viii. Filtering & search
- [ ] In a chatty stream, filter log for `"e":"trade"` or any substring → matching messages only
- [ ] Clear filter → all messages visible again
- [ ] Export log to file (JSON / text) if supported

### 5b-ix. Reconnect behavior
- [ ] While connected, drop Wi-Fi → status flips to **Disconnected** with a clear reason
- [ ] Reconnect Wi-Fi → either auto-reconnects (if that's a feature) or one-click reconnect works
- [ ] Manually disconnect → close frame sent, status reflects it

### 5b-x. Variables in WS
- [ ] Switch env to **dev**, set `ws_url = wss://echo.websocket.org`
- [ ] Request URL: `{{ws_url}}`
- [ ] Message body uses a var: `{ "user": "{{username}}" }` (from `users.csv` in section 9)
- [ ] Connect + send → variable substituted on send

### 5b-xi. Edge cases
| Case | Input | Expected |
|------|-------|----------|
| Bad scheme | `http://echo.websocket.org` | Validation error or auto-corrects to ws/wss |
| Unreachable | `wss://this-host-does-not-exist-12345.com` | Clear connection-failed error |
| Self-signed | `wss://self-signed.badssl.com/` (if it has WS) | Cert error + option to allow |
| Wrong port | `wss://echo.websocket.org:9999` | Timeout / refused, clear message |
| Send before connect | Type message, hit send while disconnected | Either queued + sent on connect, or blocked with clear error — note which |
| Huge message | 1 MB string | Sends without UI freeze |

---

## 6. Pre-/Post-Request Scripts & Tests

### 6a. Pre-request script — set a timestamp
- [ ] **URL:** `https://httpbin.org/get?ts={{ts}}`
- [ ] **Pre-request script:**
  ```javascript
  pm.environment.set("ts", Date.now());
  ```
- [ ] Send → response `args.ts` is a fresh epoch ms each time

### 6b. Tests — basic assertions
- [ ] **Tests script:**
  ```javascript
  pm.test("Status is 200", function () {
    pm.response.to.have.status(200);
  });
  pm.test("Response time < 2000ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(2000);
  });
  pm.test("Body has 'url' field", function () {
    pm.expect(pm.response.json()).to.have.property("url");
  });
  ```
- [ ] All 3 tests pass in results panel

### 6c. Tabular / plain-English assertions
- [ ] Add via tabular editor:
  - Status code → equals → `200`
  - Response time → less than → `2000`
  - Body → contains → `httpbin`
- [ ] All pass

### 6d. JSON Schema generator
- [ ] Run any httpbin GET, click the schema generator on the response
- [ ] Get back a valid JSON Schema
- [ ] Paste it into an assertion and re-run → passes

---

## 7. Request Chaining

### Request A — login (fake token)
- [ ] **URL:** `https://httpbin.org/anything`
- [ ] **Method:** POST
- [ ] **Body (raw JSON):**
  ```json
  { "token": "tok_abc123xyz" }
  ```
- [ ] **Tests script:**
  ```javascript
  const body = pm.response.json();
  pm.environment.set("auth_token", body.json.token);
  ```

### Request B — uses the token
- [ ] **URL:** `https://httpbin.org/bearer`
- [ ] **Auth → Bearer:** `{{auth_token}}`
- [ ] Run A then B → B returns 200 with `token: "tok_abc123xyz"`
- [ ] If visual chaining exists, wire A → B without writing the script too

---

## 8. Import

### 8a. Postman v2.1 collection
Save this as `sample-postman.json` and import:

```json
{
  "info": {
    "name": "Sample Postman Collection",
    "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
  },
  "item": [
    {
      "name": "GET httpbin",
      "request": { "method": "GET", "url": "https://httpbin.org/get" }
    },
    {
      "name": "POST httpbin",
      "request": {
        "method": "POST",
        "url": "https://httpbin.org/post",
        "body": { "mode": "raw", "raw": "{\"hello\":\"world\"}" }
      }
    }
  ]
}
```
- [ ] Both requests appear with correct methods/URLs/body

### 8b. OpenAPI 3.0
- [ ] Import URL: `https://petstore3.swagger.io/api/v3/openapi.json`
- [ ] Collection has Pet / Store / User folders with multiple endpoints

### 8c. Swagger 2.0
- [ ] Import URL: `https://petstore.swagger.io/v2/swagger.json`
- [ ] Collection populated similarly

### 8d. cURL
- [ ] Paste:
  ```bash
  curl -X POST https://httpbin.org/post \
    -H "Content-Type: application/json" \
    -H "X-Source: curl-import" \
    -d '{"imported":"from curl"}'
  ```
- [ ] Request builder fills: method POST, both headers, body JSON

### 8e. Re-import
- [ ] Import the same Postman file again → prompt to merge / skip / overwrite

---

## 9. Data Tables (CSV) & Tagging

### 9a. CSV
Save as `users.csv`, attach to **dev** environment:

```csv
username,password,_dtag
alice,wonderland,login
bob,builder,login
carol,danvers,signup
dave,grohl,
```

- [ ] CSV attached to env, visible across all requests in that env

### 9b. Use a column
- [ ] **URL:** `https://httpbin.org/basic-auth/{{username}}/{{password}}`
- [ ] Run with row 1 (alice) → 200; row 2 (bob) → 401 (since basic-auth path is hardcoded to `alice/wonderland`)
- [ ] Variables clearly substitute per row

### 9c. _dtag filtering
- [ ] Tag this request with `login`
- [ ] Run across all rows → only alice & bob rows execute; carol skipped; dave (blank dtag) included
- [ ] Tag with `signup` → only carol runs (+ dave)
- [ ] No tag on request → all 4 rows run

---

## 10. Collection Runner

- [ ] Open **QA Suite** collection → Run
- [ ] Choose: all requests, 1 iteration → summary shows pass/fail counts
- [ ] Run again with `users.csv` data table → 4 iterations
- [ ] Force a failure: add `pm.test("Will fail", () => pm.expect(1).to.eql(2));` to one request; rerun → failed count > 0
- [ ] Run continues past failure (or aborts — note which)

---

## 11. Response Compare

### 11a. Single-row
Create two envs pointing at different paths so responses differ:

| Env             | Variable | Value |
|-----------------|----------|-------|
| compare-A       | `path`   | `/get?v=1` |
| compare-B       | `path`   | `/get?v=2` |

- [ ] **URL:** `https://httpbin.org{{path}}`
- [ ] Compare A vs B → diff highlights `args.v` (1 vs 2) and `url`
- [ ] Now set both `path` to `/get?v=1` → "no differences"

### 11b. Bulk (CSV)
Save as `compare-inputs.csv`:

```csv
id,query
1,foo
2,bar
3,baz
```

- [ ] **URL:** `https://httpbin.org/get?id={{id}}&q={{query}}`
- [ ] Bulk compare A vs B across CSV → summary: 3 total, 3 passed (envs hit same URL) or 3 failed (differ by env)
- [ ] Drill into one row → per-field diff visible

---

## 12. CLI

- [ ] Install per docs: https://www.postmateclient.com/ci-cd/cli-reference
- [ ] Export **QA Suite** + dev env to a file the CLI accepts
- [ ] Run:
  ```bash
  postmate run ./qa-suite.json --env ./dev-env.json
  ```
- [ ] All-green run → exit code 0:
  ```bash
  echo $?   # should be 0
  ```
- [ ] Force a failing test, rerun → exit code non-zero
- [ ] Generate HTML report:
  ```bash
  postmate run ./qa-suite.json --env ./dev-env.json --reporter html --out report.html
  ```
- [ ] Open `report.html` in browser → readable summary

### 12a. CI wiring (optional)
GitHub Actions snippet:
```yaml
name: API tests
on: [push]
jobs:
  api:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm i -g @postmate/cli   # check actual package name in docs
      - run: postmate run ./qa-suite.json --env ./dev-env.json
```
- [ ] Push to a test repo, action runs green

---

## 13. Local-First / Privacy

- [ ] Find storage folder (likely `~/.vscode/extensions/PostMate-lab.postmate-*/` or VS Code's globalStorage)
- [ ] Open the file — collections are plain JSON / readable
- [ ] Turn off Wi-Fi, restart VS Code → extension still loads, requests to `http://localhost:*` still work
- [ ] DevTools (Help → Toggle Developer Tools → Network) during normal use → no calls to postmate-owned domains
- [ ] Uninstall extension → local data either preserved at a documented path or fully removed

---

## 14. Edge Cases

| Case | Input | Expected |
|------|-------|----------|
| Invalid URL | `not-a-url` | Validation error, no send |
| Unreachable host | `https://this-domain-definitely-does-not-exist-12345.com` | Clear "could not connect" |
| Timeout | `https://httpbin.org/delay/30` with timeout set to 2s | Timeout error after ~2s |
| 404 body | `https://httpbin.org/status/404` | 404 shown, body rendered |
| 500 body | `https://httpbin.org/status/500` | 500 shown, body rendered |
| Large response | `https://httpbin.org/stream/1000` | UI stays responsive |
| Binary | `https://httpbin.org/image/png` | Image rendered or downloadable |
| Self-signed cert | `https://self-signed.badssl.com/` | Error + option to allow |
| Cancel | `https://httpbin.org/delay/10`, hit Cancel | Request actually stops |
| Bad JSON body | Body `{"unterminated":` | Validation warning before send |

---

## 15. UX Polish

- [ ] Switch VS Code theme: Light Modern → Dark+ → Default High Contrast — UI stays legible
- [ ] Keyboard: send request (likely `Ctrl/Cmd+Enter`), new request, switch tab
- [ ] Open 5 requests in tabs → switch between them, each keeps its state
- [ ] **Copy as cURL** on any request → paste into terminal → produces same response
- [ ] Search "httpbin" in collections sidebar → all matching requests surface
- [ ] Drag a request from one folder to another → sticks after reload

---

## Scratchpad

Keep running notes as you go — easier than reconstructing bug reports from memory:

```
- [bug] section X.Y: <what happened> / <what you expected>
- [nit] ...
- [nice] ...
- [question] ...
```
