Living document — update these diagrams when adding features.

# BibleApp-pwa — Architecture

**Build Your Own Translation (BYOT)** as an installable progressive web app: one static page (`index.html` — data, routes, styles, and script in a single file), a web app manifest, and a service worker. No build step and no server code of its own: any static host can serve the folder, including from a subpath. It is the reader client of the **bible-project** corpus: Bible data arrives through bible-project's JSON API (see bible-project's `docs/architecture.md`, Phase 3 API) — read-only for public corpus data, and, since the 2026-11-09 account-backed authoring work, also the account authority behind the client's sign-in and translation-authoring flows (the authoring writes themselves go to the Express API in BibleApp; see §1 and the 2026-11-09 section). This document was created in the 2026-11-07 diagram-maintenance run — the first architecture doc for this repo (created 2026-11-03; HEAD at writing `d915f4ac`, service-worker cache `byot-v17`). **Diagrams §1–§3 were rebuilt on 2026-12-19** following the 2026-12-18 diagram audit (HEAD at rebuild `f6515c1`; service-worker caches `byot-v20` / `byot-api-v3`); the dated sections below remain the historical record and are superseded by §1–§3 where they conflict.

The app has six views — Home (table of contents), Study (build-a-translation sentence), Read, Word (word card), Search, and About. The corpus behind the API is a **77-book / 36,510-verse grid** (the 66-book canon — OT 39 / NT 27, KJV order — plus Tier-1 books 67–74 and Meqabyan 93–95); the Home list renders the book list the API serves, and which of the 77 books the client currently surfaces is **not asserted here** (the 2026-11-11 production verification below observed the app displaying 66 books). Hebrew-track verses are built from the API's word frames; Greek-track (NT) verses from its `greek_words` frames, with Byzantine/SBLGNT variant frames swapped in when the reader's default tradition is not TR. When the API is unreachable the app falls back to a **labeled built-in sample (Genesis 1:1–5 only)** — nothing is invented beyond it — and the footer follows the data state (sample notice only while sample data is on screen; "Connected to the Bible database." when live).

## 1. Context diagram (level 0)

```mermaid
flowchart LR
    E1["Reader (phone or desktop browser)"]
    E2["Vercel static host (production: bibleapp-pwa.vercel.app)"]
    E3["Flask corpus + account service (bible-project, Lampy host)"]
    E4["Express authoring API (BibleApp)"]
    E5["Google Fonts (fonts.googleapis.com)"]
    E6[("bible corpus database (PostgreSQL, Lampy)")]
    E7[("bible_app authoring database (PostgreSQL, Lampy)")]
    E8["Ollama embedding service (nomic-embed-text, Lampy-local)"]
    E9[("Hebrew spelling-variant search database (PostgreSQL + pgvector, read-only)")]
    P0("BibleApp-pwa (BYOT) system")
    E1 -->|"install and navigation requests (HTTPS)"| P0
    E2 -->|"app shell files (index.html, config.js, manifest, sw.js, icons)"| P0
    P0 -->|"app pages and offline-capable shell"| E1
    P0 -->|"public read-only JSON API requests (GET /api/books, /api/chapters, /api/verses, /api/verse, /api/chapter, /api/word, /api/search, /api/search/variants) to the single configured base"| E3
    E3 -->|"JSON verse, word, and search payloads"| P0
    P0 -->|"credentialed GET /api/auth/bootstrap; login / signup / logout POSTs (session cookie, CSRF token, exact-Origin check)"| E3
    P0 -->|"POST /api/auth/token (authenticated session)"| E3
    E3 -->|"five-minute HS256 identity token"| P0
    P0 -->|"Bearer-token translation, choice, and option calls (owner-scoped server-side)"| E4
    E4 -->|"owner's translations, choices, and options"| P0
    E3 -->|"corpus reads; account authority (user_accounts)"| E6
    E4 -->|"owner-scoped authoring reads and writes"| E7
    E3 -->|"query embeddings for passage-meaning and spelling-variant search"| E8
    E3 -->|"read-only variant search (BIBLE_VARIANT_SEARCH_DATABASE_URL, no-store responses)"| E9
    P0 -->|"font stylesheet request (Frank Ruhl Libre, Inter)"| E5
    E5 -->|"font stylesheet"| P0
    P0 -->|"rendered Study, Read, Word, Search, and About views"| E1
```

