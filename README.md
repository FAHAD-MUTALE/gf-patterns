
```markdown
# gf for JavaScript recon: workflow and patterns

This guide takes you from a domain name to a folder of readable JavaScript, then shows what each gf pattern can pull out of it. Every sample output below is illustrative (made-up `example.com` data), not a real run, so your results will differ.

## Setup

Install these tools once. Only run them against sites you own or have permission to test.

```bash
go install github.com/tomnomnom/gf@latest
go install github.com/tomnomnom/fff@latest
go install github.com/tomnomnom/waybackurls@latest
go install github.com/lc/gau/v2/cmd/gau@latest
go install github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest
go install github.com/projectdiscovery/httpx/cmd/httpx@latest
npm install -g js-beautify
mkdir -p ~/.gf
```

Make sure `~/go/bin` is on your PATH. Check each tool's flags with `-h`, since options can change between versions.

## Step 1: collect URLs

Combine live crawling data with archived URLs so you see both current and forgotten JavaScript files.

```bash
mkdir -p ~/recon/example.com && cd ~/recon/example.com

subfinder -d example.com -silent | httpx -silent > live.txt

cat live.txt | waybackurls  > wayback.txt
echo example.com | gau      > gau.txt

cat live.txt wayback.txt gau.txt | sort -u > urls.txt
wc -l urls.txt
```

Example output (illustrative):

```text
18432 urls.txt
```

## Step 2: filter the JavaScript URLs

Keep only URLs that end in `.js`, drop query strings and noise, and skip libraries you do not need to read.

```bash
grep -iE '\.js(\?|$)' urls.txt \
  | sed 's/\?.*//' \
  | grep -viE '(jquery|bootstrap|analytics|gtag|fontawesome|\.min\.map)' \
  | sort -u > js-urls.txt

wc -l js-urls.txt
head -3 js-urls.txt
```

Example output (illustrative):

```text
212 js-urls.txt
https://app.example.com/static/js/main.4f2a9c1e.js
https://app.example.com/static/js/runtime.88aa31.js
https://www.example.com/assets/app-bundle.js
```

Third-party JavaScript (ads, trackers) is usually not part of the target, so filter by host if you only want the target's own code: `grep -E '//([a-z0-9-]+\.)*example\.com/' js-urls.txt`.

## Step 3: fetch with fff

fff downloads each URL and saves the response to disk, one `.body` file and one `.headers` file per request, grouped by host. Run `fff -h` first to confirm the flags in your version.

```bash
cat js-urls.txt | fff -d 100 -S -o out
```

- `-d 100` waits 100 ms between requests so you do not hammer the server.
- `-S` saves responses regardless of status code, so you also keep 403 and 404 pages for reference.
- `-o out` sets the output folder.

Check what you got:

```bash
find out -name '*.body' | wc -l
ls out/app.example.com | head -4
```

Example output (illustrative):

```text
207
3e51a0c8f2.body
3e51a0c8f2.headers
91bb04d7aa.body
91bb04d7aa.headers
```

File names are hashes, so the `.headers` file next to each body is how you map a body back to its URL. Open one to see the request line and response headers.

## Step 4: beautify

Beautify every body before you run any pattern, because minified files are a single line and every match would print the whole file.

```bash
mkdir -p pretty
for f in $(find out -name '*.body'); do
  js-beautify "$f" -o "pretty/$(basename "$f" .body).js" 2>/dev/null
