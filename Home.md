# Postmate Client — Manual QA Checklist (v2)

Walk top-to-bottom. Each box has a **paste-in input** and a **verifiable expected result**. No "should probably work" — every step is binary pass/fail.

## How to use
1. Download the companion files in this folder:
   - `users.csv`
   - `compare-inputs.csv`
   - `sample-postman-collection.json`
   - `sample-upload.txt`
2. Keep the file paths handy — sections 1c, 8a, 9, and 11b reference them.
3. Tick each `[ ]`. If something fails, note it in the **Scratchpad** at the bottom with the section number.

## Test servers (all public, no auth needed)
| Host | Purpose |
|------|---------|
| `https://httpbin.org` | REST echo, auth, delays, status codes |
| `https://countries.trevorblades.com/` | Public GraphQL |
| `wss://echo.websocket.org` | WebSocket echo |
| `wss://ws.coincap.io/prices?assets=bitcoin,ethereum` | High-frequency WS stream (US-friendly, no auth) |
| `https://petstore3.swagger.io/api/v3/openapi.json` | OpenAPI 3.0 spec |
| `https://petstore.swagger.io/v2/swagger.json` | Swagger 2.0 spec |
| `https://self-signed.badssl.com/` | Self-signed cert (negative test) |

---

## 0. Install & First Launch

- [ ] Install from VS Code Marketplace → search **Postmate Client** (publisher: **PostMate-lab**)
- [ ] Postmate Client icon appears in the Activity Bar (left sidebar)
- [ ] Click the icon → side panel opens within 2 seconds, no error toast
- [ ] No login / signup / "create account" prompt shown
- [ ] **Optional privacy probe (macOS/Linux):**
  ```bash
  lsof -i -P | grep -i "Code Helper" | grep -v 127.0.0.1
  ```
  → No connections to a `postmateclient.com` or unfamiliar domain while the extension is idle.

---

## 1. REST — request basics

> All requests in this section: **collection = QA Suite** (create it now). Save each as you go so section 10 has something to run.

### 1a. GET — baseline
- [ ] **Method:** `GET`
- [ ] **URL:** `https://httpbin.org/get`
- [ ] Hit **Send**
- [ ] **Status:** `200 OK`
- [ ] Body contains keys: `args`, `headers`, `origin`, `url`
- [ ] `url` field in response equals the URL you sent
- [ ] Response time shown in ms

### 1b. POST — raw JSON
- [ ] **Method:** `POST`
- [ ] **URL:** `https://httpbin.org/post`
- [ ] **Body → raw → JSON:**
  ```json
  { "name": "Alice", "role": "qa", "active": true, "score": 42 }
  ```
- [ ] **Status:** `200`
- [ ] Response `json` field equals exactly the object you sent (4 keys, same values)
- [ ] Response `headers.Content-Type` shows `application/json`

### 1c. POST — multipart/form-data (file upload)
- [ ] Use the companion file `sample-upload.txt`
- [ ] **Method:** `POST`
- [ ] **URL:** `https://httpbin.org/post`
- [ ] **Body → form-data:**
  | Key | Type | Value |
  |---|---|---|
  | `file` | File | `sample-upload.txt` |
  | `description` | Text | `test upload from postmate` |
- [ ] **Status:** `200`
- [ ] Response `files.file` contains the text content of `sample-upload.txt`
- [ ] Response `form.description` equals `test upload from postmate`
- [ ] Response `headers.Content-Type` starts with `multipart/form-data; boundary=`

### 1d. POST — x-www-form-urlencoded
- [ ] **Method:** `POST`
- [ ] **URL:** `https://httpbin.org/post`
- [ ] **Body → x-www-form-urlencoded:**
  | Key | Value |
  |---|---|
  | `username` | `admin` |
  | `password` | `s3cret!` |
  | `remember` | `true` |
- [ ] Response `form` equals `{ "username": "admin", "password": "s3cret!", "remember": "true" }`
- [ ] Response `headers.Content-Type` equals `application/x-www-form-urlencoded`

### 1e. Query params (via URL)
- [ ] **Method:** `GET`
- [ ] **URL:** `https://httpbin.org/get?page=2&limit=50&sort=desc&filter=active`
- [ ] **Status:** `200`
- [ ] Response `args` equals exactly:
  ```json
  { "filter": "active", "limit": "50", "page": "2", "sort": "desc" }
  ```

