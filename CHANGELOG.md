# Changelog

## v0.8.18 - 2026-12-20

### Security updates

- Build the Docker image on Debian `trixie-20261218-slim`, which ships shadow
  1:4.17.5-0+deb13u1 (DSA-6714-1) and fixes CVE-2026-150246 (HIGH) in `login.defs` and
  `passwd`: a local attacker who controls an argument a privileged process passes to
  `usermod` could overwrite the system password file. WhisperLogs never runs the
  account management tools, but the vulnerable packages were in the image.

The new Debian base is less than three days old. It ships ahead of the usual wait
because the advisory is rated High.

### Dependency updates

- Upgrade Phoenix to 1.8.19, which rejects `.` and `..` as whole path parameters in
  verified routes and ships the phoenix.js fixes 1.8.18 listed but left out.
- Upgrade Phoenix LiveView to 1.2.18, which fixes a component being destroyed although
  the server re-rendered it while it was being removed.
- Run the daily vulnerability scan with Grype 0.124.0.
- Build the standalone binaries' assets with Node.js 26.15.1.

### Known issues

- The standalone binaries stay on Erlang/OTP 29.1 because Burrito still publishes no
  prebuilt runtime for 29.1.3 or 29.2. They remain exposed to the OTP advisories fixed
  in v0.8.16 when the syslog TLS listener is enabled. Run the Docker image for syslog
  over TLS, or allow only trusted senders to reach the TLS syslog port.

### Upgrade notes

- No database migration, configuration change, or manual maintenance is required.

## v0.8.17 - 2026-12-16

### Security updates

- Upgrade Phoenix to 1.8.18, which fixes CVE-2026-121807 (HIGH): one large long-poll
  request or WebSocket frame on the LiveView socket, sent without signing in, could
  raise server memory by hundreds of megabytes.
- Upgrade Phoenix LiveView to 1.2.17, which fixes CVE-2026-134907 (HIGH) in file upload
  registration, CVE-2026-147458 (MEDIUM), where a join that swapped its session and
  static tokens skipped the `live_session` `on_mount` hooks, CVE-2026-144442 (MEDIUM) in
  `dynamic_tag/1`, and CVE-2026-144882 (LOW). WhisperLogs has no file uploads and does
  not use `dynamic_tag/1`.
- Upgrade Mint to 1.12.1 and HPAX to 1.1.1 for the HTTP client behind alert webhooks,
  Pushover, and S3 exports. Mint fixes CVE-2026-144982 (CRITICAL), a hostname check
  skipped when the trust store holds a server's own certificate, CVE-2026-140329 (HIGH),
  and four MEDIUM advisories in which a malicious server could exhaust client memory or
  CPU. WhisperLogs uses the system trust store and HTTP/1, so neither the Critical nor the
  High advisory applied by default. HPAX fixes three MEDIUM advisories.
- Upgrade Postgrex to 0.23.1, which fixes CVE-2026-151446 (HIGH): with
  `channel_binding: :require`, a server could skip proving that it knows the password.
  Postgrex 0.23.0 is retired for this reason. WhisperLogs does not set that option.
- Upgrade Swoosh to 1.31.1, which rejects line breaks and control characters in email
  addresses, headers, and subjects instead of allowing SMTP command and header injection
  (GHSA-qvfg-97fv-4gh6).
- Upgrade Plug to 1.20.6, which limits query parameters, JSON decoding memory, and
  multipart headers (CVE-2026-130409, CVE-2026-135639), and Decimal to 3.2.1, which fixes
  CVE-2026-137152 (MEDIUM).

Phoenix LiveView 1.2.17, Mint 1.12.1, and Postgrex 0.23.1 are less than three days old.
They ship ahead of the usual wait because their advisories are rated High or Critical.

### Dependency updates

- Upgrade Bandit to 1.16.0, which compresses responses at zlib level 4 by default (about
  30% less CPU for slightly larger bodies) and keeps one-off HTTP/2 response headers out
  of the HPACK table, phoenix_ecto to 4.7.1, and WebSock to 0.5.4.
- Build assets with Tailwind CSS 4.3.5.
- Run the daily vulnerability scan with Grype 0.122.1.

### Known issues

