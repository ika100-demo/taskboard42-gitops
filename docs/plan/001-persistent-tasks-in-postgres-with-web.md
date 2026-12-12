---
plan_id: 001-persistent-tasks-in-postgres-with-web
spec: 001-persistent-tasks-in-postgres-with-web
feature: Persistent tasks in Postgres with a web task board
gitops_app: ika100-demo/taskboard42-gitops
status: draft
repos:
  - id: taskboard42-gitops
    shape: gitops-app
    summary: Postgres database for the API, two API replicas and API wiring of the web site in dev
    acs: [AC-001.1, AC-001.2, AC-001.3, AC-001.4, AC-001.6, AC-001.7]
    order: before-merge
    gitops:
      - {resource: postgres, type: database}
      - {uses: postgres, component: taskboard42-api}
      - {replicas: 2, component: taskboard42-api, instance: dev}
      - {env: {API_URL: 'http://taskboard42-api'}, component: taskboard42-web}
    depends_on: []
    done: false
  - id: taskboard42-api
    shape: service-python
    summary: Persist tasks in Postgres
    acs: [AC-001.1, AC-001.2, AC-001.6, AC-001.8]
    criteria:
      - "Given tasks \"A\" and \"B\" were created through `POST /tasks` against the database named by `DATABASE_URL`, when the service process is stopped and a new one is started against the same database, then `GET /tasks` answers 200 with both tasks with the same `id`, `title` and `due_date` they were created with, in creation order (system AC-001.1) (replaces AC-001.7)"
      - "Given an empty database without the service's tables, when the service starts, then it creates its schema by itself and `GET /tasks` answers 200 with `[]` and `POST /tasks` with a valid body answers 201, without any manual setup step (system AC-001.1)"
      - "Given two service instances use the same database, when a task is created through `POST /tasks` on one instance, then `GET /tasks` on the other instance contains it, and tasks created alternately through both instances are listed in the order they were created (system AC-001.2)"
      - "Given the database is unreachable, when a client sends `POST /tasks` with a valid body or `GET /tasks`, then the response is 503 with the JSON body `{\"detail\": \"storage unavailable\"}` within 5 seconds, no task is created, `GET /ready` answers 503 and `GET /health` still answers 200 (system AC-001.6)"
      - "Given the database became unreachable after tasks were stored, when it is reachable again, then without restarting the service `GET /ready` answers 200, `POST /tasks` answers 201 and `GET /tasks` returns every task stored before the outage (system AC-001.6)"
      - "Given the persistent store, when clients call `POST /tasks` and `GET /tasks` without credentials, then request bodies, the response fields `id`, `title`, `due_date`, the statuses 201, 200 and 422 naming `title` or `due_date`, the title rule (1 to 200 characters after trimming, stored trimmed) and the strict `YYYY-MM-DD` due date rule are the same as before, never 401 or 403 (system AC-001.8)"
    arguments: |
      Database settings come from DATABASE_URL and PG* (injected by `uses: postgres`); no other configuration.
      The in-memory TaskStore is replaced, not kept as a fallback. Tasks in memory at the switch are dropped (spec A2).
    depends_on: []
    done: false
  - id: taskboard42-web
    shape: web-nextjs
    summary: Task board home page with task list and create form
    acs: [AC-001.3, AC-001.4, AC-001.5, AC-001.7]
    criteria:
      - "Given `GET {API_URL}/tasks` answers 200 with tasks, when a person opens the home page `/`, then the page lists every task in the order the API returned them, each showing its `title` and its `due_date` as `YYYY-MM-DD`, and no date when `due_date` is null; the browser never calls the API directly, the site's server does (system AC-001.3)"
      - "Given `GET {API_URL}/tasks` answers 200 with `[]`, when a person opens the home page, then the page shows the text \"No tasks yet\" (system AC-001.3)"
      - "Given the home page is open, when a person enters the title \"Buy milk\" and picks the due date 2027-01-15 in the create form and submits it, then `POST {API_URL}/tasks` is sent with `{\"title\": \"Buy milk\", \"due_date\": \"2027-01-15\"}`, and on 201 the returned task appears at the end of the list without a manual reload and the form is cleared; with the due date left empty the request carries `\"due_date\": null` (system AC-001.4)"
      - "Given the home page is open, when a person submits a title that is empty, only whitespace, or longer than 200 characters after trimming, then no request is sent, a message next to the title field says what is wrong, the entered values stay in the form and the list is unchanged (system AC-001.5)"
      - "Given the API answers `POST /tasks` with 422 whose `detail` entry has `loc` ending in `title` or `due_date`, when the form was submitted, then a message is shown next to that field, the entered values stay in the form and the list is unchanged (system AC-001.5)"
      - "Given `GET {API_URL}/tasks` fails (connection refused, no answer within 5 seconds, 503 or any status the contract does not list), when a person opens the home page, then the page still loads and shows \"Tasks are unavailable right now. Please try again later.\" in place of the list, never a blank page or a raw error (system AC-001.7)"
      - "Given `POST {API_URL}/tasks` fails (connection refused, no answer within 5 seconds, 503 or any status the contract does not list), when a person submits the create form, then the message \"Tasks are unavailable right now. Please try again later.\" is shown next to the form, the entered values stay in the form and the list is unchanged (system AC-001.7)"
    arguments: |
      The API base URL is read from the environment variable API_URL (in the cluster http://taskboard42-api, set by the gitops entry).
      Calls to the API run on the Next.js server (server component / server action or route handler), since API_URL is an in-cluster address.
    depends_on: []
    done: false
gitops_pin:
  - service: taskboard42-api
    overlay: dev
    apply_after: taskboard42-api
    note: the persistent API replaces the in-memory one in dev as soon as its PR merges; the database exists by then
  - service: taskboard42-web
    overlay: dev
    apply_after: merge_of_all
    note: the board is pinned once the API it reads is persistent, so the dev smoke checks the whole flow
---

## taskboard42-gitops — Postgres database for the API, two API replicas and API wiring of the web site in dev

**Shape:** `gitops-app` · **Criteria:** AC-001.1, AC-001.2, AC-001.3, AC-001.4, AC-001.6, AC-001.7 · **Depends on:** []

The system declares no resource yet. The entry adds one Postgres database `postgres` (spec A1) and lets only `taskboard42-api` use it, which injects `DATABASE_URL` and `PG*`; that is the storage AC-001.1 and AC-001.6 are about. AC-001.2 is about two API instances, so dev runs `taskboard42-api` with 2 replicas, the value the spec states; the API's earlier single-replica restriction (its spec 001 note) goes away with shared storage. The web site gets `API_URL=http://taskboard42-api`, the in-cluster address of the API, which the page needs for AC-001.3, AC-001.4 and AC-001.7. Instances stay dev only (non-goal: no promotion).

The entry applies before the component PRs merge: the database must exist when the persistent API starts. Until the API PR merges, the in-memory API runs with two replicas in dev, whose lists can differ; dev tasks are dropped at the switch anyway (spec A2), so the window is accepted.

## taskboard42-api — Persist tasks in Postgres

**Shape:** `service-python` · **Criteria:** AC-001.1, AC-001.2, AC-001.6, AC-001.8 · **Depends on:** []

The API swaps its in-memory `TaskStore` for a Postgres-backed store behind the same create and list contract (AC-001.8 guard). It owns durability across restarts and replicas (AC-001.1, AC-001.2, which supersedes its own AC-001.7 "tasks lost on restart") and the outage behaviour: 503 `storage unavailable`, readiness not ready, recovery without restart (AC-001.6). It creates its schema at startup, because no other component and no manual step touches the database. Creation order must hold across instances, so the order comes from the database (a creation sequence or timestamp stored with each task), not from process memory.

## taskboard42-web — Task board home page with task list and create form

**Shape:** `web-nextjs` · **Criteria:** AC-001.3, AC-001.4, AC-001.5, AC-001.7 · **Depends on:** []

The fresh web site gets its first feature: the home page `/` with the task list and the create form together (spec A3), reading the tasks when opened (A8), in the API's order (A4). It checks the title rule before sending and offers a date picker, so an invalid date cannot be entered (A5); it still shows a 422 next to the field it names. Every API failure becomes the one unavailable message (AC-001.7, A7). It needs no `depends_on` on the API: it builds and tests against the contract below.

## Contract

Provider: `taskboard42-api`. Consumer: `taskboard42-web`, which calls the API only from its server at the base URL `API_URL` (`http://taskboard42-api` in the cluster). No authentication on either endpoint; no credentials or `Authorization` header are sent or required.

`POST /tasks`, body `application/json`:

| Field | Type | Rule |
|---|---|---|
| `title` | string, required | trimmed, then 1 to 200 characters; stored trimmed |
| `due_date` | string or null, optional | calendar date `YYYY-MM-DD` (no time, no zone); past dates accepted; absent = `null` |
| any other field (including `id`) | | ignored |

- `201` → `{"id": "<uuid4 string>", "title": "<trimmed title>", "due_date": "YYYY-MM-DD" | null}`; the task is stored durably before the answer.
- `422` → FastAPI's native validation body, nothing stored (see `### Errors`).
- `503` → `{"detail": "storage unavailable"}` when the database cannot be reached; nothing stored.

`GET /tasks`:

- `200` → JSON array of `{"id", "title", "due_date"}` objects, every stored task, in creation order (oldest first), unpaginated; `[]` when none.
- `503` → `{"detail": "storage unavailable"}` when the database cannot be reached.

Probes: `GET /health` answers 200 while the process runs, independent of the database; `GET /ready` answers 200 when the database answers a check query and 503 when it does not.

Data: one table of tasks in the database `postgres` (`id` text/uuid primary key, `title` text, `due_date` date nullable, a creation sequence or timestamp that defines the list order). The schema is created by the API at startup and is the API's private detail; no other component reads it.

### Rules

```yaml
rules:
  - id: title-required
    endpoint: POST /tasks
    field: title
    kind: required
    value: true
    code: missing
    provider: taskboard42-api
    consumers: [taskboard42-web]
  - id: title-min
    endpoint: POST /tasks
    field: title
    kind: min_length
    value: 1
    code: string_too_short
    provider: taskboard42-api
    consumers: [taskboard42-web]
  - id: title-max
    endpoint: POST /tasks
    field: title
    kind: max_length
    value: 200
    code: string_too_long
    provider: taskboard42-api
    consumers: [taskboard42-web]
```

The title lengths count after trimming surrounding whitespace, so a whitespace-only title fails `title-min`. `due_date` must be a real calendar date in exactly `YYYY-MM-DD` form (`"2027-02-30"`, `"tomorrow"`, `"2027-01-15T10:00:00"` and numbers answer 422 naming `due_date`); the web form produces it with a date picker, so it never sends another form, and sends `null` when the field is empty.

### Errors

`service-python` provider:

```yaml
errors:
  status: 422
  body: {list: detail, field: loc, rule: type, message: msg}
  unlisted: {message: "Tasks are unavailable right now. Please try again later."}
  shown: {taskboard42-web: fixed}
```

A 422 names the field in `loc` (`["body", "title"]` or `["body", "due_date"]`); the web site maps it by the last part of `loc` and shows its own English message next to that field (`shown: fixed`), keeping the entered values. A 503 `{"detail": "storage unavailable"}`, any status the contract does not list, a body that is not the listed JSON, a refused connection and a timeout are all treated alike by the web site: it shows "Tasks are unavailable right now. Please try again later." in place of the list (on `GET`) or next to the form (on `POST`), keeps the entered values, logs the status, and never renders a blank page or the raw response.

### Timeouts

- `taskboard42-web` → `GET /tasks` and `POST /tasks`: 5 seconds per request (connect plus answer), no retry; on timeout or refused connection the web site shows the unavailable message as in `### Errors`. A `POST` that timed out is not repeated automatically, so a slow API cannot create the task twice; the person may submit again.
- `taskboard42-api` → database: connect timeout 3 seconds, statement timeout 3 seconds; connections are taken from a pool that drops broken connections and reconnects on the next request, so the API recovers without a restart once the database is back. When the database is down or slow, `POST /tasks` and `GET /tasks` answer 503 `storage unavailable` within 5 seconds, so the web site's timeout is never the first to fire for a database outage.
- `GET /ready` checks the database with a 2 second timeout and answers 503 while it fails; Kubernetes then stops routing to that instance, and the web site's call finds no ready endpoint and gets a refused connection or timeout, which it treats the same way.

## gitops-app PR

The entry PR (`order: before-merge`) adds the `postgres` database resource, `uses: [postgres]` on `taskboard42-api`, `replicas: 2` for `taskboard42-api` in dev and `API_URL: http://taskboard42-api` on `taskboard42-web`, then runs `devbox run render`. It lands before the component PRs merge, so the database exists when the persistent API starts.

Pins (dev only, the one environment both components run in): `taskboard42-api` is pinned in dev as soon as its PR merges; `taskboard42-web` is pinned after both component PRs merged.

After Argo reconciles in dev, verify: the CloudNativePG cluster for `postgres` is healthy; both `taskboard42-api` pods are ready and their env holds `DATABASE_URL`; `GET /tasks` answers 200; a task created through the API is listed after `kubectl rollout restart` of the API (AC-001.1); the home page `http://taskboard42-web.taskboard42-dev.localhost` lists tasks or shows "No tasks yet" and creates a task from the form; the dev smoke runs of both components pass.