### 1f. Custom request headers
- [ ] **Method:** `GET`
- [ ] **URL:** `https://httpbin.org/headers`
- [ ] **Headers tab:**
  | Key | Value |
  |---|---|
  | `X-Test-Header` | `postmate-qa` |
  | `X-Request-Id` | `req-12345` |
  | `Accept` | `application/json` |
- [ ] Response `headers["X-Test-Header"]` equals `postmate-qa`
- [ ] Response `headers["X-Request-Id"]` equals `req-12345`
- [ ] Disabling `X-Request-Id` (if your UI supports per-row toggle) → next send omits it

### 1g. Other HTTP methods
For each below: **Method**, **URL**, **Body** (if any), and **Status** must match.

| Method | URL | Body (raw JSON) | Expected status | Verify in response |
|---|---|---|---|---|
| PUT | `https://httpbin.org/put` | `{"updated": true, "id": 1}` | 200 | `json.updated == true` |
| PATCH | `https://httpbin.org/patch` | `{"patched": true}` | 200 | `json.patched == true` |
| DELETE | `https://httpbin.org/delete` | *(none)* | 200 | `url` field echoes URL |
| HEAD | `https://httpbin.org/get` | *(none)* | 200 | Empty body, headers visible |
| OPTIONS | `https://httpbin.org/get` | *(none)* | 200 | Response header `Allow` present |

- [ ] PUT
- [ ] PATCH
- [ ] DELETE
- [ ] HEAD
- [ ] OPTIONS

---

## 2. Auth

### 2a. Basic Auth — success
- [ ] **Method:** `GET`
- [ ] **URL:** `https://httpbin.org/basic-auth/alice/wonderland`
- [ ] **Auth → Basic:** username `alice`, password `wonderland`
- [ ] **Status:** `200`
- [ ] Response: `{ "authenticated": true, "user": "alice" }`
- [ ] **Sanity check:** outgoing `Authorization` header equals `Basic YWxpY2U6d29uZGVybGFuZA==` (no trailing space — verify with Copy as cURL if needed; trailing space = trailing char in your base64)

### 2b. Basic Auth — failure
- [ ] Same URL, password `WRONG`
- [ ] **Status:** `401`
- [ ] Response header `WWW-Authenticate` contains `Basic`

### 2c. Bearer Token
- [ ] **Method:** `GET`
- [ ] **URL:** `https://httpbin.org/bearer`
- [ ] **Auth → Bearer Token:** `abc123anything`
- [ ] **Status:** `200`
- [ ] Response: `{ "authenticated": true, "token": "abc123anything" }`
- [ ] Remove the token → **Status:** `401`

### 2d. API Key — in header
- [ ] **Method:** `GET`
- [ ] **URL:** `https://httpbin.org/headers`
- [ ] **Auth → API Key:** key `X-Api-Key`, value `my-secret-key-001`, add to: **header**
- [ ] Response `headers["X-Api-Key"]` equals `my-secret-key-001`

### 2e. API Key — in query
- [ ] **Method:** `GET`
- [ ] **URL:** `https://httpbin.org/get`
- [ ] **Auth → API Key:** same key/value, add to: **query params**
- [ ] URL bar shows `?X-Api-Key=my-secret-key-001`
- [ ] Response `args["X-Api-Key"]` equals `my-secret-key-001`

---

## 3. Collections & Folders

- [ ] Create collection named exactly `QA Suite`
- [ ] Save the request from **1a** as `Smoke - GET`
- [ ] Save the request from **2a** as `Basic Auth - success`
- [ ] Inside `QA Suite`, create folder `Auth`
- [ ] Move `Basic Auth - success` into `Auth` (drag or right-click → Move)
- [ ] Rename `Smoke - GET` → `Smoke - GET httpbin`
- [ ] Right-click → Duplicate → result named `Smoke - GET httpbin copy` (or similar)
- [ ] Right-click → Delete the copy → confirms with prompt → removed
- [ ] Close VS Code completely. Reopen → `QA Suite` still has 1 root request + `Auth` folder with 1 request inside

---

## 4. Environments & Variables

### 4a. Create three environments
| Env name | Variable | Value |
|---|---|---|
| `dev` | `base_url` | `https://httpbin.org` |
| `staging` | `base_url` | `https://httpbin.org` |
| `prod` | `base_url` | `https://httpbin.org` |