done
ls pretty | wc -l
```

From here on, run every pattern against `pretty/`.

If some responses turned out to be HTML error pages instead of JavaScript, they will still be beautified harmlessly. You can drop them with `grep -L 'function\|=>' pretty/*.js`.

## Patterns part 1: map the app

These four patterns answer the first questions you have about any frontend: which paths exist, where requests are made, which pages exist, and which hosts it talks to. Each one is saved once with `gf -save name flags 'regex'`, then run as `gf name pretty/`. The odd-looking `'"'"'` in the regexes is how a single quote is written inside a single-quoted shell string.

### endpoints

**Finds:** quoted strings that start with `/`, which are nearly always API paths and routes. This is the most valuable pattern.

```bash
gf -save endpoints -HnroE '["'"'"'`]/[a-zA-Z0-9_./?&=-]{3,}'

gf endpoints pretty/ | cut -d: -f3- | sort -u | head
```

Example output (illustrative):

```text
"/api/v2/users
"/api/v2/users/profile?id=
"/api/v2/orders
"/auth/refresh
"/static/img/logo.svg
```

**Use it for:** a list of every backend path the frontend knows about, including ones with no visible link in the UI. Drop the `/static` and image lines and what remains is the API surface.

### calls

**Finds:** the places where the code makes network requests (originally called `fetches`).

```bash
gf -save calls -HnrE '(fetch|axios[.a-z]*|XMLHttpRequest|\$\.(ajax|get|post))\('

gf calls pretty/ | head
```

Example output (illustrative):

```text
pretty/3e51a0c8f2.js:1042:    return fetch(API_BASE + "/api/v2/users", {
pretty/3e51a0c8f2.js:1187:    axios.post("/auth/refresh", { token: t })
pretty/91bb04d7aa.js:310:    const xhr = new XMLHttpRequest();
```

**Use it for:** jumping straight to the code that builds a request. Open the file at that line and read the method, headers and body around it. Pair it with `endpoints`: endpoints tell you what exists, calls tell you how it is used.

### routes

**Finds:** frontend page routes defined as `path: "/..."` or `route = "/..."`.

```bash
gf -save routes -HnrE '(path|route)s?\s*[:=]\s*["'"'"']/'

gf routes pretty/ | head
```

Example output (illustrative):

```text
pretty/3e51a0c8f2.js:2210:      path: "/dashboard",
pretty/3e51a0c8f2.js:2218:      path: "/settings/billing",
pretty/3e51a0c8f2.js:2226:      path: "/admin/reports",
```

**Use it for:** the page structure of a single-page app, including screens that are not linked from the menu. It overlaps with `endpoints`, so keep it only if you want page paths separated from API paths.

### urls

**Finds:** every full `http(s)://` URL written into the code.

```bash
gf -save urls -HnroE 'https?://[a-zA-Z0-9./?=_%:-]+'

gf urls pretty/ | cut -d: -f3- | sort -u
```

Example output (illustrative):

```text
https://api.example.com/v2
https://cdn.example.com/assets
https://staging-api.example.com
https://sentry.io/api/4412/store
https://js.stripe.com/v3
```

**Use it for:** a quick picture of the app's dependencies: its API hosts, CDNs, third-party services and any leftover staging or internal hostnames.

## Patterns part 2: understand behaviour and config

These four patterns explain how the app behaves in the browser and how it is configured. They return fewer hits than part 1 but often explain a lot.

### storage

**Finds:** every use of browser storage and cookies.

```bash
gf -save storage -HnrE '(localStorage|sessionStorage|document\.cookie|indexedDB)'

gf storage pretty/ | head
```

Example output (illustrative):

```text
pretty/3e51a0c8f2.js:455:  localStorage.setItem("auth_token", res.token);
pretty/3e51a0c8f2.js:471:  const t = localStorage.getItem("auth_token");
pretty/91bb04d7aa.js:88:  document.cookie = "lang=" + code;
```

**Use it for:** understanding how login state, tokens and user preferences are kept. The key names (`auth_token`, `lang`) tell you what the app remembers.

### comments

**Finds:** developer notes left in the code.

```bash
gf -save comments -HnrE '(//|/\*).*(TODO|FIXME|HACK|XXX|deprecated)'

gf comments pretty/ | head
```

Example output (illustrative):

```text
pretty/3e51a0c8f2.js:902:  // TODO: remove v1 endpoint after migration
pretty/3e51a0c8f2.js:1310:  // HACK: retry once because the API is flaky
pretty/91bb04d7aa.js:77:  /* deprecated: use /api/v2/orders */
```

**Use it for:** spotting old versus new API versions, unfinished features and areas the developers consider fragile. Hit rate is low, but each hit is usually informative.

### flags

**Finds:** feature flags and experiment toggles.

```bash
gf -save flags -HnrE '(feature|flag|experiment|toggle)[A-Za-z_]*\s*[:=]'