- The standalone binaries stay on Erlang/OTP 29.1 because Burrito still publishes no
  prebuilt runtime for 29.1.3 or 29.2. They remain exposed to the OTP advisories fixed
  in v0.8.16 when the syslog TLS listener is enabled. Run the Docker image for syslog
  over TLS, or allow only trusted senders to reach the TLS syslog port.
- Phoenix 1.8.19 and Phoenix LiveView 1.2.18 are not included: they are less than three
  days old and fix no High or Critical advisory.

### Upgrade notes

- No database migration, configuration change, or manual maintenance is required.

## v0.8.16 - 2026-12-09

### Security updates

- Build the Docker image on Erlang/OTP 29.2, which fixes CVE-2026-129343 (CRITICAL) and
  CVE-2026-123639 (HIGH) in the TLS stack. The syslog TLS listener requires client
  certificates, so it was exposed to both: an unauthenticated peer could keep a
  scheduler busy for minutes with an unordered certificate chain, and a subordinate CA
  in the client CA bundle could issue client certificates for names its name
  constraints exclude.
- Build the standalone binaries' assets with Node.js 26.15.0, a Node.js security release
  with four HIGH fixes. Node.js is used only at build time and does not ship in the
  binaries.

OTP 29.2 and Node.js 26.15.0 are less than three days old. They ship ahead of the usual
wait because their advisories are rated High or Critical.

### Dependency updates

- Upgrade Ecto and Ecto SQL to 3.15.0, Postgrex to 0.23.0, ecto_sqlite3 to 0.27.0 with
  exqlite 0.44.0 (SQLite 3.55.0), bcrypt_elixir to 4.0.0, which no longer depends on
  Comeonin, date_time_parser to 1.5.0, and Swoosh to 1.31.0.
- Ecto 3.15 counts string lengths in codepoints by default. The password length rule
  keeps counting characters as people see them, so passwords that were accepted before
  still are.
- date_time_parser 1.5.0 fixes how search time filters read "p.m." and two-digit years
  that start with 0, and reads the `CET`, `EET`, and `WET` abbreviations as
  `Europe/Brussels`, `Europe/Athens`, and `Europe/Lisbon`.

### Known issues

- The standalone binaries stay on Erlang/OTP 29.1 because Burrito publishes no newer
  prebuilt runtime, so they remain exposed to both OTP advisories above when the syslog
  TLS listener is enabled. Run the Docker image for syslog over TLS, or allow only
  trusted senders to reach the TLS syslog port.
- Phoenix LiveView 1.2.16, which fixes CVE-2026-144442 (MEDIUM), is not included: it was
  released today and waits the usual three days. The advisory covers
  `Phoenix.Component.dynamic_tag/1`, which WhisperLogs does not use, so it is not exposed.

### Upgrade notes

- No database migration, configuration change, or manual maintenance is required.

## v0.8.15 - 2026-11-24

### Standalone binaries

- Publish the standalone binaries that v0.8.14 is missing, with all of its security
  updates. Its build stopped before compiling because GitHub's `ubuntu-latest` runner
  moved to Ubuntu 26, which the BEAM setup step does not recognize, so binary builds run
  on Ubuntu 24.04 again.
- Build the standalone binaries' assets with Node.js 26.13.1, a Node.js security release.
  Node.js is used only at build time and does not ship in the binaries.

### Known issue

- The standalone binaries stay on Erlang/OTP 29.1 because Burrito publishes no newer
  prebuilt runtime. They are not exposed to the OTP advisories fixed in the v0.8.14
  Docker image: WhisperLogs decodes no untrusted Erlang terms and runs neither inets
  `httpd` nor SNMP.

### Upgrade notes

- The Docker image is unchanged from v0.8.14 apart from its version number.
- No database migration, configuration change, or manual maintenance is required.

## v0.8.14 - 2026-11-24

### Security updates

- Build the Docker image on Erlang/OTP 29.1.3, which fixes CVE-2026-116293 (HIGH), a VM
  abort in `binary_to_term`, CVE-2026-116382 (HIGH) in the inets `httpd` ESI handler, and
  CVE-2026-116225 (HIGH) in the SNMP decoder. WhisperLogs decodes no untrusted Erlang
  terms and runs neither inets `httpd` nor SNMP, so it was not exposed.