- [ ] All three appear in the environment dropdown
- [ ] Switch active env to `dev`

### 4b. Variable substitution
- [ ] New request, **URL:** `{{base_url}}/get`
- [ ] **Status:** `200`, response `url` equals `https://httpbin.org/get`
- [ ] Switch active env to `staging` → resend → same result (same value, on purpose)
- [ ] Switch to `prod` → resend → same result

### 4c. Autocomplete
- [ ] In the URL bar, type `{{ba` → suggestion `base_url` appears in dropdown
- [ ] Press Tab/Enter → fills `{{base_url}}`
- [ ] In **Headers**, add header `X-Env-URL: {{base_url}}` → autocomplete fires here too
- [ ] In **Body → raw JSON**, type `{ "url": "{{ba` → autocomplete fires here too

### 4d. Dynamic / built-in variables
- [ ] **URL:** `https://httpbin.org/get?ts={{$timestamp}}&uuid={{$randomUUID}}`
- [ ] Send → `args.ts` is a 10-digit epoch second number (e.g. `1731926400`)
- [ ] `args.uuid` matches UUID format `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`
- [ ] Send again → both values are different from the previous send

---

## 5. GraphQL

- [ ] New request → switch to **GraphQL** mode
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
- [ ] **Status:** `200`
- [ ] Response: `data.country.name = "India"`, `capital = "New Delhi"`, `currency = "INR"`, `languages` includes `{ "name": "Hindi" }` and `{ "name": "English" }`
- [ ] Change variable to `{ "code": "JP" }` → `name = "Japan"`, `capital = "Tokyo"`, `currency = "JPY"`
- [ ] In query pane, type `cou` → autocomplete suggests `country` (and others)
- [ ] Run an invalid field, e.g. add `populations` inside `country { ... }` → response contains `errors` array with a "Cannot query field" message

---

## 6. WebSocket

### 6a. Connect — echo
- [ ] New request → **WebSocket** mode
- [ ] **URL:** `wss://echo.websocket.org`
- [ ] **Connect** → connection status indicator shows **Connected** within 3s
- [ ] Connection log shows handshake completed (101 Switching Protocols if your UI exposes it)

### 6b. Send text, receive echo
- [ ] **Message:** `hello postmate`
- [ ] **Send** → outbound row appears in log (e.g. `↑ hello postmate`)
- [ ] Within 1s, inbound row appears (e.g. `↓ hello postmate`)
- [ ] Inbound and outbound are visually distinct (color / icon / alignment)
- [ ] Each message has a timestamp `HH:MM:SS` or similar

### 6c. Send JSON
- [ ] **Message:**
  ```json
  {"type":"ping","payload":{"id":1,"ts":1700000000}}
  ```
- [ ] Echoed back; clicking the message expands a pretty-printed view (indented JSON)
- [ ] Toggle "pretty" vs "raw" if your UI offers it

### 6d. Send binary *(skip if your UI doesn't support binary yet — note it in scratchpad)*
- [ ] Switch message type to **binary** → paste hex: `48 65 6c 6c 6f`
- [ ] 5 bytes sent; inbound shows 5 bytes back
- [ ] Inbound is rendered as hex `48 65 6c 6c 6f` and/or ASCII `Hello`

### 6e. Custom handshake headers
- [ ] Disconnect first
- [ ] Add headers:
  | Key | Value |
  |---|---|
  | `X-Test-Source` | `postmate-qa` |
  | `Sec-WebSocket-Protocol` | `chat` |
- [ ] Reconnect → status returns to Connected
- [ ] Server selects `chat` as the negotiated protocol (visible if your UI exposes the 101 response headers)

### 6f. Query params on WS URL
- [ ] **URL:** `wss://echo.websocket.org?token=abc123&room=lobby`
- [ ] Connect → succeeds
- [ ] Send `test` → echoed back

### 6g. High-frequency stream
- [ ] **URL:** `wss://ws.coincap.io/prices?assets=bitcoin,ethereum,solana,cardano`
- [ ] Connect → messages stream in continuously (typically 1–5 per second)
- [ ] Each message is JSON, e.g. `{ "bitcoin": "67234.12", "ethereum": "3421.55" }` (asset → USD price string)
- [ ] After 30 seconds: UI is still responsive (scroll, switch tabs, type elsewhere)
- [ ] Pause auto-scroll → log stops scrolling but counter keeps incrementing
- [ ] Disconnect → message flow stops immediately

