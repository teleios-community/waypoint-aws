# Waypoint

> **AWS track.** This is the AWS-track copy of [teleios-community/waypoint](https://github.com/teleios-community/waypoint), kept in step with it automatically. Learners on the AWS track fork this repository; learners on the Azure track fork `waypoint`. The only differences are this note, the database line under Configuration, the decision record in `docs/adr/0000-move-waypoint-to-kubernetes.md` (written for ECS and EKS) and the sync workflow in `.github/workflows/`.

Waypoint is Trecho's passenger app. This repository is the part of it that shows departures: which coach leaves which terminal, from which bay, and when. It also holds the two services behind boarding alerts.

Maintained by the Waypoint team (tech lead: Ibrahim Musa). Questions go to `#waypoint-dev`.

## What's here

| Path | What it is | Port |
| --- | --- | --- |
| `api/` | The Waypoint API. Terminals and departures, backed by PostgreSQL 16 | 8080 |
| `web/` | The front end. A departures board, and the small Node server that serves it | 3000 |
| `notifications/` | Takes "tell this passenger" requests from the API and queues them. [Its README](notifications/README.md) | 8081 |
| `worker/` | Takes messages off the queue and sends them to the SMS provider. [Its README](worker/README.md) | none |
| `mock-provider/` | Stands in for the SMS provider outside production. [Its README](mock-provider/README.md) | 8082 |
| `tools/` | A load generator, a trip-event generator and the game day. See [Tools](#tools) | |
| `docs/adr/` | Decision records | |
| `docs/templates/` | Templates for incident records, postmortems, change plans, runbooks and restore drills | |
| `compose.original.yaml` | How we run the stack on a laptop today | |

Everything is TypeScript on Node 26. Each service is its own npm package with its own `package.json`: there is no workspace at the root.

```text
browser ──> web :3000 ──/api/*──> api :8080 ──> PostgreSQL
                                   │
                                   └─ POST /notify ──> notifications :8081 ──> queue table <── worker ──> SMS provider
```

`notifications` and `worker` do nothing until the API is given `NOTIFICATIONS_URL`. Without it the API never calls them.

## The API (`api/`)

### Routes

| Route | Answer |
| --- | --- |
| `GET /healthz` | `200` and `{"status":"ok"}` whenever the process is up. It never touches the database and the fault switches don't affect it |
| `GET /readyz` | `200` when the database answers, `503` when it doesn't |
| `GET /api/terminals` | `200` and a JSON array of `{code, name, city}` |
| `GET /api/departures?terminal=<code>` | `200` and a JSON array of the next ten departures from that terminal, soonest first. Each is `{id, destination, operator, bay, scheduled_at, status, delay_minutes}` |
| `POST /internal/trips/<id>/status` | Changes a trip's status. See [Changing a trip's status](#changing-a-trips-status) |
| `GET /internal/trips?limit=N` | The next `N` upcoming trips as `[{id, terminal, status}]` (default 50, at most 1000). The event generator uses it |
| `GET /metrics` | Prometheus text format |

For `/api/departures`:

| Case | Answer |
| --- | --- |
| A terminal we know | `200`. The list is never empty: the timetable repeats every day, so there is always a next departure |
| A code we don't know, such as `XXX-000` | `404` and `{"error":"unknown_terminal"}` |
| No `terminal` parameter | `400` and `{"error":"missing_parameter", ...}` |
| The database can't be reached | `503` and `{"error":"database_unavailable"}` |

Terminal codes are case-sensitive. The seven terminals are `LOS-JIB`, `LOS-OSH`, `ABJ-UTK`, `IBA-CHL`, `ENU-HOL`, `PHC-WTL` and `KAN-SBG`.

```console
$ curl -s 'localhost:8080/api/departures?terminal=LOS-JIB'
[{"id":52,"destination":"Abuja","operator":"Sahel Line","bay":"4","scheduled_at":"2026-11-17T06:30:00+01:00","status":"scheduled","delay_minutes":0}, ...]
```

`scheduled_at` is the timetabled time at the terminal, with its offset (Nigeria is UTC+1 all year). `status` is one of `scheduled`, `boarding`, `delayed`, `bay_changed`, `departed`. A delayed coach stays on the board until its new time has passed.

`/internal/*` has no authentication. It is meant to be reached only from inside: the front end forwards `/api/*` and nothing else, and so should any gateway or route you put in front of the API.

### Configuration

All of it comes from environment variables.

| Variable | Default | Meaning |
| --- | --- | --- |
| `DATABASE_URL` | none | `postgres://user:secret@host:5432/database`. Add `?sslmode=require` for a server that insists on TLS, which Amazon RDS for PostgreSQL does when `rds.force_ssl` is on |
| `PGHOST`, `PGPORT`, `PGUSER`, `PGPASSWORD`, `PGDATABASE`, `PGSSLMODE` | none | Used when `DATABASE_URL` is unset. Easier than a URL when the secret is generated and full of characters such as `@`, `/` or `#`, which a URL needs percent-encoded |
| `PORT` | `8080` | Port to listen on |
| `LOG_LEVEL` | `info` | `debug`, `info`, `warn` or `error` |
| `NOTIFICATIONS_URL` | none | Base address of the notifications service, for example `http://notifications:8081`. Unset means the API sends no notifications |
| `FAULT_ERROR_RATE` | `0` | See [Fault switches](#fault-switches) |
| `FAULT_LATENCY_MS` | `0` | See [Fault switches](#fault-switches) |
| `DEMO_MODE` | off | `true` serves the timetable from memory with no database, read-only. `/internal` doesn't exist and the fault switches are ignored. It is for the public demo page, not for anything else |

`sslmode` means what it means to `psql`: `disable` (the default) uses no TLS, `require` encrypts but doesn't check the server's certificate, `verify-ca` checks the certificate, and `verify-full` also checks the host name. `sslrootcert` in the URL, or `PGSSLROOTCERT`, names a CA file for the two `verify` modes. `allow` and `prefer` are treated as `disable`.

A bad `PORT` stops the API from starting. Nothing else does:

- **With no database configured, or one it can't reach, the API still starts and stays up.** `/healthz` answers `200`, `/api/*` answers `503`, and the API keeps trying to connect in the background. When the database appears, the API picks it up without a restart. The log says which case it is.
- A `DATABASE_URL` it can't read is reported in the log (never echoed) and treated as no database.

### The database

The API owns the schema, for all three services. When it connects, it:

1. applies any migrations that haven't been applied (tables `terminals`, `timetable`, `trips`, `bookings`, `notification_queue`, and `schema_migrations` to keep count);
2. loads the terminals and the timetable, if the `terminals` table is empty;
3. creates the trips for today and tomorrow from the timetable, with two bookings each.

It does this in one transaction under an advisory lock, so any number of copies can start at once. There is no separate migration step to run, and no SQL file to load.

`npm run seed` (in `api/`, after a build) does the same three things and exits. It is safe to run as often as you like: it adds what is missing and leaves the rest alone. The script is `node dist/seed.js`, which is what to run where `npm` isn't installed. It reads the same database variables as the API.

```console
$ npm run seed
{"ts":"...","level":"info","msg":"seed complete","migrations_applied":0,"terminals_added":0,"timetable_added":0,"trips_added":0,"bookings_added":0,"terminals":7,"timetable":687,"trips":1374,"bookings":2748}
```

Each API process keeps at most five database connections.

### Changing a trip's status

```console
$ curl -s -X POST localhost:8080/internal/trips/52/status \
    -H 'content-type: application/json' -d '{"status":"delayed","delay_minutes":20}'
{"id":52,"destination":"Abuja","operator":"Sahel Line","bay":"4","scheduled_at":"2026-11-17T06:30:00+01:00","status":"delayed","delay_minutes":20,"terminal":"LOS-JIB","terminal_name":"Jibowu"}
```

The body is `{"status": "boarding" | "delayed" | "bay_changed" | "departed", "delay_minutes"?: number, "bay"?: string}`. The answer is `200` with the updated trip, `404` for a trip that doesn't exist, `400` for a bad body. Setting the same status twice is allowed.

When `NOTIFICATIONS_URL` is set, each change also sends one `POST <NOTIFICATIONS_URL>/notify` **per booking on the trip**. Every trip in the sample data has exactly two bookings, so one status change is two notifications.

**Known limitation.** That call is best effort: one attempt, a two-second timeout, no retry. The status change is saved and answered first, and succeeds whatever happens to the notification. If `notifications` is down or slow, those passengers aren't told. Each failure is logged at `warn` (`notification not sent`) and counted in `notifications_dispatch_failures_total`. Nothing puts it right afterwards.

### Fault switches

Two switches make the API misbehave on purpose, for testing alerts, rollbacks and dashboards. Both are environment variables read at start-up, so changing one means restarting the API (or rolling out a new revision) with the new value.

| Variable | Value | Effect |
| --- | --- | --- |
| `FAULT_ERROR_RATE` | `0` to `1` | That fraction of `/api/*` requests is answered `500`. `0.2` fails about one in five, `1` fails them all |
| `FAULT_LATENCY_MS` | milliseconds, up to `60000` | Added to every `/api/*` request |

They apply to `/api/*` only. `/healthz`, `/readyz`, `/metrics` and `/internal/*` are never affected, so a health check keeps passing while passengers see errors. That is the point: it is what a real partial failure looks like. The API logs `fault switches are on` when it starts with either set, and each failed request's log line carries `"fault":"FAULT_ERROR_RATE"`. A value it can't read is ignored, with a warning.

### Metrics

`GET /metrics` on the API's own port.

| Metric | Type | Labels | Meaning |
| --- | --- | --- | --- |
| `http_requests_total` | counter | `method`, `route`, `status` | Requests handled |
| `http_request_duration_seconds` | histogram | `method`, `route`, `status` | Time to handle a request. Buckets at 0.005, 0.01, 0.025, 0.05, 0.1, 0.25, **0.5**, 1, **2**, 2.5, 5 and 10 seconds |
| `notifications_dispatch_failures_total` | counter | | Calls to `notifications` that failed or timed out |
| `waypoint_database_up` | gauge | | `1` when the API has a working database, `0` when it doesn't |
| `process_cpu_seconds_total`, `process_resident_memory_bytes`, `process_start_time_seconds` | | | The process itself |

`route` is a short fixed list, never the raw path: `/api/terminals`, `/api/departures`, `/internal/trips`, `/internal/trips/:id/status`, or `unmatched` for anything else.

**`/healthz`, `/readyz` and `/metrics` are not counted** in either request metric. Health checks and scrapes would otherwise swamp real traffic and hide errors: with probes counted, a 20% failure rate reads as something lower.

### Logs

One JSON object per line on stdout, and nothing else, from the first line to the last.

```json
{"ts":"2026-11-17T05:30:01.204Z","level":"info","msg":"request","request_id":"8ddde2f7-0593-4281-b36e-96ce2d056f8d","method":"GET","route":"/api/departures","status":200,"duration_ms":3.1}
```

Every line has `ts`, `level` and `msg`. Request lines add `request_id`, `method`, `route`, `status` and `duration_ms`. A request answered `5xx` is logged at `error`. Requests to `/healthz`, `/readyz` and `/metrics` are logged at `debug` only, so they don't bury everything else.

An incoming `X-Request-Id` is used as the request's ID. Otherwise the API makes one. Either way it comes back in the `X-Request-Id` response header, and it is passed on to `notifications`.

### Stopping

On `SIGTERM` (or `SIGINT`) the API stops accepting connections, finishes the requests it has, closes idle keep-alive connections and exits with code 0. That takes well under a second when it is idle, and never more than about eight. For this to work the signal has to reach the `node` process.

It needs no particular user: it runs as any user ID, and writes nothing to disk.

## The front end (`web/`)

A single page: pick a terminal, see its next departures with bay and status. It asks the API again every 15 seconds. `?terminal=LOS-JIB` in the address picks the terminal, and with nothing in the address it shows Jibowu.

A small Node server serves the page and forwards `/api/*` to the API, so the browser only ever talks to one address. Nothing is loaded from anywhere else: no fonts, analytics or CDNs.

| Route | Answer |
| --- | --- |
| `GET /` | The page. `200` whether or not the API can be reached |
| `GET /styles.css`, `/main.js`, `/board.js`, `/terminals.js`, `/logo.svg`, `/favicon.svg` | What the page loads |
| `/api/*` | Forwarded to the API, any method. `502` and `{"error":"api_unreachable"}` if the API can't be reached, `504` if it doesn't answer within ten seconds |
| Anything else | `404`. `/internal`, `/metrics` and `/healthz` are never forwarded |

| Variable | Default | Meaning |
| --- | --- | --- |
| `PORT` | `3000` | Port to listen on |
| `API_BASE_URL` | `http://api:8080` | Where `/api/*` is forwarded: `http` or `https`, with no trailing path needed. The default is the name and port the API has in Docker Compose and in Kubernetes. Set it anywhere else |
| `LOG_LEVEL` | `info` | `debug`, `info`, `warn` or `error` |

- The server starts with `API_BASE_URL` unset, and it never calls the API except to forward a request. A value that isn't an `http` or `https` URL stops it from starting, and so does a bad `PORT`. If something in front of both already sends `/api` straight to the API, the front end never needs to reach the API at all.
- An `https` API is called by its own host name, in the TLS handshake and in the `Host` header, and its certificate is checked.
- The page tells the passenger plainly what is wrong: a terminal that doesn't exist (`404` from the API), departures that can't be loaded (any `5xx`, with the last good list kept on screen if there is one), or no connection.
- There is no metrics endpoint and no separate health endpoint. `GET /` is the health check.
- Logs are JSON lines like the API's. Forwarded `/api` requests are logged at `info`, and pages and files at `debug`. The request ID is passed to the API, so one lookup can be followed through both logs.
- It stops on `SIGTERM` the same way the API does, runs as any user ID, and writes nothing to disk.

## Building and running a service

The same for `api` and `web`, from the service's directory:

```console
$ npm ci           # install exactly what package-lock.json says
$ npm run build    # compile TypeScript into dist/
$ npm start        # node dist/server.js
```

What each needs at run time, once built:

| Service | Needs | Doesn't need |
| --- | --- | --- |
| `api` | `dist/`, `package.json`, and its one production dependency (`pg`): `npm ci --omit=dev` installs only that | `src/`, `test/`, the TypeScript compiler, ESLint, anything else in `devDependencies` |
| `web` | `dist/` (the page is inside it, in `dist/public/`) and `package.json` | `node_modules/` altogether, `src/`, `client/`, `public/`, `test/` |

Keep `package.json` beside `dist/`: it is what marks the compiled files as ES modules.

## Lint and tests

From the repository root, with Node and npm installed:

```console
$ make lint
$ make test
```

Both install each service's dependencies first if they aren't there (`npm ci`), so they work on a clean checkout. Each takes well under two minutes.

- `make lint-api`, `make test-web` and so on run one service. So does `npm run lint` or `npm test` inside its directory.
- The API's database tests need a real PostgreSQL 16, named by `DATABASE_URL`. They work in a schema of their own and drop it afterwards, so they are safe to point at a development database. **Without `DATABASE_URL` they are skipped**, and the output says so: the rest still run.
- Nothing else needs to be running. The tests start what they need on free ports.

```console
$ DATABASE_URL=postgres://waypoint:<secret>@localhost:5432/waypoint make test
```

## Running it locally

We use Docker Compose:

```console
$ docker compose -f compose.original.yaml up --build
```

Then `http://localhost:3000`. The first build takes a while. If something doesn't come up, ask in `#waypoint-dev`: someone will know.

## Tools

| Tool | What it does |
| --- | --- |
| `tools/loadgen.sh [--rate RATE] [--duration SECONDS] BASE_URL` | Sends `GET /api/departures` requests across the seven terminals. `RATE` is `default`, `high`, or a number of requests a second. Prints the total, the failures and the success percentage at the end, and on Ctrl+C. A failure is any answer that isn't `2xx`, or no answer. More in [`tools/loadgen.README.md`](tools/loadgen.README.md) |
| `make events RATE=5` | Changes trip statuses `RATE` times a second through `POST /internal/trips/<id>/status`, which is what makes the API ask for notifications. Against Compose it calls `localhost:8080`. With `NAMESPACE=<namespace>` it port-forwards to the `api` Service in that Kubernetes namespace. Stops cleanly and says how many events it sent |
| `make gameday`, `make gameday-reveal`, `make gameday-reset` | The game day: breaks one thing in a running cluster without saying what, then tells you, then puts it back. Takes `NAMESPACE` |

`make` targets for the tools are defined in `tools/tools.mk`, which the `Makefile` includes.

## Sample data

The timetable is invented but shaped like the real one: seven terminals, about 700 departures a day between them, the same every day. Operators, passengers, booking references and phone numbers are all made up. The phone numbers share one invented block (`+23480100…`), and nothing here ever dials or texts a real number: outside production the worker sends to `mock-provider`.

## Your fork

On the Teleios DevOps path you work in your own fork of this repository, from Project 07 to Project 13.

1. On `https://github.com/teleios-community/waypoint`, choose **Fork**. Keep your own account as the owner and `waypoint` as the name. "Copy the `main` branch only" can stay ticked: `main` is the only branch. Then choose **Create fork**.
2. A new fork starts with issues switched off. In your fork's **Settings**, **General**, **Features**, tick **Issues**.
3. A new fork's workflows don't run until you allow them. Once your fork has a workflow, open its **Actions** tab and choose the button that enables them.
4. Every time you open a pull request, GitHub offers `teleios-community/waypoint` as the **base repository**. Change it to your own fork: your `main`, your checks and your environments are there, and the original repository doesn't accept pull requests from learners.

Don't use **Sync fork**: syncing can offer to discard your commits. If something you need is added here later, the project brief says how to get it.

## Licence

MIT. See [LICENSE](LICENSE).