- Rebuild the Docker image on Debian trixie-20261123, which fixes CVE-2026-19499 (HIGH)
  and CVE-2026-5435 (HIGH) in glibc and CVE-2026-85091 (HIGH) in zlib.
- Upgrade db_connection to 2.10.3 for CVE-2026-133555 (HIGH), code execution through a
  forged `DBConnection.Stream` struct. It needs an application that decodes untrusted
  Erlang terms, which WhisperLogs does not do.
- Upgrade Phoenix to 1.8.17, which fixes CVE-2026-129344 (HIGH) and CVE-2026-128361
  (HIGH). WhisperLogs makes no binary broadcasts and does not use Presence, so it was not
  exposed.
- Upgrade Phoenix LiveView to 1.2.15, which fixes CVE-2026-126334 (MEDIUM): a hand-crafted
  WebSocket join without a URL skipped the `live_session` `on_mount` hooks, including
  the one that requires a signed-in user.
- Upgrade Plug to 1.20.4, which fixes CVE-2026-120287 (MEDIUM) in multipart length
  accounting, and Bandit to 1.15.0, which fixes GHSA-j9wq-h5xx-5qx5 (MEDIUM), costly
  logging of HTTP/2 trailers.

The OTP, Debian, and db_connection releases are less than three days old. They ship
ahead of the usual wait because their advisories are rated High.

### Dependency updates

- Upgrade Swoosh to 1.30.0 and Finch to 0.25.0.

### Known issue

- The standalone binaries stay on Erlang/OTP 29.1 because Burrito publishes no newer
  prebuilt runtime. They are not exposed to the OTP advisories above for the same
  reasons as the Docker image.

### Upgrade notes

- No database migration, configuration change, or manual maintenance is required.

## v0.8.13 - 2026-11-05

### Security updates

- Rebuild the Docker image on Debian trixie-20261104, which ships apt 3.0.4 and fixes
  CVE-2026-109518 (HIGH) in `apt` and `libapt-pkg7.0`.

### Upgrade notes

- No database migration, configuration change, or manual maintenance is required.

## v0.8.12 - 2026-11-04

### Security updates

- Upgrade Ecto to 3.14.3, which fixes CVE-2026-118391 (HIGH): queries with interpolated
  JSON paths, `splice/1`, or `constant/1` filled the query cache without limit.
  WhisperLogs does not use those constructs, so it was not exposed; the release ships
  ahead of the usual three-day wait because the advisory is rated High.
- Upgrade Phoenix.HTML to 4.4.0, which fixes CVE-2026-117645 (MEDIUM), the attribute
  injection noted as a known issue in v0.8.11.

### Upgrade notes

- No database migration, configuration change, or manual maintenance is required.

## v0.8.11 - 2026-11-01

### Dependency and base image updates

- Upgrade Bandit to 1.14.1, fixing the advisories reported against 1.13.1, including
  chunked-body and HTTP/2 memory use, request smuggling through chunk extensions, and
  quadratic parsing of `Content-Length`.
- Upgrade the Docker build and standalone binaries to Elixir 1.20.5, which fixes
  CVE-2026-109821, CVE-2026-115274, and CVE-2026-97209, and the Docker images to the
  Debian trixie 20261027 base.
- Upgrade Phoenix to 1.8.16, Phoenix LiveView to 1.2.13, ecto_sqlite3 to 0.26.0,
  Exqlite to 0.43.0, which bundles SQLite 3.54.1, Swoosh to 1.29.3, and esbuild to 0.10.1.
- A live tail filter regex that reaches the regex engine's match limit on a long log
  value counts as no match. Elixir 1.20.5 raises in that case, which would have crashed
  the log viewer.

### Known issue

- Phoenix.HTML stays at 4.3.0, affected by CVE-2026-117645 (MEDIUM), because 4.4.0 was
  published less than three days ago. WhisperLogs does not build attribute names from
  user input.

### Upgrade notes

- No database migration, configuration change, or manual maintenance is required.

## v0.8.10 - 2026-11-01

### Bad input no longer causes server errors

- `POST /api/v1/logs` accepts valid timestamps at any fractional precision and stores them
  in UTC with microseconds. Before, any timestamp without exactly six or more fractional
  digits, including one with no fraction at all, returned a 500. One such event failed its
  whole batch, so a client retrying that batch stayed stuck. RFC 5424 syslog messages hit
  the same error and were dropped.