The static host is inside the delivery path only: it serves the shell once (and on updates); after the service worker registers, repeat visits are served from the shell cache. In production that host is **Vercel** (`https://bibleapp-pwa.vercel.app/`); the app itself is host-agnostic and any static host can serve the folder. The system boundary is the app as delivered to the browser (page + service worker + browser storage); all three backend services and their databases are outside it. The online workflow spans **three independently configured service bases** (see the 2026-11-09 section): the Flask service (corpus reads **and** the account authority) at `BIBLEAPP_API_BASE` / `BIBLEAPP_AUTH_BASE`, and the Express authoring API at `BIBLEAPP_AUTHORING_API_BASE`. The client calls **exactly one** configured corpus base from `config.js` (`window.BIBLEAPP_API_BASE`, default `/bible`; production sets it to the Lampy Funnel `/bible` URL) — the multi-base probing an earlier version of this diagram showed was removed on 2026-11-08. Search is two separate systems behind the Flask service: passage meaning via `/api/search` (query embedded by the local Ollama `nomic-embed-text` model against 31,102 YLT verse embeddings) and Hebrew spelling via `/api/search/variants` (528,565 spelling-variant embeddings in a separate PostgreSQL/pgvector database, read-only). The only other third-party runtime fetch is the Google Fonts stylesheet linked in the page head (Frank Ruhl Libre for headings, Inter for body). *Naming note:* `config.js` and the 2026-11-11 production section name the Funnel host `laptop.taila7a335.ts.net:8443`, while the Bible platform SAD names the Lampy tailnet node `lampy`; that inconsistency is carried unresolved — this diagram follows this repo's own configuration.

## 2. Level-1 data flow diagram