> **Fallback if CoinCap is down:** try `wss://stream.binance.com:9443/ws/btcusdt@trade` — works from non-US regions, may be geo-blocked in the US.

### 6h. Filtering
- [ ] With the CoinCap stream running (or after), filter log for `bitcoin` → all visible messages contain a `bitcoin` field
- [ ] Clear filter → all messages back
- [ ] Export log (if supported) → file downloads, opens as valid JSON/text

### 6i. Reconnect
- [ ] Connect to `wss://echo.websocket.org`
- [ ] Turn Wi-Fi off → status flips to **Disconnected** within ~10s with a reason (e.g. `1006 abnormal closure`)
- [ ] Turn Wi-Fi back on → either auto-reconnects, or one **Reconnect** click brings it back
- [ ] Manual disconnect button → close frame sent, status = **Disconnected** with code `1000 normal closure`

### 6j. Variables in WS
- [ ] In `dev` env, add variable `ws_url` = `wss://echo.websocket.org`
- [ ] In `dev` env, add variable `user_name` = `qa-bot`
- [ ] **URL:** `{{ws_url}}`
- [ ] **Message:** `{ "user": "{{user_name}}", "msg": "hi" }`
- [ ] Echoed message contains the literal `qa-bot` (variable was substituted before send)

### 6k. WS edge cases
| Case | Input | Expected |
|---|---|---|
| Wrong scheme | `http://echo.websocket.org` | Either auto-upgrades to ws/wss or shows clear validation error |
| Unreachable host | `wss://this-host-does-not-exist-99999.example` | Connection-failed error within ~30s |
| Wrong port | `wss://echo.websocket.org:9999` | Timeout or refused, with clear message |
| Send while disconnected | Type message, hit Send | Either queued + sent on connect, OR blocked with clear error (note which in scratchpad) |
| Huge message | Paste a 100,000-character string (`'x'.repeat(100000)` in browser console) and send | Sent without UI freeze; echo arrives |

- [ ] Wrong scheme
- [ ] Unreachable host
- [ ] Wrong port
- [ ] Send while disconnected
- [ ] Huge message

---

## 7. Pre-/Post-Request Scripts & Tests

### 7a. Pre-request — set a timestamp
- [ ] **URL:** `https://httpbin.org/get?ts={{ts}}`
- [ ] **Pre-request script:**
  ```javascript
  pm.environment.set("ts", Date.now());
  ```
- [ ] Send → `args.ts` is a 13-digit epoch ms (e.g. `1731926412345`)
- [ ] Send again 2 seconds later → `args.ts` is larger by ~2000

### 7b. Post-request tests
- [ ] On the same request, **Tests script:**
  ```javascript
  pm.test("Status is 200", function () {
    pm.response.to.have.status(200);
  });
  pm.test("Response time < 2000ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(2000);
  });
  pm.test("Body has url field", function () {
    pm.expect(pm.response.json()).to.have.property("url");
  });
  pm.test("ts arg is a number string", function () {
    pm.expect(pm.response.json().args.ts).to.match(/^\d+$/);
  });
  ```
- [ ] All 4 tests show as PASSED in the test results panel
- [ ] Tamper one (change `200` to `999`) → that one test fails, others still pass

### 7c. Tabular assertions *(use whatever UI Postmate Client provides for non-script assertions)*
Add via the tabular/visual assertion editor:
| Source | Operator | Value |
|---|---|---|
| Status code | equals | `200` |
| Response time (ms) | less than | `2000` |
| Body (text) | contains | `httpbin` |
| Body JSON path `$.url` | equals | `https://httpbin.org/get` (with whatever query string you used) |

- [ ] All four pass