- RFC 3339 forms that were wrongly refused are accepted: a lowercase `t` or `z`, and leap
  seconds, which are stored as the last microsecond of 23:59:59 UTC.
- These now return a 4xx instead of a 500: timestamps outside the storable range
  (`out_of_range`), NUL characters on PostgreSQL (`contains_nul`), multipart uploads in
  place of log fields, and API keys holding bytes the database refuses.
- Malformed request bodies return a 400 that says what is wrong, and clients that accept
  any content type receive it as JSON.
- MCP `search_logs` reports these as tool errors instead of failing the request: regexes
  the database cannot compile, NUL characters, out-of-range `timestamp:`, `since`, and
  `until` values, and queries with more than 500 terms. Non-object `_meta` returns a 400.
- SQLite search no longer fails on numeric filters beyond the range of a double, such as
  `duration:>1e999`, or on metadata keys with empty path segments, such as `.:x`.
- SQLite full-text search no longer drops logs from the first second of a `since` bound
  written without six fractional digits.
- Alerts reject queries the database cannot run, and on PostgreSQL also NUL characters
  and queries or descriptions over 255 characters, with a form error.
- Malformed login parameters are a failed login. Non-string log viewer URL parameters are
  ignored. A blank manual export date or a scroll-to-time that falls in a daylight saving
  change shows a message instead of crashing the page.

### Upgrade notes

- No database migration, configuration change, or manual maintenance is required.
- Timestamps earlier than `-4713-11-24T00:00:00Z` (previously accepted on SQLite) or that
  fall after year 9999 in UTC (previously accepted on PostgreSQL) are now rejected.
- PostgreSQL search queries with more than 500 terms are now rejected.
- SQLite still stores NUL characters, so such logs still cannot be migrated to PostgreSQL.
- An MCP cursor issued by an earlier version for a search using `since` or `until` is
  rejected once; start that search again.

## v0.8.9 - 2026-10-24

### SQLite retention that no longer blocks ingestion

- The SQLite search index is split into one FTS5 partition per UTC day. New logs are
  indexed only into the current day's partition, and retention drops a day's partition
  once all of its logs are deleted. Before, each deleted log left a tombstone in a single
  index, and FTS5 rewrote large parts of that index inside retention's deletes: on a
  10-million-log database each 1,000-row delete held SQLite's writer lock for 12 to 26
  seconds, so retention failed every run and ingestion during it failed with
  "Database busy".
- Log ingestion and the volume-rollup update after retention take SQLite's writer lock
  when their transaction starts. Before, a commit by another writer between the start of
  the transaction and its first write failed it immediately with "Database busy" instead
  of waiting.
- Retention counts the volume rollups for the cutoff's hour and day before its write
  transaction instead of while holding the writer lock.

### Upgrade notes

- The first startup rebuilds the SQLite search index into daily partitions before
  accepting logs; a 10-million-log database took about three minutes on a development
  machine with NVMe storage. The database file grows by about the size of the current
  index while the old and new indexes coexist (2 GB for 10 million logs), so keep at
  least that much free disk space. SQLite reuses the freed space afterwards, and
  incremental vacuum returns it to the filesystem gradually. PostgreSQL installations are
  unaffected.
- If retention has been failing, the first cleanup after startup (about a minute in)
  deletes the whole backlog and then drops the emptied partitions while ingestion
  continues.

## v0.8.8 - 2026-10-24

### Release builds for the v0.8.7 SQLite fixes

- Upgrade the tailwind installer to 0.5.2. GitHub's release-download
  redirect now sends response headers larger than Erlang `:httpc` accepts by
  default, so `mix assets.setup` failed with `{:header_too_long, {:max,
  10240}}`. That broke both the v0.8.7 Docker image and the standalone
  binaries, and this release is the first to ship the v0.8.7 fixes.
- Upgrade plug_crypto to 2.2.1, fixing CVE-2026-105963 (MEDIUM), where calling
  Plug.Crypto with wrongly typed arguments could write the secret key base to
  logs in a stack trace.

### Upgrade notes