gf flags pretty/ | head
```

Example output (illustrative):

```text
pretty/3e51a0c8f2.js:140:  featureNewCheckout: false,
pretty/3e51a0c8f2.js:141:  featureBetaReports: false,
pretty/91bb04d7aa.js:52:  experimentId: "exp_881",
```

**Use it for:** learning which features exist but are switched off for you, which tells you what the product is building next.

### env

**Finds:** configuration values such as base URLs and environment names.

```bash
gf -save env -HnrE '(process\.env|NODE_ENV|API_(BASE|URL|HOST)|BASE_URL)'

gf env pretty/ | head
```

Example output (illustrative):

```text
pretty/3e51a0c8f2.js:12:  const API_BASE = "https://api.example.com/v2";
pretty/3e51a0c8f2.js:13:  const NODE_ENV = "production";
pretty/91bb04d7aa.js:9:  baseURL: process.env.REACT_APP_API_URL,
```

**Use it for:** finding the real API base, and checking whether a build is production or leaking a staging setup.

## Patterns part 3: find more code and follow its structure

These five patterns help you reach JavaScript you have not fetched yet and understand how files connect. Run `chunks` and `sourcemaps` early, because they can change how much code you have.

### chunks

**Finds:** references to other JavaScript files that the app loads on demand.

```bash
gf -save chunks -HnroE '["'"'"'][a-zA-Z0-9_./-]+\.chunk\.js["'"'"']|[a-zA-Z0-9_-]+\.[a-f0-9]{8,}\.js'

gf chunks pretty/ | cut -d: -f3- | sort -u | head
```

Example output (illustrative):

```text
"static/js/2.7c1f0a.chunk.js"
"static/js/billing.b92e11.chunk.js"
"static/js/admin.0de4f3.chunk.js"
```

**Use it for:** completing your collection. Build full URLs from these names, add them to `js-urls.txt` and fetch again with fff. Strip the quotes and adjust the prefix to where the app serves its files:

```bash
gf chunks pretty/ | cut -d: -f3- | tr -d "\"'" | sort -u \
  | sed 's#^#https://app.example.com/#' >> js-urls.txt
```

Lazy-loaded files like `admin` and `billing` are often not in any archive, so they are easy to miss.

### sourcemaps

**Finds:** pointers to source map files, which can contain the original, unminified source.

```bash
gf -save sourcemaps -HnrE 'sourceMappingURL='

gf sourcemaps pretty/
```

Example output (illustrative):

```text
pretty/3e51a0c8f2.js:9120://# sourceMappingURL=main.4f2a9c1e.js.map
```

**Use it for:** checking whether readable source is available. If the `.map` file downloads, list what it holds:

```bash
curl -s https://app.example.com/static/js/main.4f2a9c1e.js.map -o main.map
jq -r '.sources[]' main.map | head
```

Example output (illustrative):

```text
webpack:///./src/api/client.js
webpack:///./src/pages/Dashboard.jsx
webpack:///./src/store/auth.js
```

Not every site publishes maps, so a 404 here is normal.

### imports

**Finds:** where one file pulls in another.

```bash
gf -save imports -HnrE '(import .* from|require\(|import\()'

gf imports pretty/ | head
```

Example output (illustrative):

```text
pretty/ab12cd34ef.js:3:import { apiClient } from "./api/client";
pretty/ab12cd34ef.js:4:const utils = require("./utils");
pretty/ab12cd34ef.js:60:const Admin = () => import("./pages/Admin");
```

**Use it for:** tracing which file depends on which. It works best on unbundled or source-mapped code. In webpack bundles, imports are rewritten to `__webpack_require__`, so expect few hits there.

### exports

**Finds:** what each file makes available to others.

```bash
gf -save exports -HnrE '(export (default|const|function|class)|module\.exports|exports\.[a-zA-Z_]+)'