```mermaid
flowchart LR
    E1["Reader (phone or desktop browser)"]
    E2["Static file host (Vercel in production)"]
    E3["Flask corpus + account service (Lampy host, single configured base)"]
    E4["Express authoring API (BibleApp)"]
    P1("1.0 Register service worker and cache app shell")
    P2("2.0 Fetch JSON payloads from the configured core API base")
    P3("3.0 Render Home table of contents")
    P4("4.0 Build Study sentence from word frames")
    P5("5.0 Render Read view")
    P6("6.0 Render word card")
    P7("7.0 Search the corpus")
    P8("8.0 Fall back to built-in sample")
    P9("9.0 Authenticate with the Flask account service")
    P10("10.0 Author translations via the Express authoring API")
    D1[("D1 App shell cache (byot-v20)")]
    D2[("D2 API response cache (byot-api-v3)")]
    D3[("D3 Rendering choices (localStorage byotChoices)")]
    D4[("D4 Variant defaults and per-word overrides (localStorage byotVariantDefaults, byotVariantWords)")]
    D5[("D5 Base-text toggle (localStorage byotBase)")]
    D6[("D6 Pending search query (sessionStorage byotPendingQuery)")]
    D7[("D7 In-memory API memo and Study verse cache")]
    D8[("D8 Built-in sample corpus (Genesis 1:1-5, inside index.html)")]
    D9[("D9 In-memory identity token (five-minute HS256, never persisted)")]
    E1 -->|"first visit and update requests"| P1
    E2 -->|"shell files"| P1
    P1 -->|"shell files cached"| D1
    D1 -->|"shell files served offline"| P3
    E1 -->|"book, chapter, verse, word, and search requests"| P2
    P2 -->|"GET requests to the single configured API base"| E3
    E3 -->|"JSON payloads"| P2
    P2 -->|"successful JSON responses cached (stale-while-revalidate)"| D2
    D2 -->|"cached JSON responses offline"| P2
    P2 -->|"successful responses memoized"| D7
    D7 -->|"memoized payloads"| P4
    P4 -->|"verses shown in Study cached by verse number"| D7
    P2 -->|"unreachable or non-JSON response"| P8
    P8 -->|"sample books, verses, and words"| D8
    D8 -->|"labeled sample payloads"| P4
    P2 -->|"book list payload"| P3
    P3 -->|"table of contents (book list served by the corpus API, split by testament)"| E1
    P2 -->|"verse payload (word frames, variant frames, witnesses)"| P4
    D3 -->|"per-word rendering choices"| P4
    D4 -->|"default tradition per testament and per-word tradition overrides"| P4
    D5 -->|"base text preference per view (KJV or Young's)"| P4
    P4 -->|"Study sentence with reader substitutions"| E1
    E1 -->|"rendering choice selections"| P4
    P4 -->|"updated rendering choices"| D3
    P4 -->|"updated variant defaults and overrides"| D4
    P4 -->|"updated base-text preference"| D5
    P2 -->|"chapter payload (verse frames in English order)"| P5
    D3 -->|"per-word rendering choices"| P5
    D5 -->|"base text preference per view"| P5
    P5 -->|"Read pages with word links"| E1
    P2 -->|"word payload (lemma, gloss, renderings, context)"| P6
    P6 -->|"word card with verse-context navigation"| E1
    E1 -->|"search query"| P7
    P7 -->|"pending query hand-off"| D6
    D6 -->|"pending query"| P7
    P7 -->|"search requests, passage meaning and Hebrew spelling variants (via 2.0)"| P2
    P2 -->|"search result payloads"| P7
    P7 -->|"search results"| E1
    E1 -->|"login, signup, and logout actions"| P9
    P9 -->|"credentialed GET /api/auth/bootstrap; login / signup / logout POSTs (session cookie, CSRF token, exact-Origin check)"| E3
    E3 -->|"session cookie and CSRF state"| P9
    P9 -->|"POST /api/auth/token (authenticated session)"| E3
    E3 -->|"five-minute HS256 identity token"| P9
    P9 -->|"identity token held in memory only"| D9
    D9 -->|"Bearer token"| P10
    E1 -->|"translation, choice, and option edits"| P10
    P10 -->|"Bearer-token translation / choice / option calls (owner-scoped server-side)"| E4
    E4 -->|"owner's translations, choices, and options"| P10
    P10 -->|"server-backed renderings applied"| P4
```

Process grounding (all in `index.html` unless noted): 1.0 registers `sw.js` on window load; the worker precaches the shell (`./`, `index.html`, `config.js`, `manifest.webmanifest`, four icons) cache-first under `byot-v20`, deletes non-keep caches on activate, and claims clients. 2.0 is the `apiGet` layer: it calls **exactly one** configured base — `window.BIBLEAPP_API_BASE` from `config.js` (default `/bible`; production sets the Lampy Funnel `/bible` URL — see the 2026-11-11 production section). The earlier `API_BASES` multi-base probe list (Funnel, tailnet, same-host, session-sticky) was **removed** in the 2026-11-08 portability change; the client does not silently reach back to Lampy. 8 s timeout per request (45 s for `/api/search/variants`); only successful results are memoized; after a failure the same path is not retried for 30 s (`API_COOLDOWN_MS`). Response classification: non-JSON (including an HTML 404 from a plain static server) = unreachable; JSON `{"error":"not found"}` with HTTP 404 = authoritative not-found, **no sample fallback**. Public API GETs are also cached by the service worker under `byot-api-v3` (stale-while-revalidate, successful JSON only; 503 when offline with no cache); Flask auth/session routes, Express authoring routes, requests carrying an Authorization header, `/api/word-options`, and `/api/search/variants` bypass that cache. 9.0 is the account flow against the Flask service at `BIBLEAPP_AUTH_BASE`: credentialed no-store `GET /api/auth/bootstrap` for the pre-auth CSRF token, then JSON login/signup/logout POSTs carrying the session cookie, `X-CSRF-Token`, and an exact-Origin check; `POST /api/auth/token` exchanges the session for a five-minute HS256 identity token held only in JavaScript memory (D9). 10.0 calls the Express authoring API at `BIBLEAPP_AUTHORING_API_BASE` with that Bearer token; Express verifies issuer/audience/signature/expiry and owner-scopes translation, choice, and option reads and writes server-side — the browser never submits an owner ID. 4.0 builds the Study sentence in English order from the verse's actual Young's text with the reader's choices substituted at each word's own phrase (KJV base = `kjv_sentence` anchor spans); under a non-TR default tradition the frames are that tradition's own (`greek_words_variants` byz/sbl arrays, with that tradition's bridge KJV/computed-Young's phrases). Choice semantics (`effective()`): a stored choice is `kjv`, `youngs`, or custom text; the default mode is KJV in Read and Young's in Study. 8.0 serves only the Genesis 1:1–5 sample, always labeled.