- No database migration, configuration change, or manual maintenance is required.
- The v0.8.7 upgrade notes apply when upgrading from v0.8.6 or earlier.

## v0.8.7 - 2026-10-24

### Reliable SQLite writes under concurrent ingestion

- Retention now deletes expired logs in batches of 1,000, each in its own
  short transaction. Before, a single `DELETE` held SQLite's writer lock
  until the 15-second connection timeout interrupted it. Each failed run
  rolled back without deleting anything, ingestion requests during it failed
  with HTTP 500 "Database busy", and the backlog grew every day.
- OAuth authorization, code exchange, and token refresh now start immediate
  transactions on SQLite. These transactions read before writing, and when
  ingestion committed between the read and the write, SQLite failed the write
  with "Database busy" at once without waiting for `busy_timeout`. A failed
  refresh returned HTTP 500 and left MCP clients disconnected until they
  re-authorized.

### Upgrade notes

- No database migration, configuration change, or manual maintenance is required.
- If retention has been failing, the first cleanup after upgrading (about a
  minute after startup) deletes the whole backlog in batches. Incremental
  vacuum then returns the freed pages to the filesystem gradually.

## v0.8.6 - 2026-10-17

### Standalone binaries for the v0.8.5 security fixes

- Build the Burrito binaries on Erlang/OTP 29.1, the newest release with a
  prebuilt runtime available to Burrito. The v0.8.5 binary build failed
  because none exists yet for OTP 29.1.2, so v0.8.5 shipped only as a Docker
  image. This release brings its Bandit 1.13.1 security fixes and dependency
  updates to the standalone binaries.
- The Docker image continues to build on Erlang/OTP 29.1.2.

### Upgrade notes

- No database migration, configuration change, or manual maintenance is required.
- Docker users already on v0.8.5 gain nothing from this release beyond the
  version number.

## v0.8.5 - 2026-10-17

### Security and dependency updates

- Upgrade Bandit to 1.13.1, fixing CVE-2026-105659 (HIGH), where a trickle
  of HTTP/2 `WINDOW_UPDATE` frames could pin stream processes indefinitely,
  and CVE-2026-105660 (MEDIUM), where an HTTP/1 request-target authority
  could set `conn.host` and `conn.port`.
- Upgrade Phoenix to 1.8.15, Phoenix LiveView to 1.2.12, and Phoenix
  LiveDashboard to 0.9.1. The LiveView releases include the fix for the open
  redirect in `redirect/2` (CVE-2026-64941).
- Upgrade Postgrex to 0.22.4 (CVE-2026-66838), ecto_sqlite3 to 0.25.0 with
  exqlite 0.42.0, Req to 0.7.5, Swoosh to 1.29.0, Telemetry Metrics to 1.2.0,
  and tz to 0.28.4 with tzdata 2026d. The log shipper package also moves to
  Req 0.7.5.
- Build the Docker image and Burrito binaries on Elixir 1.20.4 and Erlang/OTP
  29.1.2. The runtime image moves to Debian trixie-20261005, and esbuild moves
  to 0.28.2.

### Upgrade notes

- No database migration, configuration change, or manual maintenance is required.

## v0.8.4 - 2026-10-16

### Accept every Logger level over HTTP

- Store `notice` events as `info`, and `critical`, `alert`, and `emergency`
  events as `error`, matching how syslog ingestion already maps those
  severities. Elixir's Logger and OTP emit these levels, for example
  `notice` for "SIGTERM received", and a single such event previously made
  the whole batch fail with HTTP 422.
- Document the accepted level aliases in the ingestion API reference.

### Upgrade notes

- No database migration, configuration change, or manual maintenance is required.
- Levels other than these aliases and `debug`, `info`, `warning`, and `error`
  are still rejected.

## v0.8.3 - 2026-08-20

### Reliable Codex MCP connections

- Accept the ephemeral port selected by Codex for CIMD loopback OAuth callbacks
  while continuing to require the registered scheme, host, path, query,
  userinfo, and fragment to match exactly.
- Keep exact redirect URI matching for non-loopback HTTPS clients and reject
  malformed or out-of-range callback ports.
- Add focused OAuth and controller coverage for permitted IPv4 and IPv6
  loopback ports and rejected callback mutations.