gf exports pretty/ | head
```

Example output (illustrative):

```text
pretty/ab12cd34ef.js:10:export const apiClient = createClient();
pretty/ab12cd34ef.js:22:export default function Dashboard() {
pretty/cd56ef78ab.js:5:module.exports = { login, logout };
```

**Use it for:** finding the named functions and components worth reading, such as `apiClient` or `login`. Together with `imports`, you can follow a function from where it is defined to where it is used.

### webpack

**Finds:** webpack bundle markers.

```bash
gf -save webpack -HnrE '(webpackChunk|__webpack_require__|webpackJsonp)'

gf webpack pretty/ | head -3
```

Example output (illustrative):

```text
pretty/3e51a0c8f2.js:1:(self.webpackChunkexample_app = self.webpackChunkexample_app || []).push([[2], {
pretty/3e51a0c8f2.js:48:  var r = __webpack_require__("./src/api/client.js");
```

**Use it for:** telling bundles apart from plain scripts. The name after `webpackChunk` (here `example_app`) is the project name, and `__webpack_require__("./src/...")` lines reveal original file paths even without a source map.

## Patterns part 4: specific technologies and build info

These five patterns are situational: run them when the app uses real-time features, GraphQL, or when you want to compare builds over time.

### graphql

**Finds:** GraphQL queries, mutations and `gql` template strings.

```bash
gf -save graphql -HnrE '(query|mutation|subscription)\s+[A-Za-z_]+\s*[({]|gql`'

gf graphql pretty/ | head
```

Example output (illustrative):

```text
pretty/91bb04d7aa.js:640:  query GetUser($id: ID!) {
pretty/91bb04d7aa.js:655:  mutation UpdateProfile($input: ProfileInput!) {
pretty/91bb04d7aa.js:700:const ORDERS = gql`
```

**Use it for:** reading the data model straight from the frontend: operation names, fields and arguments.

### websockets

**Finds:** real-time connections.

```bash
gf -save websockets -HnrE '(new WebSocket|wss?://|io\()'

gf websockets pretty/ | head
```

Example output (illustrative):

```text
pretty/91bb04d7aa.js:812:  const ws = new WebSocket("wss://live.example.com/socket");
pretty/91bb04d7aa.js:830:  const socket = io("https://chat.example.com");
```

**Use it for:** finding live endpoints that normal request filters miss, then reading the code around them to see what message types are sent.

### events

**Finds:** event listeners and cross-window messaging.

```bash
gf -save events -HnrE '(addEventListener|\.on\(|postMessage|onmessage)'

gf events pretty/ | head
```

Example output (illustrative):

```text
pretty/91bb04d7aa.js:215:  window.addEventListener("message", handleMessage);
pretty/91bb04d7aa.js:230:  parent.postMessage({ type: "ready" }, "*");
pretty/3e51a0c8f2.js:980:  socket.on("notification", showToast);
```

**Use it for:** understanding how parts of the page communicate. `postMessage` lines show how embedded frames and the main page exchange data.

### versions

**Finds:** version, build and release strings.

```bash
gf -save versions -HnroE '(version|build|release)["'"'"']?\s*[:=]\s*["'"'"'][0-9a-zA-Z._-]+'

gf versions pretty/ | head
```

Example output (illustrative):

```text
pretty/3e51a0c8f2.js:30:version: "2.14.3
pretty/3e51a0c8f2.js:31:build: "20261203-a91f
```

**Use it for:** telling builds apart. Fetch again next week, run `versions`, and a changed value tells you which files to diff.

### libs

**Finds:** frameworks and libraries with version numbers.

```bash
gf -save libs -HnroE '(React|Vue|Angular|jQuery|Next|Nuxt|Svelte|Redux|Vuex)[ .@/v-]*[0-9]+\.[0-9]+'

gf libs pretty/ | cut -d: -f3- | sort -u
```

Example output (illustrative):

```text
React 18.2
Redux 4.2
Vue 2.6
```

**Use it for:** knowing which conventions to expect when reading the code, and noticing old libraries that point to old, rarely touched parts of the app.

## One-shot script and routine

This script runs steps 1 to 4 and every pattern for one domain, writing each pattern's hits to its own file. It saves each pattern only if it does not exist yet, so you can re-run it safely.

```bash
#!/usr/bin/env bash
# usage: ./jsrecon.sh example.com
set -uo pipefail
domain="$1"
mkdir -p ~/.gf "$domain" && cd "$domain" || exit 1

save() { [ -f ~/.gf/"$1".json ] || gf -save "$1" "$2" "$3"; }
save endpoints  -HnroE '["'"'"'`]/[a-zA-Z0-9_./?&=-]{3,}'
save calls      -HnrE  '(fetch|axios[.a-z]*|XMLHttpRequest|\$\.(ajax|get|post))\('
save routes     -HnrE  '(path|route)s?\s*[:=]\s*["'"'"']/'
save urls       -HnroE 'https?://[a-zA-Z0-9./?=_%:-]+'
save storage    -HnrE  '(localStorage|sessionStorage|document\.cookie|indexedDB)'
save comments   -HnrE  '(//|/\*).*(TODO|FIXME|HACK|XXX|deprecated)'
save flags      -HnrE  '(feature|flag|experiment|toggle)[A-Za-z_]*\s*[:=]'
save env        -HnrE  '(process\.env|NODE_ENV|API_(BASE|URL|HOST)|BASE_URL)'
save chunks     -HnroE '["'"'"'][a-zA-Z0-9_./-]+\.chunk\.js["'"'"']|[a-zA-Z0-9_-]+\.[a-f0-9]{8,}\.js'
save sourcemaps -HnrE  'sourceMappingURL='
save imports    -HnrE  '(import .* from|require\(|import\()'
save exports    -HnrE  '(export (default|const|function|class)|module\.exports|exports\.[a-zA-Z_]+)'
save webpack    -HnrE  '(webpackChunk|__webpack_require__|webpackJsonp)'
save graphql    -HnrE  '(query|mutation|subscription)\s+[A-Za-z_]+\s*[({]|gql`'
save websockets -HnrE  '(new WebSocket|wss?://|io\()'
save events     -HnrE  '(addEventListener|\.on\(|postMessage|onmessage)'
save versions   -HnroE '(version|build|release)["'"'"']?\s*[:=]\s*["'"'"'][0-9a-zA-Z._-]+'
save libs       -HnroE '(React|Vue|Angular|jQuery|Next|Nuxt|Svelte|Redux|Vuex)[ .@/v-]*[0-9]+\.[0-9]+'

# 1. collect
subfinder -d "$domain" -silent | httpx -silent > live.txt
{ cat live.txt; waybackurls < live.txt; echo "$domain" | gau; } | sort -u > urls.txt

# 2. filter JS
grep -iE '\.js(\?|$)' urls.txt | sed 's/\?.*//' \
  | grep -viE '(jquery|bootstrap|analytics|gtag|fontawesome)' | sort -u > js-urls.txt

# 3. fetch
cat js-urls.txt | fff -d 100 -S -o out

# 4. beautify
mkdir -p pretty
for f in $(find out -name '*.body'); do
  js-beautify "$f" -o "pretty/$(basename "$f" .body).js" 2>/dev/null
done

# 5. run every pattern
mkdir -p results
for p in endpoints calls routes urls storage comments flags env chunks \
         sourcemaps imports exports webpack graphql websockets events versions libs; do
  gf "$p" pretty/ > "results/$p.txt" 2>/dev/null
  printf '%-12s %s\n' "$p" "$(wc -l < "results/$p.txt")"
done
```

Example output (illustrative):

```text
endpoints    318
calls        96
routes       41
urls         57
storage      23
chunks       14
sourcemaps   2
graphql      0
```

### Suggested routine

1. Open `results/chunks.txt` first, fetch any new files, and re-run the script.
2. Read `results/sourcemaps.txt`; if a map downloads, work from the original source instead.
3. Skim `endpoints.txt` and `urls.txt` to map the app, then use `calls.txt` to jump into the code.
4. Keep a dated copy of `results/` and run `diff -r` against it next week to see what changed.

The first run of the script is also a good time to check each pattern's noise level. Delete or tighten any pattern that returns thousands of unhelpful lines.

## Secrets: credential detection patterns

These four patterns look for leaked passwords, tokens and keys rather than app structure. Run them on `pretty/` like the others. They were built partly from KeysKit (github.com/MrMax4o4/KeysKit), a dataset of 759 API verification templates, whose header names and placeholder variables showed which auth styles (`api_key`, `access_token`, `Bearer`, `client_secret`, etc.) actually occur across real providers.

### creds

**Pattern:**

```bash
gf -save creds -HnriE '(api|app|access|auth|client|session|private|master|user|secret|bearer|refresh|id|encrypt(ion)?|signing|cipher|service[_-]?account|root|admin|superuser|ssh)[_-]?(key|token|secret|credential|pass(word)?)|basic_auth|passw(or)?d|pwd|passphrase|jwt|client_id|webhook[_-]?(url|secret|token)|connection[_-]?string|database[_-]?(password|url|uri)|(aws|gcp|azure|s3)[_-]?(secret|key|token|access[_-]?key)|db[_-]?(pass|password|user|credential)|smtp[_-]?(pass|password|user)|x-(rapidapi-host|sf-token|trackertoken|figma-token|jwt-token|openapihub-key|simplesat-token|key|api-id|pendo-integration-key|smarttoken)|fastly-key|stripo-api-auth|mailsac-key|x-ba-key["'"'"']?\s*[:=]\s*["'"'"'][^"'"'"'[:space:]]{8,}["'"'"']'
```

**Why it's necessary:** this is the main name-based catch-all. Credentials rarely have a fixed shape, so the only way to find them is by the variable name next to them (`api_key`, `client_secret`, `db_password`). It's built as stems (`api|app|access|...` + `key|token|secret`) rather than a fixed list, so it also catches combinations not explicitly listed, such as `app_secret` or `session_token`. It is deliberately wide, so always pipe it through a noise filter:

```bash
gf creds pretty/ | grep -viE 'placeholder|your_|example|changeme|xxxx|required|enter your|type: ?.password|\{\{|process\.env|is required|validation'
```

### dburis

**Pattern:**

```bash
gf -save dburis -HnroE '(mongodb(\+srv)?|postgres(ql)?|mysql|redis|amqp|rediss)://[^/\s:@"'"'"']+:[^/\s@"'"'"']+@[A-Za-z0-9.-]+'
```

**Why it's necessary:** database connection strings carry the username and password inline (`mongodb://user:pass@host`), so they do not fit the `name: value` shape that `creds` looks for. This pattern catches that shape directly, across the common database and queue protocols.

### cloudlit (AWS / GCP literal keys)

**Pattern:**

```bash
gf -save cloudlit -HnroE '(AKIA|ASIA|AGPA|AIDA|AROA|AIPA|ANPA|ANVA|ABIA)[0-9A-Z]{16}|ya29\.[A-Za-z0-9_-]{20,}|AIza[0-9A-Za-z_-]{35}'
```

**Why it's necessary:** AWS access key IDs and GCP API keys and OAuth tokens have a fixed, recognisable prefix (`AKIA`, `ya29.`, `AIza`), so they can be found with no variable name nearby at all, directly in minified code or config dumps. AWS secret keys and Azure keys have no such fixed shape, so they are not included here; they rely on `creds` catching their variable name instead.

### privkeys

**Pattern:**

```bash
gf -save privkeys -HnrE '-----BEGIN (RSA |EC |OPENSSH |DSA |PGP )?PRIVATE KEY-----'
```

**Why it's necessary:** a private key is an unmistakable, fixed marker regardless of file or variable naming, and finding one in frontend-served JavaScript is close to always a real finding, not noise. Covers RSA, EC, OpenSSH, DSA and PGP key blocks.

### Run them together

```bash
for p in creds dburis cloudlit privkeys; do
  echo "== $p =="
  gf "$p" pretty/
done
```

A real hit here should never be tested against live systems or pasted into third-party verification sites. Note the file, line and URL, and report it to the target's owner or through their program.
```