## 3. Entity–relationship diagram (browser-side data)

The app owns no server data. Its persistent data is browser storage: two service-worker caches and four Web Storage keys. Payload entities are the API's shapes as consumed (see bible-project's ERD for the server schema); only the fields this app reads are shown.

```mermaid
erDiagram
    RENDERING_CHOICE {
        string strongs PK "word key (H or G number)"
        string mode "kjv, youngs, or custom"
        string text "custom rendering text, custom mode only"
    }
    VARIANT_DEFAULT {
        string testament PK "OT or NT"
        string tradition "MT/SP/DSS set (OT) or tr/byz/sbl (NT)"
    }
    VARIANT_WORD_OVERRIDE {
        string word_key PK "per-word key"
        string tradition "tradition chosen for this word"
    }
    BASE_PREFERENCE {
        string view PK "study or read"
        string base "kjv or youngs"
    }
    PENDING_QUERY {
        string query "search text handed across views"
    }
    IDENTITY_TOKEN {
        string token "five-minute HS256 identity token, held in JavaScript memory only, never persisted"
    }
    SHELL_FILE {
        string path PK "index.html, manifest.webmanifest, icons"
        string cache_name FK "byot-v20"
    }
    CACHED_API_RESPONSE {
        string url PK "API path requested"
        string cache_name FK "byot-api-v3"
        string json "successful JSON response body"
    }
    VERSE_PAYLOAD {
        int book_id FK
        int chapter
        int verse
        string testament "OT or NT"
    }
    WORD_FRAME {
        string strongs FK "links payload words to stored choices"
        string kjv "KJV phrase for the word"
        string ylt "computed Young's phrase for the word"
        string gloss "lemma gloss"
    }
    VARIANT_DEFAULT ||--o{ VARIANT_WORD_OVERRIDE : "overridden per word by"
    VERSE_PAYLOAD ||--o{ WORD_FRAME : "contains"
    WORD_FRAME o|--o| RENDERING_CHOICE : "rendered by"
    CACHED_API_RESPONSE o|--o{ VERSE_PAYLOAD : "carries"
```