- Ignore project-local `.codex` configuration and skills so developer-specific
  automation stays outside version control.

### Upgrade notes

- No database migration, configuration change, or manual maintenance is required.
- Existing DCR-based MCP connections are unchanged. Current Codex clients can
  use automatic CIMD registration without forcing the DCR fallback.

## v0.8.2 - 2026-08-13

### Faster log navigation

- Make **Jump to latest** use the same staged hydration as initial page loads:
  paint the newest 100 logs and scroll immediately, then asynchronously hydrate
  the remaining 400-row buffer.
- Make filtered-log **View in context** paint 100 rows centered on the selected
  log before hydrating up to 200 additional rows on each side in the background.
- Apply the same centered 100-to-500 hydration to the date/time **Scroll to**
  action and select its target using the observed timestamp that orders the log
  stream.
- Preserve live-tail arrivals, stable cursors, and stale-task cancellation while
  each navigation window is being hydrated.

### Upgrade notes

- No database migration, configuration change, or manual maintenance is required.
- Navigation behavior and filters are unchanged; the first useful rows now render
  before the full 500-row window has been queried and patched into the page.

## v0.8.1 - 2026-08-13

### Reliable long-range browsing

- Express observed-time cursors as typed `(inserted_at, id)` row comparisons so
  SQLite can walk the existing observed-time index in order instead of merging
  separate index scans and sorting a temporary result set.
- Apply the cursor fix consistently to LiveView pagination and context views,
  MCP search pagination, existence checks, and alert evaluation boundaries.
- Preserve stable pagination across logs sharing the same observed timestamp,
  including inclusive context bounds and exclusive before/after pages.

### Upgrade notes

- No database migration, index rebuild, or manual maintenance is required.
- On the 3.43-million-row production-derived SQLite snapshot, the generated
  30-day 401-row backfill query improved from approximately five seconds to
  2.9–3.8 milliseconds after warm-up and no longer creates a temporary sort.

## v0.8.0 - 2026-08-12

### Faster structured and regex search

- Extend SQLite's FTS5 candidate planner to positive metadata key/value filters,
  metadata-key candidates for numeric comparisons, and conservative mandatory
  literals from positive regexes. Candidate caps and final FTS subqueries now
  apply the observed-time window before exact predicates recheck every result.
- Avoid redundant SQLite JSON serialization during message/metadata text and
  regex searches, FTS trigger maintenance, and log-volume byte accounting.
- Make `level:` and `-level:` authoritative on the canonical `logs.level`
  column; metadata named `level` no longer changes level-filter results.

### Faster initial browsing

- Return pagination edge state with each limit-plus-one query, eliminating
  redundant existence queries on common browsing paths.
- Paint the newest 100 logs first, then asynchronously backfill the remaining
  400-row scroll buffer while preserving live-tail arrivals and discarding
  canceled or stale filter results.

### Upgrade notes

- The SQLite migration replaces only the insert and update FTS maintenance
  triggers so future writes use the already-canonical metadata text. It does not
  rebuild the FTS index and requires no manual database maintenance.
- A real `request_id:<value>` lookup against the 3.43-million-row production
  copy improved from approximately 2.12 seconds to 5.7 milliseconds while the
  original JSON predicate continued to validate every FTS candidate.

## v0.7.0 - 2026-08-12

### Fast SQLite search and metrics

- Add a contentless FTS5 trigram candidate index for SQLite message and metadata
  substring searches. Exact existing predicates recheck every candidate, so the
  optimization preserves current search semantics.
- Route broad, selective searches through FTS while retaining newest-first
  observed-time scans for narrow windows, common terms, short terms, regexes,
  and negative-only searches. A 3.4-million-row production copy improved rare
  and absent all-time searches from roughly three seconds to single-digit
  milliseconds without regressing common recent searches.
- Persist hourly and daily log-count and byte-volume rollups, update them in the
  ingestion transaction, reconcile them during retention, and use them for the
  metrics page and hybrid search planning instead of rescanning the log corpus.
- Omit the redundant level predicate when all canonical levels are selected.

### Indexing and SQLite maintenance

- Replace the old level/event-time and source-only indexes with observed-time
  composites that support filtered newest-first browsing. PostgreSQL retains an
  explicit event-time/ID index for producer-time ranges.
