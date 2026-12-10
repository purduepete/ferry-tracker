# Ferry Tracker

First entry reveals the shell with the initial results after overview, crossing estimates and the selected schedule settle. The entrance lasts 600ms and respects reduced motion. Later refreshes retain the shell and the 900ms data-refresh fade; the documented route skeleton remains.

Repository: [purduepete/ferrytracker](https://github.com/purduepete/ferry-tracker).
The laptop checkout is `C:\Files\Dev\main\ferry-tracker`. The running source
checkout on `jimbrownhome` remains `C:\Files\Dev\main\ferry-tracker` until cutover.
The `ferry_tracker` PostgreSQL database, application ID, and public hostnames stay unchanged.

## SolutionDeploy handoff

Target structured storage is PostgreSQL in the dedicated `ferry_tracker`
database. See [the PostgreSQL cutover procedure](deploy/postgresql/README.md) for
the explicit SQL/import steps, source hashes, review gates, and backup/restore
checks. `STORAGE_BACKEND=postgresql` requires private `DATABASE_URL` and schema
version 2. Connection/schema errors stop startup without SQLite fallback.

`deploy\application.json` describes the `jimbrownhome` checkout and its
`FerryTracker`, `FerryTracker-Watchdog`, and `FerryTracker-Backup` tasks. The
2026-10-17 hosting audit (3:16 PM local) confirms those exact task names and
`C:\Files\Dev\main\ferry-tracker` working directory; the entrypoint audit confirms
`server\dist\index.js`, `deploy\watchdog.mjs`, and `deploy\backup-db.mjs`,
respectively. The listener audit confirms source port 8787, and the redacted
configuration confirms `C:\ProgramData\ferry-tracker` as its capture directory.
It builds
with Node 22 or newer and launches `server\dist\index.js` directly on
`127.0.0.1:8787`. The `ferry-tracker.headlonglabs.com` route keeps the
`/api/catch` Access bypass.

All build commands use the staged release root (`workingDirectory: "."`).
Deployment installs locked dependencies with `npm ci --ignore-scripts`, runs
only esbuild's install hook with `npm rebuild esbuild`, then executes
`npm run verify:dependencies` before building. This avoids npm's implicit
`node-gyp rebuild` for `better-sqlite3`, which already ships Windows binaries.
The check opens an in-memory SQLite database, runs an esbuild transform, and
loads the PostgreSQL driver. Missing or incompatible binaries fail staging.
The root workspace build compiles shared types, `server\dist\index.js`, and the
frontend. The archive must contain committed source and dependency manifests;
local build output and private environment files are excluded.

The state inventory uses the existing installer's `C:\ProgramData\ferry-tracker`
defaults. Verify the source task's effective paths before migration. Stop every
writer before exporting the SQLite source through the framework's coherent
snapshot procedure. The snapshot is retained under shared backups for explicit
PostgreSQL import, never used as the target database. Preserve the raw archive, backups, watchdog
record, and both environment files. Source `.env.local` is archived as
`secrets\source\app.env`; source `.env` is archived as
`secrets\source\fallback.env`. Neither is loaded by the target manifest.
Reserve runtime `secrets\app.env` for operator-prepared target configuration.
Before activation, prepare it in a secure terminal outside VS Code from the
reviewed frozen export, retaining needed service keys and adding the target
`DATABASE_URL`. Exclude keys declared in `launch.environment`, which the framework
sets explicitly. No automatic credential merge occurs. Restrict access to the
runtime account and administrators, then verify its readability, target database
identity and readiness through the reviewed activation checks.
Never import old locks or PIDs. Confirm `WSDOT_API_ACCESS_CODE` and `CATCH_TOKEN` are present
without printing their values.

The lifecycle's explicit environment wins over dotenv and the migrated secret
file. Capture data, raw responses, and backups use shared directories outside
the release. Readiness requires `/api/health` to return `status: "ok"` and
`source: "live"`.

`SOLUTIONDEPLOY_STOP_FILE` points to a private `{run}\stop.request` file. The
entrypoint checks it every 250 ms and uses the signal shutdown path: cancel future
captures, drain in-flight capture and archive writes, finish HTTP requests, then
close the selected database connection/pool. The lifecycle must remove a previous request before starting a
release and wait for process exit after requesting a stop. Windows process
termination does not guarantee this shutdown path. PostgreSQL startup only checks
the migration ledger. Its DDL/import steps require independent review before
execution. The legacy SQLite backend still applies its original migrations/views
when explicitly used on the unmigrated source.

A local Phase 0 explorer for Washington State Ferries terminal, vessel, and schedule data.

Contextual help uses the shared `InfoBox` component in `frontend/src/components/InfoBox.tsx`.
Explanations open from the Info icon, and service-alert details open from a separate warning icon.
Existing action buttons keep their actions and use compact custom hints. Help supports keyboard
focus, tap, Escape and outside dismissal, with themed boxes portaled outside scrolling containers.
Keep browser `title` tooltips out of the frontend.

## Run the POC

```powershell
npm install
npm run dev
```

Open `http://127.0.0.1:5173` on this computer, or `http://<this-computer-ip>:5173` on another device on the same LAN. Fixture mode is the default, so the explorer works without a key or internet access.

## Use live WSDOT data

Request an access code from the [WSDOT Traveler Information API](https://wsdot.wa.gov/traffic/api/), create `.env.local` in the repository root, and set:

```dotenv
DATA_SOURCE=live
WSDOT_API_ACCESS_CODE=your-code
ENABLE_RAW_INSPECTOR=true
HOST=0.0.0.0
PORT=8787
```

The access code stays in the local Express server. Do not use a `VITE_` variable for it.

## Production-style local run

```powershell
npm run build
npm start
```

Open `http://127.0.0.1:8787` on this computer, or `http://<this-computer-ip>:8787` on another device on the same LAN. To find this computer's IPv4 address, run `Get-NetIPAddress -AddressFamily IPv4` in PowerShell and use the address for the active network adapter.

Both run modes listen on all local interfaces by default. Set `HOST=127.0.0.1` to restrict the production server to this computer. If another device cannot connect, allow Node.js or the relevant TCP port through Windows Defender Firewall for private networks.

## Shared Pushover notifications

Notifications are off by default. Set `NOTIFICATIONS_ENABLED=true` and point
`PUSHOVER_CREDENTIAL_FILE` at a protected JSON file outside the repository containing
`user` and `token` strings.
Live notifications require explicit PostgreSQL storage and reviewed schema 2.
Apply `deploy\postgresql\002_notifications.sql` with the migration identity before
starting this release. The runtime never creates PostgreSQL tables. Local fixture
development can explicitly use SQLite, whose additive migration is version 4.

The Catch checkbox subscribes the selected terminal pair. The Disruption checkbox
subscribes Bainbridge traffic. These are shared settings for all browsers using
this app and its single Pushover destination. Opt-in continues until disabled.
Enabling saves the current traffic/queue or disruption settings on the server.
The monitor runs with the page closed, checks every 15 seconds, refreshes sources
at least every 60 seconds and reconciles fresh data before a due send. Catch uses
the effective estimated leave-by when present. An already-due target at first
opt-in does not send retroactively. A stalled tick/restart has 2 minutes of grace.
Fresh ETA or settings changes can move an armed, still-actionable target into
the past and send it immediately.

Disruption notifications announce the start and final clear of each overlapping
or touching traffic episode. Delivery status is available beside the checkbox;
there is no notification history page. Event rows are retained. A durable unique
claim prevents duplicate sends across instances. A timeout, 5xx, invalid response
or process crash after claiming can mean uncertain delivery and is never resent
automatically. A confirmed 429 rejection can retry once within the same grace
window. Missed, rejected and uncertain deliveries are reported by the API.

`GET /api/notifications?scope=catch:3:7` (or `scope=disruption`) and
`PUT /api/notifications` return the confirmed server subscription. PUT requires
same-origin browser metadata and a bounded strict JSON body. Cloudflare Access
protects these routes; only `/api/catch` retains its separate token exception.
The private fallback relies on Tailscale controls. Keep the origin private.
Missing configuration returns generic unavailable status without exposing keys.

## Data capture

Capture is off unless `CAPTURE_ENABLED=true`. It writes to a SQLite file plus a gzipped NDJSON archive of every raw WSDOT response, both under `CAPTURE_DATA_DIR` (default `./data`, git-ignored). Leave it off on a development laptop and turn it on only where the server runs continuously.

```powershell
$env:CAPTURE_ENABLED = 'true'
npm start
Invoke-RestMethod http://127.0.0.1:8787/api/capture/status
```

Five loops run on independent timers, and a run that is still in flight is skipped rather than queued.

| Task                     | Variable                        | Default  |
| ------------------------ | ------------------------------- | -------- |
| `vessel_locations`       | `CAPTURE_VESSEL_INTERVAL_MS`    | 30000    |
| `terminal_sailing_space` | `CAPTURE_SPACE_INTERVAL_MS`     | 60000    |
| `reference`              | `CAPTURE_REFERENCE_INTERVAL_MS` | 21600000 |
| `schedule`               | `CAPTURE_SCHEDULE_INTERVAL_MS`  | 21600000 |
| `rollup`                 | `CAPTURE_ROLLUP_INTERVAL_MS`    | 900000   |

A poll whose payload hash matches the previous one is recorded as `skipped_unchanged` and nothing is stored, so a high poll rate costs little. `CAPTURE_MIN_FREE_DISK_MB` (default 512) halts archiving before the disk fills. `CAPTURE_RETENTION_DAYS` is unset by default, which keeps everything; when it is set, the prune still refuses to delete anything the rollup has not yet processed. `CAPTURE_ALLOW_FIXTURE=true` lets capture run against fixtures for a smoke test.

### Past sailings

WSDOT drops a departure from the vehicle-space feed the moment it sails, so the two hours of past sailings the schedule shows would otherwise read `—`. When capture is enabled, `/api/schedule` fills those rows from the last reading taken before the boat left and marks them `spaceSource: "recorded"` with the capture time and how many seconds ahead of departure it landed. A short lead is close to what the boat actually left with; a long one means capture missed the final minutes. Live values always win, so an upcoming sailing is never overwritten. The UI mutes a recorded row and marks it with a history icon naming the capture time.

A multi-destination sailing is stored against its departing terminal because WSDOT puts the real destinations in `ArrivalTerminalIDs`, so that row stands in when no exact destination was recorded.

Each sailing also carries `actualDeparture` and `departureDelayMinutes` from `sailing_leg`, shown as a "Left 6 min late, 17:06" line and a **Left** column. A leg the rollup graded `low` or excluded never surfaces, since it would misreport lateness. Anything past 5 minutes is coloured as late.

### Browsing a past day

The **Day** picker lists up to 14 recorded service dates from `schedule_snapshot`, newest first. Picking one switches the schedule panel and the Sailings tab to two capture-only endpoints and stops calling WSDOT:

| Endpoint                                                                                    | Returns                                                        |
| ------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| `GET /api/history/dates?departingTerminalId=&arrivingTerminalId=`                           | The recorded service dates for that route                      |
| `GET /api/history/sailings?departingTerminalId=&arrivingTerminalId=&serviceDate=YYYY-MM-DD` | A full day of sailings, timetable plus recorded space and legs |

Both return 404 when capture is off. The day is read by its stored `service_date` and the space and leg window is derived from the first and last sailing plus 2 hours, which keeps the query off timezone math. A sailing capture never saw still appears from the timetable with an empty vehicle space, so a partial day reads as a partial day. Vessel positions have no history, so the panel dims and says so.

### Analysis

The `rollup` task rebuilds `sailing_leg` from the raw vessel observations. Each leg pairs a departure with the following dock arrival and carries a `confidence` of `high`, `medium` or `low`, plus an `exclusion_reason` when the departure itself is untrustworthy and a separate `load_exclusion_reason` when only the dwell is. Filter on those before averaging anything. Legs are derived, so dropping the table and rerunning the rollup reproduces it exactly.

Six views answer the original questions:

| View                    | Question                                              |
| ----------------------- | ----------------------------------------------------- |
| `v_sailing_fill`        | When are the busiest times, by vehicle space          |
| `v_departure_delay`     | When do ferries run late                              |
| `v_crossing_duration`   | How long does a crossing take                         |
| `v_load_duration`       | How long does loading take                            |
| `v_update_cadence`      | Is a poll every minute too frequent                   |
| `v_vessel_update_ratio` | How often does a vessel's own timestamp actually move |

Every view buckets by `service_date`, `weekday` and `hour_local` in Pacific time, computed in TypeScript rather than SQL, so the schema ports to Azure SQL without rewriting date logic.

To read the results, generate an HTML report next to the database and open it:

```powershell
npm run capture:report
npm run capture:report -- C:\ProgramData\ferry-tracker\ferry-capture.db
```

It works against a live database, so you can run it while the server is still capturing.

### Predicting an arrival

`GET /api/crossings` returns the median and tenth-percentile crossing time for every terminal pair, taken from the last 7 usable legs within a fortnight and cached for 2 minutes. A pair needs 3 legs to appear. A direction with none of its own borrows its reverse and is flagged `borrowed`, since a crossing runs close to the same length either way.

The Sailings, Disruption and Catch tabs all time an in-progress crossing from the observed departure plus the pair median, and fall back to the WSDOT vessel ETA when a pair has no measured history. Catch uses the tenth percentile instead of the median and refuses a borrowed or thin pair, because its projection only ever claims a boat cannot sail before it has arrived, so it has to stay a lower bound.

A boat that overruns its median has outrun what the median can say about it, so the arrival columns hand back to the WSDOT vessel ETA, which is still tracking the vessel's position. The handover takes the raw feed value rather than the delay-adjusted one used minutes after departure: an hour into a half-hour crossing, every ETA WSDOT has published since already prices that delay in, and adding it again costs the 6.91 min scored below. With both spent the estimate clamps to the current time and walks forward until the leg closes, rather than showing an arrival that has been and gone. Catch skips the handover and keeps the clamp, since the current time is the conservative floor there.

Backtested over 30 days and 2833 departures from a production snapshot:

| Estimator                      | Mean error | p90       |
| ------------------------------ | ---------- | --------- |
| Pair median                    | 2.10 min   | 3.80 min  |
| WSDOT ETA                      | 2.70 min   | 4.37 min  |
| WSDOT ETA plus departure delay | 6.91 min   | 15.40 min |

Partitioning by vessel as well as pair moved the mean error by 0.01 min, and no major pair spread more than 4.5 min between its median and p90, so there is no vessel, hour or weekday bucketing. Re-run the comparison against a snapshot with:

```powershell
node deploy/backtest-crossings.mjs C:\ProgramData\ferry-tracker\ferry-capture.db
```

## Watch endpoint

`GET /api/catch` returns the Catch tab's answer as one line of text, so an Apple Shortcut can put it on a watch face:

```json
{ "data": { "summary": "Leave by 09:30 for the 10:00 Tacoma, 30 min", "windows": [ ... ] }, "raw": null }
```

Query parameters are `departingTerminalId`, `arrivingTerminalId`, and optional `traffic`, `queue` and `pad` minutes (0 to 180). `pad` is the whole budget in one number and counts as drive time; `traffic` or `queue` override it. The summary is built from `shared/src/catch.ts`, the same module the browser renders from, so the two cannot drift.

Raising `traffic` can push the leave-by time later rather than earlier. Drive time also decides which sailings are still reachable, so a larger value drops the nearest boat and the answer moves to the next one.

The Traffic and Queue values set in the browser live in that browser's storage and never reach the server, so the watch uses whatever the URL says and 15/15 otherwise.

The route only exists when `CATCH_TOKEN` is set, and every request must carry that value in an `X-Ferry-Token` header. Without the header it returns a bare 401. Put the token in a header rather than the query string so it stays out of logs and referrers.

```dotenv
CATCH_TOKEN=<32 random bytes, hex>
```

Behind Cloudflare, this path carries an Access bypass so the watch can reach it without an email login, which leaves the token as the only gate on it. Deploy the token-enforcing server before creating that bypass. `deploy/Setup-Cloudflare.ps1` creates the bypass and caps the path at 5 requests per 10 seconds, which is the only counting period the free plan allows.

Keep `.env.local` to one `CATCH_TOKEN` line. dotenv reads the last occurrence, so a duplicate leaves a token that looks valid in the file but returns 401.

Setting or rotating the token means writing `.env.local`, restarting the scheduled task, and editing the Shortcut. Write the line with `WriteAllLines` rather than `Add-Content`: a `.env.local` with no trailing newline swallows an appended line onto the end of the previous one, and the installer then reports no token found.

```powershell
$t = [Convert]::ToHexString([Security.Cryptography.RandomNumberGenerator]::GetBytes(32))
$p = 'C:\Files\Dev\main\ferry-tracker\.env.local'
$lines = @([IO.File]::ReadAllLines($p) | Where-Object { $_ -notmatch '^\s*CATCH_TOKEN\s*=' }) + @('', "CATCH_TOKEN=$t")
[IO.File]::WriteAllLines($p, [string[]]$lines, (New-Object Text.UTF8Encoding($false)))
Stop-ScheduledTask -TaskName 'FerryTracker'; Start-ScheduledTask -TaskName 'FerryTracker'
$t
```

## Checks

```powershell
npm run lint
npm run typecheck
npm test
npm run build
npm run test:e2e
```

# Theme bootstrap

`frontend/public/theme-init.js` is a same-origin, synchronous pre-paint script.
Deploy the complete `frontend/dist`, `shared/dist` and `server/dist` together.
The bootstrap works with
`script-src 'self'` without an inline hash. The legacy Cloudflare rule for
`ferry.headlonglabs.com` pins the retired inline script and does not describe the
current hostname's policy. No edge policy change is required for this bootstrap.

The header's Appearance icon opens a popup with one square segmented theme control
for Light, Midnight and System, with a sliding selection fill. Arrow keys and
Home/End change the selection; Escape returns focus to the icon, and Tab or an
outside click dismisses the popup when focus leaves. Midnight is the default; System
tracks OS changes live. `ferry-tracker-theme` stores the plain preference string.
The reserved browser strip matches the opaque header: white in Light, slate-900
in Midnight. Installed iOS rendering still needs device verification.

For local browser checks with installed Edge, set `PLAYWRIGHT_CHANNEL=msedge`
and run `npx playwright test theme.spec.ts --workers=1`.