Notes on the ERD: Web Storage keys are JSON objects, not tables — `byotChoices` maps a word's Strong's key to its choice (`mode` + optional custom `text`), `byotVariantDefaults` maps testament → tradition, `byotVariantWords` maps a per-word key → tradition, `byotBase` maps view → base text; `byotPendingQuery` (sessionStorage) is a single transient value, drawn as an entity for completeness. The storage keys share no storage-level foreign keys — the relationships above are the app's own logical links (a choice applies to a word frame by its Strong's key; an override refines a default). `SHELL_FILE` and `PENDING_QUERY` stand unconnected because nothing in storage references them by key. `IDENTITY_TOKEN` likewise stands unconnected: it is never written to storage at all — it lives only in page memory between the `POST /api/auth/token` exchange and its use as a Bearer token. Cache names are versioned (`byot-v20`, `byot-api-v3` at HEAD) and old caches are deleted on worker activation. Account and authoring data (the reader's translations, choices, and options) is **server-side** — it lives in the `bible_app` authoring database behind the Express authoring API (see §1) and is outside this browser-side ERD; the only client-side trace of it is the in-memory identity token above.

## Grounding notes

- OBSERVED (README.md): one static page (`index.html` — "the whole app (data, routes, styles, script)"), installable PWA for iPhone/Android, no build step, any static host incl. subpath; HTTPS or localhost required for install/offline; viewed verses are kept in the phone's cache and reopen offline; rendering choices are saved on the phone (localStorage). README's file list names `manifest.webmanifest` and `sw.js` (its cache names there — `byot-v2` / `byot-api-v2` — are stale against the code at HEAD; see the sw.js bullet).
- OBSERVED (README.md, "Live data"): the app reads the Bible database only through the read-only GET JSON API on the same host as the app, base path constant `API_BASE` default `/bible`; endpoints used: `/api/books`, `/api/chapters/<book>`, `/api/verses/<book>/<chapter>`, `/api/verse/<book>/<chapter>/<verse>`, `/api/chapter/<book>/<chapter>`, `/api/word/<Strong's>`, `/api/search?q=<text>`; fallback rules as drawn in 2.0/8.0 (sample is Genesis 1:1–5 only; JSON 404 = not found, no sample; successes kept in memory; 30 s retry cooldown). The README's single-base description was briefly superseded by an `API_BASES` probe list (three bases, session-sticky) and is current again in substance since the 2026-11-08 portability change: one configured base from `config.js` (see §1/§2).
- OBSERVED (`index.html` at HEAD `d915f4ac`): the `API_BASES` array and probe/sticky/timeout/cooldown/memo rules quoted in the process grounding; the six view functions (`viewHome`, `viewStudy`, `viewRead`, `viewWord`, `viewSearch`, `viewAbout`); the choice store (`byotChoices`; `effective()` defaults: Read → KJV, Study → Young's; custom mode returns the stored text); variant stores (`byotVariantDefaults`, `byotVariantWords`); base toggle store (`byotBase`, sticky per view); search hand-off (`byotPendingQuery`, sessionStorage); service-worker registration of `sw.js` on load; the sample fallback block ("SAMPLE FALLBACK (Genesis 1:1–5 only)"); OT traditions named in code (Masoretic base, Samaritan Pentateuch witness "SP", DSS); NT variant frames consumed from `greek_words_variants` with per-tradition bridge phrases and "verse not present in this tradition" notes; footer text following the data state; the Google Fonts stylesheet link in the page head (Frank Ruhl Libre 400/500/700, Inter 400/500/600); the in-memory `verseCache` Map keyed `"v<n>"` holding verses shown in Study.
- OBSERVED (`sw.js` at HEAD): shell cache `CACHE = "byot-v20"`, API cache `API_CACHE = "byot-api-v3"`, `KEEP = [CACHE, API_CACHE]`; shell precache list (`./`, `index.html`, `manifest.webmanifest`, `icon-180.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`); API paths (pathname containing `/api/`) get stale-while-revalidate with only successful JSON cached and a plain-text 503 when offline with no cache; shell URLs cache-first; everything else network-first with cache fallback (successful and opaque responses kept).
- OBSERVED (`manifest.webmanifest` at HEAD): name "Build Your Own Translation", short_name "BYOT", `start_url`/`scope`/`id` relative (`.` / `./`), display `standalone`, orientation `portrait`, theme `#2B2118`, background `#FFFCF0`, four icons (192/512 any, 512 maskable, 180).
- OBSERVED (commit history, 2026-11-03/04/07): repo created 2026-11-03 from the round-4 prototype (492eab6b) with manifest/icons/SW byot-v1; live API client + sample fallback (8d8bf974); dual-base probe (e7b62455 — the third, same-host base is in the HEAD code); NT client with 66-book canon and G-number cards (222c9dda, 35b979a6); default-variant dropdowns sticky per testament + per-word overrides (b16f0e30); Study sentence rebuilt in English order and KJV/Young's base toggle sticky per view (3ea56403, 7e90d722); word-page Renderings panel from the API's corpus-wide phrase lists (97c55fe2); About tab with repo and license roll (bf5075b3); variant traditions speaking with their own bridge phrases (d915f4ac, 2026-11-07, HEAD).
- INFERRED: the DFD process boundaries group the single file's functions by view/feature; the repo has no module boundaries to observe. `VERSE_PAYLOAD` / `WORD_FRAME` attribute lists show only the fields the client code reads by name; the authoritative payload schema is bible-project's.


## 2026-11-08 portability change: deployment-configured API base

The client now loads `config.js` before its inline application code. That file sets `window.BIBLEAPP_API_BASE`; the default is the same-origin `/bible` path to preserve the existing Lampy-hosted deployment. A separate host can configure an HTTPS API origin/path without editing the application code.

The client now calls exactly one configured API base. The hard-coded Lampy Funnel and tailnet URLs and the session-sticky fallback probe have been removed. If the configured API is unavailable, the existing labeled sample/offline behavior remains; the client does not silently reach back to Lampy.

The service worker shell cache is now `byot-v17` and includes `config.js`. It fetches `config.js` network-first, updating the cached configuration when online and using the last cached configuration offline. This allows API-origin changes to take effect without pinning installed clients to an old config file. No secrets belong in `config.js`.

This is a client-side portability prerequisite only. It does not move the Flask API, corpus database, lexical data, or embedding runtime off Lampy. Cross-origin deployment still requires a deliberately configured API CORS policy and an available core API at the configured address.


## Current architecture — 2026-11-09 account-backed authoring

This section is the current architecture snapshot. Where earlier diagrams or grounding notes describe a localStorage-only client, a single API, hard-coded API probes, or older cache names, this section supersedes them.

The PWA remains a static client with no application server of its own, but the complete online workflow now spans three independently configurable service bases:

- **Corpus and account service:** Flask in `bible-project`. It serves public read-only Bible/corpus data, the existing Flask `user_accounts` login authority, JSON auth endpoints, and the non-cacheable word-ID phrase-order endpoint.
- **Authoring service:** Express in `BibleApp`. It verifies short-lived Flask-issued identity tokens and enforces translation ownership for metadata, choices, Other options, and lemma defaults.
- **Static client:** `BibleApp-pwa`. It hosts the app shell and service worker and calls each backend using a separate configured base URL.

```mermaid
flowchart LR
  U["Reader / installed PWA"]
  S["Static host"]
  F["Flask: corpus + existing accounts"]
  E["Express: private authoring API"]
  DB1[("bible corpus")]
  DB2[("bible_app authoring")]
  U -->|"index.html, config.js, sw.js"| S
  S --> U
  U -->|"public GET corpus data"| F
  F --> DB1
  U -->|"credentialed bootstrap / login / signup / logout + CSRF"| F
  F -->|"session cookie; five-minute signed identity token"| U
  U -->|"Bearer token: translations / choices / options"| E
  E -->|"verify issuer, audience, signature, expiry, account subject"| E
  E --> DB2
```

### Authentication and authoring flow

1. The PWA obtains a pre-authentication CSRF token from Flask `GET /api/auth/bootstrap` using credentialed, no-store requests.
2. Login/signup/logout are JSON POSTs to Flask with the session cookie, exact allowed Origin, and `X-CSRF-Token`. The existing Flask account table and Werkzeug hashes remain authoritative. Successful account-state transitions rotate the session and CSRF token.
3. The PWA exchanges the authenticated Flask session for a five-minute HS256 token through `POST /api/auth/token`. The token is held only in JavaScript memory; passwords, CSRF tokens, and bearer tokens are not persisted in Web Storage.
4. Express verifies the token and uses only its verified account subject as the owner. The browser does not submit an owner ID.
5. Translation reads and writes are owner-scoped. Built-in KJV (ID 1) and Young's (ID 2) are public/read-only. New translations receive the authenticated owner server-side.
6. The PWA loads explicit Hebrew word-choice bytes and forward-only lemma defaults. It reconstructs the legacy option order from live Flask phrase data: current occurrence phrase first, then remaining KJV phrases, Young's phrases, and translation-specific Other options.
7. The PWA applies server-backed Hebrew renderings in Study and Read. Existing browser-local choices are preserved and are not automatically imported. Greek authoring is not yet supported.

### Cache and offline boundaries

- Shell cache is `byot-v20`; public API cache is `byot-api-v3`.
- Flask auth/session routes, Express `/api/bible/*` routes, requests carrying an Authorization header, Flask `/api/word-options`, and Flask `/api/search/variants` bypass shared service-worker API caching.
- The word-options response is `Cache-Control: no-store`. This is correctness-critical: the stored choice byte is an index into the ordered phrase options, so stale cached phrase data could map a selection to a different rendering.
- Public read-only corpus data retains the existing offline/cache behavior. Account login, translation synchronization, and private authoring require connectivity.
- The PWA does not silently fall back to Lampy when a separately configured corpus API is unavailable.

### Deployment boundaries and outstanding work

The three origins are configured independently through `BIBLEAPP_API_BASE`, `BIBLEAPP_AUTH_BASE`, and `BIBLEAPP_AUTHORING_API_BASE` in `config.js`. Cross-origin Flask auth requires the exact frontend origin in `BIBLEAPP_ALLOWED_ORIGINS`; cross-site cookies require Secure + SameSite=None and may still be affected by browser third-party-cookie restrictions. Flask and Express must share a dedicated server-side `BIBLEAPP_IDENTITY_TOKEN_SECRET`; it is separate from the Flask session secret and sandbox token.

This implementation is staged in draft PRs and has not been activated on Lampy. Production secret provisioning, service restarts, and database changes remain separate authorized deployment steps. Before production, complete browser end-to-end tests against configured staging services, cross-user ownership tests, logout/token-expiry checks, and an explicit strategy for migrating existing localStorage choices. Persistent login throttling, account recovery/email verification, immediate bearer-token revocation, and Greek word-choice persistence remain open.

## Search augmentation — 2026-11-09

The Search view now exposes two deliberately separate search modes:

- **Passage meaning:** the existing Flask `GET /api/search?q=...` route embeds the query with local Ollama `nomic-embed-text` and searches 31,102 YLT verse embeddings in `bible.ylt_verses_embedding_store`. This path is unchanged.
- **Hebrew spelling:** the new Flask `GET /api/search/variants?q=...` route searches 528,565 reconstructed spelling-variant embeddings, keyed by `(word_id, variant_seq)`. The embedding metadata records `nomic-embed-text:latest`, 768 dimensions, and `variant_kind='spelling'` scope.

The recovered SQLite embedding set was checked against the staging corpus: 528,565 source spelling keys and 528,565 embedding keys, with no missing or extra keys. Each source blob is 3,072 bytes (768 float32 values). The recorded input is `letters`, falling back to `unpointed` and `variant_text`; 14 empty-field paseq rows were topped up from the corresponding pointed word form. These fallback rows do not currently qualify as normalized exact matches; they remain in the vector corpus and may be surfaced by semantic-neighbor retrieval. This is a reconstructed dataset, not a claim that the lost original run was reproduced bit-for-bit.

The variant index is installed in a separate staging search database and queried read-only by Flask through the server-side `BIBLE_VARIANT_SEARCH_DATABASE_URL`. It uses pgvector cosine distance with an IVFFlat index. Exact spelling matches are returned before vector-nearest spellings. Hebrew combining marks are stripped from query input to align it with the unpointed indexed strings. The endpoint rejects non-Hebrew queries and returns `Cache-Control: no-store` on success and error responses. Exact SQL matches are evaluated before Ollama, so exact results remain available during an embedding-service outage; the response marks missing semantic expansion with `X-Hebrew-Semantic-Search: unavailable`. The PWA allows 45 seconds for this endpoint's cold-start latency while retaining the existing 8-second timeout for other API calls.

The two indexes answer different questions. Verse embeddings retrieve passages by meaning; spelling-variant embeddings retrieve Hebrew word forms by model proximity. A high vector similarity is not proof of lexical identity, shared morphology, or textual equivalence. Search results preserve the underlying variant source and witness metadata so users can inspect the evidence.

This work is staged only. Production Flask configuration, production database/index creation, and production deployment remain separate steps. The existing verse search route and verse index are not replaced or migrated.


## Current production deployment — 2026-11-11

This dated deployment snapshot supersedes older statements above that describe the same-origin `/bible` path as the current default, describe the three-service authoring flow as only staged, or show the older API-base probe list as active behavior. The earlier diagrams and grounding notes are retained as historical design/implementation context; verify current code before using those older operational details.

### Production client and corpus API

- The static PWA is deployed at https://bibleapp-pwa.vercel.app/.
- The current `main` configuration sets `window.BIBLEAPP_API_BASE` to `https://laptop.taila7a335.ts.net:8443/bible`, while preserving the `window.BIBLEAPP_API_BASE || ...` deployment override.
- `window.BIBLEAPP_AUTH_BASE` continues to derive from the configured corpus API base unless explicitly overridden.
- `window.BIBLEAPP_AUTHORING_API_BASE` remains `/api`; this is a separate authoring-service deployment/routing concern and is not made functional by the corpus API-base change.
- A same-origin Lampy deployment must explicitly override the corpus base to `/bible` before `config.js` loads.
- The production configuration change was merged by PR #6. Merge commit: `9b9cfa2a5708053ca845aae681235a41dcfb7fee`.

### Verification evidence and caveats

The PWA Node test suite after the production API-base change reported 25 passed, 0 failed, and 1 TODO (D11 at that point). A fresh browser session against the Vercel production app, with service-worker bypass and public DNS resolution for the Funnel hostname, loaded the live corpus successfully: book, chapter, and verse requests returned HTTP 200 and the app displayed all 66 books. The D11 footer assertion was subsequently fixed in PR #7; consult that PR and current test results for its post-fix status.

**Tailscale DNS caveat:** on a browser device connected to Tailscale, the Funnel hostname may resolve through tailnet DNS to a `100.x` address. Chrome can then classify the request as local-network access and block it unless the browser grants the relevant permission. The successful browser verification used a public DNS resolver override. Do not interpret that test as proof that every Tailscale-connected browser profile will permit the request without a permission/DNS adjustment.

**Separate authoring/auth follow-ups:** the core corpus read path and the account/authoring paths are distinct. A probe of `/bible/api/auth/bootstrap` returned HTTP 404 during the deployment check; investigate the deployed Flask auth route and mount separately before claiming account sign-in is production-ready. The authoring API default `/api` likewise remains a separate deployment dependency. Neither issue changes the verified core corpus read result.

### Current ownership boundaries

This PWA repository owns the static client, runtime configuration, service worker, and browser-side tests/documentation. Flask corpus/auth deployment, Express authoring deployment, secrets, database configuration, Tailscale Serve/Funnel routing, and production schema/data changes belong to their respective backend/operations workstreams. Do not infer that a frontend merge deployed or changed those services.