- Compact SQLite's observed-time index from `(inserted_at, id)` to
  `(inserted_at)`. SQLite's implicit rowid preserves stable `(inserted_at, id)`
  ordering while reducing index storage.
- Enable incremental auto-vacuum for new SQLite databases and run an adaptive
  reclamation pass every 30 minutes. Each pass reclaims 5% of the freelist,
  bounded to 64–2,048 pages, and safely retries busy databases later.
- Rebuild persisted rollups after SQLite-to-PostgreSQL migration so copied
  databases immediately expose accurate metrics.

### Time semantics

- Make structured MCP `since` and `until` bounds filter observed insertion time,
  matching operational ordering, retention, dashboards, and pagination.
- Keep `timestamp:` as the explicit producer event-time filter and document the
  distinction in MCP model instructions and operations guidance.

### Upgrade notes

- Stop the application and take a restorable database backup before migrating.
  The SQLite migrations backfill volume rollups and the FTS index while holding
  the writer, so ingestion remains unavailable until migration completes.
- Ensure several gigabytes of free disk space for the FTS index, migration WAL,
  and temporary index replacement. The measured 3.4-million-row production copy
  used approximately 653 MiB for the lean FTS index.
- No manual FTS setup is required. Triggers maintain the index transactionally
  for subsequent inserts, updates, retention deletes, and other log deletions.
- Existing SQLite databases still require the separately documented one-time
  `PRAGMA auto_vacuum=INCREMENTAL; VACUUM;` maintenance operation before
  incremental reclamation can return pages to the filesystem.
- Structured MCP clients relying on the v0.6.1 producer-time interpretation of
  `since`/`until` must use explicit `timestamp:` filters instead.

## v0.6.1 - 2026-08-11

- Fix timestamp comparisons containing complete RFC 3339 times, including `Z`
  and numeric timezone offsets. Colons in the time value no longer split into
  unintended ANDed search terms.
- Add optional structured `since` and `until` fields to the MCP `search_logs`
  tool. Bounds apply to producer timestamps, with an inclusive lower bound and
  exclusive upper bound, and are cryptographically bound to pagination cursors.
- Accept slash-containing unquoted metadata values and the intuitive
  `metadata.<key>` prefix while retaining the existing direct `<key>:<value>`
  syntax.
- Expand model-facing tool instructions with concrete timestamp, metadata,
  level, and path-search examples; make the free-form query optional when
  structured time bounds are sufficient.

## v0.6.0 - 2026-08-11

### OAuth MCP log search

- Add a native, stateless Streamable HTTP MCP endpoint at `/mcp`, targeting the
  2026-07-28 protocol revision and exposing one read-only `search_logs` tool.
- Reuse WhisperLogs' existing search grammar with bounded pagination, encrypted
  query-bound cursors, database query deadlines, and response-size limits.
- Add OAuth 2.1 authorization-code authentication with PKCE S256, protected
  resource and authorization-server metadata, Client ID Metadata Documents,
  and a signed stateless dynamic-registration fallback for compatible clients.
- Issue one-hour access tokens and rotating 30-day refresh tokens as hashed
  opaque credentials. Revoke an entire grant on refresh-token replay, account
  password changes, or user-initiated connected-app revocation.
- Add an authenticated consent screen and a Connected apps section under user
  settings for reviewing and revoking MCP access.
- Harden remote client metadata retrieval against SSRF with HTTPS-only public
  destinations, DNS validation and address pinning, disabled redirects, finite
  deadlines, and bounded response bodies.
- Extend retention cleanup and the SQLite-to-PostgreSQL migrator to cover OAuth
  grants and tokens, and document public deployment, Codex setup, runtime
  limits, and the OAuth security model.

### Upgrade notes

- Run the included database migration before serving MCP traffic. It creates the
  OAuth grants and tokens tables on both supported database adapters.
- Public OAuth discovery and callbacks require an accurate `PHX_HOST` and HTTPS
  at the browser-facing boundary.
- Review the new `WHISPERLOGS_MCP_QUERY_TIMEOUT_MS`,
  `WHISPERLOGS_MCP_MAX_RESPONSE_BYTES`, and
  `WHISPERLOGS_MCP_MAX_QUERY_BYTES` limits before enabling remote access.