### 7d. JSON Schema generator
- [ ] Run request 1a (`https://httpbin.org/get`)
- [ ] In the response panel, click **Generate Schema** (or whatever it's labeled)
- [ ] Output is valid JSON Schema (starts with `"$schema"` or has `"type": "object"`)
- [ ] Paste the generated schema into a new assertion: `Body matches schema → <pasted>`
- [ ] Rerun the request → assertion passes
- [ ] Modify the schema to require a non-existent field (`"required": ["nonexistent"]`) → rerun → assertion fails

---

## 8. Request Chaining

### 8a. Request A — produce token
- [ ] Save as `Login (chain A)`
- [ ] **Method:** `POST`
- [ ] **URL:** `https://httpbin.org/anything`
- [ ] **Body → raw JSON:**
  ```json
  { "token": "tok_abc123xyz" }
  ```
- [ ] **Tests script:**
  ```javascript
  const body = pm.response.json();
  pm.environment.set("auth_token", body.json.token);
  pm.test("Token captured", function () {
    pm.expect(pm.environment.get("auth_token")).to.eql("tok_abc123xyz");
  });
  ```
- [ ] Send → "Token captured" passes
- [ ] Open the environment editor → `auth_token` has value `tok_abc123xyz`

### 8b. Request B — consume token
- [ ] Save as `Bearer (chain B)`
- [ ] **Method:** `GET`
- [ ] **URL:** `https://httpbin.org/bearer`
- [ ] **Auth → Bearer Token:** `{{auth_token}}`
- [ ] Send → **Status:** `200`, response: `{ "authenticated": true, "token": "tok_abc123xyz" }`

### 8c. Visual chaining *(if supported)*
- [ ] Find the visual chain/flow UI
- [ ] Wire `Login (chain A)` → `Bearer (chain B)` without the script in 8a
- [ ] Run the chain → B succeeds with token from A

---

## 9. Import

### 9a. Postman v2.1 collection
- [ ] Import file: `sample-postman-collection.json` (companion file)
- [ ] After import, a new collection `Sample Postman Collection` appears with 3 requests:
  | Name | Method | URL |
  |---|---|---|
  | GET httpbin | GET | `https://httpbin.org/get` |
  | POST httpbin | POST | `https://httpbin.org/post` |
  | Basic Auth | GET | `https://httpbin.org/basic-auth/alice/wonderland` |
- [ ] Open `POST httpbin` → body is raw JSON `{"hello":"world"}`
- [ ] Open `Basic Auth` → auth type is Basic, user `alice`, password `wonderland`
- [ ] Send each → all return 200

### 9b. OpenAPI 3.0 — Petstore
- [ ] Import URL: `https://petstore3.swagger.io/api/v3/openapi.json`
- [ ] Collection appears with folders `pet`, `store`, `user`
- [ ] Folder `pet` has at least these requests: `POST /pet`, `PUT /pet`, `GET /pet/findByStatus`, `GET /pet/{petId}`, `DELETE /pet/{petId}`
- [ ] Open `GET /pet/findByStatus` → query param `status` exists with example value `available`
- [ ] Hit Send → **Status:** `200`, body is a JSON array

### 9c. Swagger 2.0 — Petstore
- [ ] Import URL: `https://petstore.swagger.io/v2/swagger.json`
- [ ] Collection appears with the same three folders
- [ ] `GET /pet/findByStatus` works (same as above)

### 9d. cURL paste
- [ ] In your "New from cURL" dialog, paste:
  ```bash
  curl -X POST 'https://httpbin.org/post?source=curl-import' \
    -H 'Content-Type: application/json' \
    -H 'X-Source: curl-import' \
    -d '{"imported":"from curl","ok":true}'
  ```
- [ ] Resulting request:
  - Method: POST
  - URL: `https://httpbin.org/post?source=curl-import` (or URL + params tab populated)
  - Headers: `Content-Type` and `X-Source` present
  - Body (raw JSON): `{"imported":"from curl","ok":true}`
- [ ] Send → `json.imported == "from curl"`, `args.source == "curl-import"`

### 9e. Re-import behavior
- [ ] Import `sample-postman-collection.json` a second time
- [ ] Confirm the prompt offers at least: **Merge / Skip / Overwrite / Import as new** (note which options exist)
- [ ] Pick **Import as new** → second collection appears alongside the first

---

## 10. Data Tables (CSV) & Tagging

### 10a. Attach CSV
- [ ] Use companion file `users.csv`:
  ```csv
  username,password,_dtag
  alice,wonderland,login
  bob,builder,login
  carol,danvers,signup
  dave,grohl,
  ```
- [ ] Attach to `dev` environment
- [ ] In any request under `dev`, the variables `{{username}}` and `{{password}}` autocomplete

### 10b. Substitution
- [ ] **URL:** `https://httpbin.org/basic-auth/{{username}}/{{password}}`
- [ ] **Auth → Basic:** username `{{username}}`, password `{{password}}`
- [ ] Run with row 1 (alice/wonderland) → **200**, `{ "authenticated": true, "user": "alice" }`
- [ ] Run with row 2 (bob/builder) → **404** (httpbin path `/basic-auth/bob/builder` exists per-request, returns 200; if your client substitutes both URL and auth header, expect 200 with user `bob`)
- [ ] **Expected behavior:** variable substitution happens in both URL and auth fields

### 10c. _dtag filtering
> Convention: empty `_dtag` means "applies to all", a value means "only requests tagged with this dtag use this row".

- [ ] Tag the request with dtag `login`
- [ ] Run across the CSV → rows used: alice, bob (matching dtag) **and** dave (blank dtag, applies to all). Carol skipped.
- [ ] Change request tag to `signup` → rows used: carol, dave
- [ ] Remove tag from request → all 4 rows run

---

## 11. Collection Runner

### 11a. Basic run
- [ ] Open `QA Suite` → Run
- [ ] Select: all requests, 1 iteration, env `dev`
- [ ] Summary shows: **Total: N**, **Passed: N**, **Failed: 0** (where N = number of requests with tests)
- [ ] Click into a request in the report → see its test results

### 11b. Run with data
- [ ] Run again, attach `users.csv`
- [ ] Iteration count = 4 (one per CSV row)
- [ ] Each iteration shows which row was used

### 11c. Force a failure
- [ ] Pick any request in `QA Suite`, add to its **Tests** script:
  ```javascript
  pm.test("Intentional fail", function () {
    pm.expect(1).to.eql(2);
  });
  ```
- [ ] Rerun → summary shows **Failed: 1** (or more)
- [ ] **Document behavior:** does the runner stop on first failure or continue? Note in scratchpad.
- [ ] Remove the failing test before moving on

---

## 12. Response Compare

### 12a. Single-row diff
Create these two envs (in addition to dev/staging/prod from section 4):
| Env | Variable | Value |
|---|---|---|
| `compare-A` | `path` | `/get?v=1&env=A` |
| `compare-B` | `path` | `/get?v=2&env=B` |

- [ ] New request, **URL:** `https://httpbin.org{{path}}`
- [ ] **Compare A vs B**
- [ ] Diff panel highlights **at least** these differences:
  - `args.v`: `1` ↔ `2`
  - `args.env`: `A` ↔ `B`
  - `url`: ends in `?v=1&env=A` ↔ `?v=2&env=B`
- [ ] Now edit `compare-B.path` to match `compare-A.path` exactly → re-compare → result: **No differences** (or equivalent)

### 12b. Bulk compare with CSV
- [ ] Use companion file `compare-inputs.csv`:
  ```csv
  id,query
  1,foo
  2,bar
  3,baz
  ```
- [ ] **URL:** `https://httpbin.org/get?id={{id}}&q={{query}}`
- [ ] Run bulk compare A vs B with this CSV
- [ ] Summary: **3 total**
- [ ] Per-row drill-down shows the same diffs as 12a, for each id/query pair
- [ ] Now change `compare-A.path` and `compare-B.path` to identical values → rerun → **3 passed**

---

## 13. CLI *(may have unknowns — fill in from official docs)*

> **TODO before running:** confirm the CLI install command and binary name from `https://www.postmateclient.com/ci-cd/cli-reference`. Commands below use `postmate` as a placeholder.

- [ ] Install per docs (record the exact command in scratchpad)
- [ ] Export `QA Suite` collection → save as `qa-suite.json`
- [ ] Export `dev` env → save as `dev-env.json`
- [ ] Run:
  ```bash
  postmate run ./qa-suite.json --env ./dev-env.json
  ```
- [ ] All tests green → exit code 0:
  ```bash
  echo $?     # → 0
  ```
- [ ] Re-add the intentional failing test from 11c, rerun CLI:
  ```bash
  echo $?     # → non-zero
  ```
- [ ] Remove failing test.
- [ ] HTML report:
  ```bash
  postmate run ./qa-suite.json --env ./dev-env.json --reporter html --out report.html
  ```
- [ ] `report.html` opens in browser, shows pass/fail per request

### 13a. CI snippet *(optional — adjust package name after checking docs)*
```yaml
name: API tests
on: [push]
jobs:
  api:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm i -g @postmate/cli   # TODO: confirm actual npm package name
      - run: postmate run ./qa-suite.json --env ./dev-env.json
```
- [ ] Wired into a throwaway repo, action runs green

---

## 14. Local-First / Privacy

- [ ] Find storage path (try these in order — record which one wins):
  - macOS: `~/Library/Application Support/Code/User/globalStorage/postmate-lab.postmate*/`
  - Linux: `~/.config/Code/User/globalStorage/postmate-lab.postmate*/`
  - Windows: `%APPDATA%\Code\User\globalStorage\postmate-lab.postmate*\`
- [ ] Open one file in the folder → it's plain JSON, contains your collections / envs in readable form
- [ ] Turn off Wi-Fi, restart VS Code → extension loads, UI works, request to a `localhost` URL still works (try `http://localhost:9999` even if nothing's there — you should get a clear "could not connect" rather than the extension failing to render)
- [ ] During normal use, open **Help → Toggle Developer Tools → Network** tab → no outbound calls to `postmateclient.com` or other postmate-owned domains (only the API hosts you typed)
- [ ] Uninstall extension → record what happens to the storage folder (preserved? cleaned?)

---

## 15. Edge Cases

| Case | Input | Expected |
|---|---|---|
| Invalid URL | URL = `not-a-url` | Validation error before send; no network call |
| Unreachable host | `https://this-domain-does-not-exist-99999.example` | "Could not connect" within ~30s |
| Timeout | `https://httpbin.org/delay/30`, request timeout = 2s | Times out at ~2s with clear error |
| 404 with body | `https://httpbin.org/status/404` | Status 404, body shown (even if empty) |
| 500 with body | `https://httpbin.org/status/500` | Status 500, body shown |
| Big stream | `https://httpbin.org/stream/1000` | All 1000 JSON lines arrive; UI stays responsive |
| Binary image | `https://httpbin.org/image/png` | PNG renders inline OR offers a download |
| Self-signed cert | `https://self-signed.badssl.com/` | Cert error + option to proceed anyway (or clear refusal) |
| Cancel in-flight | `https://httpbin.org/delay/10`, click Cancel at 2s | Request actually halts; no late response appears |
| Bad JSON body | Body = `{"unterminated":` | Validation warning before Send |
| Redirect | `https://httpbin.org/redirect/3` | Final 200 reached; redirect chain visible if your UI shows it |
| Gzipped | `https://httpbin.org/gzip` | Body shown decompressed (not raw bytes); response header notes gzip |
| Cookies | `https://httpbin.org/cookies/set?foo=bar` then `https://httpbin.org/cookies` | Second request shows `cookies.foo == "bar"` |

- [ ] Invalid URL
- [ ] Unreachable host
- [ ] Timeout
- [ ] 404 with body
- [ ] 500 with body
- [ ] Big stream
- [ ] Binary image
- [ ] Self-signed cert
- [ ] Cancel in-flight
- [ ] Bad JSON body
- [ ] Redirect
- [ ] Gzipped
- [ ] Cookies

---

## 16. UX Polish

- [ ] Switch VS Code theme: **Light Modern** → all text legible, no white-on-white
- [ ] Switch to **Dark+** → same
- [ ] Switch to **Default High Contrast** → same
- [ ] Keyboard: focus URL bar, press Ctrl+Enter (Cmd+Enter on macOS) → request sends. If not, record the actual shortcut.
- [ ] Open 5 requests in tabs → each tab keeps its own state (body, headers, response). Switching tabs is instant.
- [ ] Close VS Code with 5 tabs open, reopen → tabs and their contents restored (or document if not)
- [ ] Right-click a saved request → **Copy as cURL** → paste into terminal → command runs and produces the same response status as in-app
- [ ] Search "httpbin" in the collections sidebar → all requests with `httpbin` in name or URL surface
- [ ] Drag a request from `Auth` folder back to root → moves, persists after reload

---

## Scratchpad

```
- [bug] §X.Y: <what happened> / <what was expected>
- [nit] §X.Y: <small annoyance>
- [nice] §X.Y: <unexpected good>
- [question] §X.Y: <ambiguity>
- [todo] §X.Y: <thing you couldn't verify, e.g. CLI package name>
```