## v0.5.2 - 2026-08-09

- Make the full authenticated interface comfortable and usable on phones while
  preserving the existing desktop layout.
- Reflow log entries into readable mobile rows and reorganize the filter bar
  into touch-friendly wrapped controls with viewport-safe popovers.
- Stack forms, cards, badges, and action groups across sources, alerts, exports,
  notification channels, and account screens at narrow widths.
- Keep charts, dialogs, long values, and data tables within the viewport, using
  contained horizontal scrolling where tabular content needs its desktop width.

## v0.5.1 - 2026-08-07

- Fix the production container build by staging the SQLean configuration,
  checksum manifest, and native libraries before production configuration is
  evaluated during dependency compilation.
- Supersede v0.5.0 for container deployments; its image workflow failed before
  publishing an image. This patch otherwise contains the same application and
  security changes documented below.

## v0.5.0 - 2026-08-07

This release hardens WhisperLogs across authentication, ownership, ingestion,
alerts, exports, syslog, log shipping, and release inputs.

### Highlights

- Require a real authenticated browser session on both SQLite and PostgreSQL,
  gate startup on a serialized administrator bootstrap, and prevent public
  registration from creating administrators.
- Scope sources, alerts, notification channels, export destinations, and export
  jobs to their owners. Reject cross-owner relationships and enforce alert,
  export, and syslog quotas transactionally.
- Apply shared, atomic validation to HTTP and syslog ingestion with configurable
  request, batch, event, message, metadata, and nesting limits.
- Use observed insertion time for operational ordering, dashboards, alert
  cursors, retention, and scheduled exports while retaining producer timestamps
  for explicit event-time searches and manual exports.
- Remove the source authentication cache and asynchronous last-used updates so
  revocation takes effect immediately without unbounded cache or task growth.
- Bound alert preview and evaluator concurrency, fairly advance owners, enforce
  cycle deadlines, and cancel timed-out database work on both adapters.
- Serialize export admission and execution, use private derived workspaces,
  enforce row, byte, and time limits, and protect active scheduled ranges from
  retention.
- Harden multipart S3 exports with strict bucket and endpoint validation, an
  exact hostname allowlist, disabled redirects, finite request deadlines, and
  bounded response parsing.
- Add explicit syslog enablement, deny-by-default admission, quotas, bounded
  connections, frames, rates, queues, and ingest tasks, plus TLS framing and
  mTLS client identity checks.
- Rework the packaged shipper with admission before mailbox insertion, one
  bounded request in flight, bounded pending and response data, controlled
  transient retries, and terminal failure handling.
- Pin workflow actions and container images, serve fonts locally, and verify
  SQLean archives and runtime libraries against a single platform manifest.

### Upgrade notes

- This is a forward-only database upgrade. Stop the old process, back up the
  database, run the documented preflight, and do not restart an older release
  after migrations have run.
- Empty databases require `WHISPERLOGS_BOOTSTRAP_ADMIN_EMAIL` and an absolute,
  private `WHISPERLOGS_BOOTSTRAP_ADMIN_PASSWORD_FILE`. The recognized legacy
  passwordless SQLite administrator is upgraded in place using the same password
  file.
- Existing browser sessions are revoked once during migration. Users must sign
  in again.
- Legacy syslog sources migrate disabled. Review their transport, admission
  policy, and TLS identity configuration before explicitly re-enabling them.
- Non-loopback deployments issue Secure cookies and therefore require HTTPS at
  the browser-facing boundary.
- Every stored S3 endpoint must exactly match a hostname in
  `WHISPERLOGS_S3_ALLOWED_HOSTS`; wildcards, paths, ports, and implied subdomains
  are not accepted.
- Review the new runtime limits and deployment procedure in
  `docs/security-and-operations.md` and `docs/deployment.md` before upgrading.

## v0.4.0 - 2026-05-30

- Add an offline SQLite-to-PostgreSQL production migration task with release scripts.
- Preserve migrated data, IDs, timestamps, admin login, export history, and PostgreSQL sequences.
- Run test coverage in both PostgreSQL and SQLite modes via `mix test.adapters`.
- Make `mix precommit` run both adapter suites.
- Improve syslog listener test port allocation for reliability.
