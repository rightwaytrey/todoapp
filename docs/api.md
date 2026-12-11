# TaskMaster API contract (v1)

*Written 2026-09-02 by the planner so the server and the client can be built in
parallel. Both sides build to this. If you must change it, change this file
first and say so in your report.*

The server is a thin HTTP layer over the `task` CLI on the home server
(docs/design.md D1). It listens on `0.0.0.0:8101`, JSON everywhere, base path `/api`.

**Time.** The server's zone is `America/Chicago`. Instants (`*_at`, `entry`,
`modified`, `end`) are ISO-8601 with offset. The `due` field is a **local
wall-clock string** in one of two shapes, and the shape is meaningful
(design.md D3):

- `"YYYY-MM-DD"` — date-only (Taskwarrior local midnight). Digest only, no ping.
- `"YYYY-MM-DDTHH:MM"` — clocked. `pa remind` pings when it comes due.

The server decides the shape on the way out: a due whose local time is exactly
00:00:00 is date-only. On the way in the client sends the same two shapes.

**Access.** Requests from any client address outside loopback or
`100.64.0.0/10` (the tailnet) get `403 {"error":"forbidden"}` before anything
else runs. If the env var `TASKMASTER_TOKEN` is set, every path except
`/health` also requires `Authorization: Bearer <token>` (`401` otherwise). If it
is unset, no auth. CORS: allow any origin, methods `GET,POST,PUT,PATCH,DELETE,
OPTIONS`, headers `Authorization, Content-Type, If-None-Match`, expose `ETag`
— the app runs at `capacitor://localhost` and the dev browser at
`http://localhost:*`.

**Errors.** `{"error": "<machine_code>", "detail": "<human text>"}` with a
4xx/5xx. Codes: `bad_request` (400), `unauthorized` (401), `forbidden` (403),
`not_found` (404), `invalid_request` (422, with `detail` naming the field),
`task_failed` (502 — the `task` CLI returned non-zero; `detail` carries its
stderr, trimmed — **or its stdout when stderr is empty**, because Taskwarrior
3.4.2 prints user-facing errors on stdout: `task <uuid> done` on a completed
task exits 1 with "…is neither pending nor waiting." on stdout and nothing on
stderr, so stderr alone would leave `detail` empty exactly when it matters).
A body key the server does not know is **ignored**, not rejected — the contract
lists what is accepted and never promised to refuse anything else.

## Health

`GET /health` → `200 {"ok": true, "version": "0.1.0", "time": <iso>, "tz":
"America/Chicago", "task_version": "3.4.2", "pending": <int>}`.
Unauthenticated even when a token is configured. `ok` is false (still 200) if
`task` cannot be run; then `task_version` is null and `detail` says why.

## Meta

`GET /api/meta` → `{"projects": [..], "tags": [..], "priorities": ["H","M","L"],
"tz": "America/Chicago", "now": <iso>}`.

`projects`: the union of `personal, work, claude, fun, inbox` (the `pa`
projects, always present, in that order) and every other project name in use
on any task, sorted after them. `tags`: user tags in use on pending tasks,
minus the reserved maintenance tags (below), sorted.

## Tasks

### The Task object

```
{
  "uuid":        "a96ce075-…",
  "description": "water the plants",    // may contain newlines
  "status":      "pending" | "completed" | "deleted" | "waiting" | "recurring",
  "project":     "personal" | null,
  "priority":    "H" | "M" | "L" | null,
  "due":         "2026-09-03" | "2026-09-03T14:30" | null,   // local, see Time
  "due_at":      "2026-09-03T00:00:00-05:00" | null,          // the same instant
  "tags":        ["claude"],            // user tags, reserved tags stripped
  "annotations": [{"entry": <iso>, "text": "claude: looked into it"}],
  "recur":       "daily" | null,        // the TEMPLATE's schedule, read through
                                        // `parent` — see Recurrence, round 5
  "until":       "2026-12-01" | null,   // likewise
  "parent":      "62c4db7e-…" | null,
  "group":       "overdue"|"today"|"upcoming"|"none",   // round 5
  "order":       1500 | null,           // the manual-order UDA; round 5
  "depends":     ["<uuid>", …],         // may be empty
  "blocked":     false,                 // true when any dependency is still pending
  "urgency":     13.48,
  "entry":       <iso>,
  "modified":    <iso>,
  "end":         <iso> | null           // completion time; Taskwarrior also
                                        // sets it on delete, and it is passed
                                        // through for deleted tasks too
}
```

**Reserved tags** `today`, `overdue`, `due` are maintained by `pa retag` for
the old phone filter. The server strips them from every `tags` array it returns
and ignores them in every `tags` array it receives; the client never sees them.
`next`, `nocal`, `nocolor`, `nonag` are ordinary Taskwarrior special tags and
pass through.

`id` (Taskwarrior's renumbering integer) is deliberately absent. Everything is
addressed by `uuid`.

### List

`GET /api/tasks` → `200 [<Task>]`.
`?status=pending` (default) → every pending task, no filter, no context
(`rc.context=none`), recurring **templates** excluded (they are
`status:recurring`; their instances are pending and included). ~~Sorted by
`urgency` desc — the client regroups anyway.~~ **Superseded in round 5:** the
pending half comes out in display order, and each task carries `group` and
`order`. See "Ordering moves to the server" below.
`?status=completed` → tasks completed in the last 30 days, newest `end` first,
capped at 200.
`?status=all` → both, pending first.

Responds with an `ETag` (a hash of the body). A request with a matching
`If-None-Match` gets `304` and no body. The client polls this every 30 s while
visible, so this is what keeps that cheap.

### Create

`POST /api/tasks` `{"description": "call bob", "project"?: string|null,
"priority"?: "H"|"M"|"L"|null, "due"?: string|null, "tags"?: [string]}`
→ `201 <Task>`.

`description` is required, trimmed, non-empty. It is passed to `task add` after
`--`, so text like `due:tomorrow` inside it stays literal. `project` matches
`^[A-Za-z0-9_.-]{1,40}$`; `tags` entries match `^[A-Za-z0-9_]{1,40}$` (reserved
ones dropped silently); `due` must be one of the two shapes above. Anything
else is `422 invalid_request` naming the field. Omitted fields are simply not
set.

### Read one

`GET /api/tasks/{uuid}` → `200 <Task>` or `404`. Any status, including deleted.

### Update

`PATCH /api/tasks/{uuid}` — any subset of `description, project, priority, due,
tags` → `200 <Task>`.

Same validation as create. `null` **clears** the field (`project:`, `priority:`,
`due:` in Taskwarrior terms); an omitted field is untouched. `tags` is the full
replacement set of user tags: the server diffs it against the task's current
non-reserved tags and applies `+x` / `-y` — reserved tags are never touched.
`description` is passed after `--`.

`description` and `tags` are the two exceptions to the null rule and reject
`null` with `422`: Taskwarrior has no empty-description task (`modify -- ""` is
a silent no-op), and `tags` is a replacement set, so `[]` is how it is cleared.

### Complete / un-complete

`POST /api/tasks/{uuid}/done` → `200 <Task>` (status `completed`, `end` set).
Runs `task <uuid> done`. On a recurring instance Taskwarrior spawns the next
instance itself; the client sees it on the next list. **One tick settles a
recurring series through today (2026-12-10):** every *other* pending instance
of the same template due on or before today's date (or on or before the ticked
one's, when that is later) is **deleted** in the same request — a daily chore
that slipped N days is N+1 pending rows, and ticking one used to surface the
next overdue copy in its place, on the widget and the Tasks screen alike.
Deleted rather than completed: the missed days were missed. Later instances
(tomorrow's) are untouched, `undone` restores only the ticked instance, and a
replayed `done` on an already-completed task clears nothing. **Idempotent**: on a task
that is already `completed` the server skips the command and returns the task
as it stands, so a write replayed from the offline queue (design.md D6) settles
instead of raising. (`task done` on a completed task exits 1.)

`POST /api/tasks/{uuid}/undone` → `200 <Task>` (status `pending`, `end` null).
Runs `task <uuid> modify status:pending` (verified: clears `end`). `409
{"error":"conflict"}` if the task is not `completed`.

### Delete

`DELETE /api/tasks/{uuid}` → `204`. Runs `task <uuid> delete` (confirmation
off). Taskwarrior keeps the record with `status: deleted`; `GET /api/tasks/{uuid}`
still returns it. Idempotent — a second `DELETE` is another `204`. `404` if the
uuid does not exist at all.

A `{uuid}` path parameter that is not a full 36-character uuid is `404` on every
route. It is not pedantry: the value is used as a Taskwarrior *filter*, and
`task status:pending modify project:x` would rewrite every pending task, so
anything that is not an exact uuid is refused before it reaches an argv slot.
Partial uuids are refused too — Taskwarrior would prefix-match them.

### Annotate

`POST /api/tasks/{uuid}/annotations` `{"text": "…"}` → `200 <Task>`. Trimmed,
non-empty. Runs `task <uuid> annotate -- <text>`.

## How the server runs `task`

Every invocation is
`task rc.confirmation=off rc.recurrence.confirmation=off rc.context=none
rc.verbose=nothing <filter…> <command> <args…>` (with `rc.verbose=new-uuid` for
`add`, whose stdout is then `Created task <uuid>.`), argv only, never a shell,
serialised behind one lock and run off the event loop. Filters address tasks by
uuid, never by integer id. `TASKRC`/`TASKDATA` come from the environment so the
tests can point at a throwaway data dir with `hooks=off`; production runs with
the user's real `~/.taskrc`, hooks on — those hooks are what fire `pa-pushnow`
and keep the Scriptable widget live (design.md D1).

Dates out: Taskwarrior exports `YYYYMMDDTHHMMSSZ` (UTC); convert to
`America/Chicago` to build `due`/`due_at`. Dates in: pass `due:YYYY-MM-DD` or
`due:YYYY-MM-DDTHH:MM` verbatim — Taskwarrior reads both as local time
(verified: `due:2026-09-05T14:30` → `20260905T193000Z` in CDT).

## Canonical order (design.md D8)

Both clients show pending tasks in this order and nothing else decides it:

1. **Group**: overdue, today, upcoming, no date — as `www/index.html`'s
   `groupOf()` defines them (date part of `due` vs the local date; a clocked due
   today is overdue once its time has passed; a date-only due today is not).
2. Within a group, by the string key
   `<date> + "T" + (<HH:MM> or "99:99") + <prio> + <uuid>` where `<date>` is the
   `due` date part (`""` for no date), the time is `99:99` for a date-only due
   so it sorts after every clocked due of that day, and `<prio>` is
   `0` for H, `1` for M, `2` for L, `3` for none.
3. The **no date** group alone sorts by `urgency` descending first, then the
   same key, because there is no date to lead with.

The server keeps returning `urgency` order; the clients sort. The widget shows
only the overdue and today groups, in exactly this order, so its rows are the
top of the app's list.

## App bundle updates (design.md D11)

*This is not our contract — it is `@capgo/capacitor-updater`'s, as **8.51.15**
actually implements it (the version in `package-lock.json`). Every claim below
was read out of `node_modules/@capgo/capacitor-updater/ios/Sources/
CapacitorUpdaterPlugin/` on 2026-09-04 and is cited to a line. Re-read it after
a plugin upgrade; the protocol is undocumented and has changed before.*

These endpoints are for the **native shell**, not the client. Nothing in
`www/index.html` calls them; the plugin does, from Swift, at each cold launch.

### The check

`POST /api/app/update` → always **200**. A failed update check must never look
like a broken app: the phone keeps the bundle it has and asks again next launch.

**Request** — `InfoObject.toParameters()` (`CapgoUpdater.swift:1018`), a flat
JSON object. Every field is optional and the server reads four:

| Field | What it is | Used for |
|---|---|---|
| `app_id` | `org.rightwaytrey.taskmaster` | refuse another app |
| `version_name` | the **bundle** the phone is running | "up to date" |
| `version_build` | the **native** version | `min_native` gating |
| `device_id` | per-install uuid | the log line, nothing else |

`platform`, `version_code`, `version_os`, `plugin_version`, `is_emulator`,
`is_prod`, `install_source`, `custom_id`, `channel`, `defaultChannel`, `key_id`
are also sent and ignored here.

Two traps in those two version fields:

- `version_name` is the bundle version (`2026.0904.1`) — **except** on a shell
  that has never taken an update, where `getBundleInfo(id:)` returns the native
  marketing version instead (`CapgoUpdater.swift:3397`), so a fresh install
  reports `"1.0.7"`, not `"builtin"`. Two namespaces share one field, which is
  why bundle versions are date-shaped and can never collide with `1.0.<n>`.
- `version_build` is `CFBundleShortVersionString` = `MARKETING_VERSION` =
  `1.0.<run number>` (`CapacitorUpdaterPlugin.swift:268`), the number the
  Settings screen shows as **Build**. Not `CFBundleVersion`, which arrives
  separately as `version_code`.

The body is parsed leniently — a malformed one is treated as `{}` rather than
answered with a 422, because a 422 here is an update check that looks like a
broken app.

**Response, when a bundle is offered** — exactly these three keys:

```json
{"version": "2026.0904.1",
 "url": "http://HOST:8101/api/app/bundles/www-2026.0904.1.zip",
 "checksum": "e4f331ef…"}
```

`checksum` is the SHA-256 of the zip, lowercase hex; the plugin verifies it
before installing. `url` is absolute — the app runs at `capacitor://localhost`,
where a relative URL would resolve against the app itself — and comes from
`TASKMASTER_BUNDLE_BASE` (or `TASKMASTER_PUBLIC_BASE`), which **must name the
same host as the `updateUrl` compiled into the shell**. It has **no default in
code**, because it is the user's own host name and this repo is public
(design.md D4): unset, there is no absolute URL to offer, so every check is
answered `{"message": "no bundle published", "kind": "up_to_date"}` and a
warning goes to the journal. Nothing else may appear in an offer: a `message` key
alongside them is read by the plugin as "there is nothing to do".

**Response, when no bundle is offered** — exactly these two keys:

```json
{"message": "no bundle published", "kind": "up_to_date"}
```

`kind` is not optional. `backgroundDownload()` routes a response to its
no-update handler only when `error` or `kind` is non-empty
(`CapacitorUpdaterPlugin.swift:4290`); a bare `{"message": …}` falls through to
`URL(string: res.url)` with an empty url, logs `Error no url or wrong format`
and counts a failed download — once per launch, on a healthy phone. The three
values it recognises are `up_to_date`, `blocked` and `failed`; anything else
normalises to `failed` (`normalizedUpdateResponseKind`, `:4106`), and `failed`
fires the `downloadFailed` listener.

The cases, in the order they are decided:

| Condition | `message` | `kind` |
|---|---|---|
| `app_id` is some other app | `unknown app` | `failed` |
| no manifest, or an unusable one | `no bundle published` | `up_to_date` |
| `version_name` is the published version | `up to date` | `up_to_date` |
| `version_build` < the manifest's `min_native` | `needs native 1.0.9` | `blocked` |
| the manifest names a zip that is not on disk | `bundle file missing` | `failed` |
| otherwise | *(an offer, see above)* | |

"No manifest" is `up_to_date`, not `failed`, and that is deliberate: an empty
bundles directory is this server's normal resting state — nothing is published
until it should be — and `failed` would log an error and fire `downloadFailed`
on every launch of an app with nothing wrong with it.

`min_native` compares the leading numeric parts (`1.0.12` → `(1, 0, 12)`). A
`version_build` that will not parse yields `()`, which sorts below everything,
so an unreadable shell is treated as too old and withheld from — the safe
direction.

### The status view

`GET /api/app/update` → `{"published": false, "bundles_dir": …}`, or
`{"published": true, "version", "checksum", "min_native", "published_at",
"notes", "url", "bytes", "available", "bundles_dir"}`. For `scripts/ship_web.sh`
and for a human; deliberately a different shape from the POST so it can never be
mistaken for an offer.

### The download

`GET /api/app/bundles/www-<version>.zip` → the zip, `application/zip`,
`Cache-Control: public, max-age=31536000, immutable` (a version's bytes never
change; publishing writes a new version). Any other filename is
`404 {"error":"not_found"}` — the name must match `www-<version>.zip` with
`<version>` in `[0-9A-Za-z][0-9A-Za-z.+_-]{0,31}`, which spells no separator and
no `..`, and the resolved path's parent is re-checked against the bundles
directory so a symlink planted inside it cannot lead out.

The zip has `index.html` **at its root**, not under a `www/` directory.

### Bundles on disk

`server/bundles/` by default (`TASKMASTER_BUNDLES_DIR`), gitignored, written by
`scripts/publish_bundle.py`, which also maintains `manifest.json`:

```json
{"version": "2026.0904.1", "file": "www-2026.0904.1.zip",
 "checksum": "e4f331ef…", "bytes": 29943,
 "published": "2026-09-04T17:38:00Z", "notes": "…", "min_native": "1.0.9"}
```

`version` and `checksum` are re-validated on every read; an absent, unparseable
or invalid manifest reads as "no bundle published" rather than an error, so one
bad file cannot turn every launch into a failed check.

### Access — one gate here, not two

The **address allowlist applies in full**: these paths answer only loopback and
`100.64.0.0/10`, like everything else.

The **bearer token does not**, and that is not a choice. @capgo/capacitor-updater
8.51.15 has no way to send an `Authorization` header — its only request builder
sets `User-Agent`, `Accept` and `Content-Type` (`CapgoUpdater.swift:207`
`createRequest`) and there is no config key for headers. With `TASKMASTER_TOKEN`
set and these paths gated, every check would 401, the plugin would log
`getLatest failed` once per launch, and the symptom would be "live updates just
don't work" with nothing pointing at the token. So `app/middleware.py` exempts
`/api/app/update` and `/api/app/bundles/` from the token, and only the token.
What they expose to something already on the tailnet is a zip of
`www/index.html` — the same file already inside the app binary, no secrets in
it.

## Preferences, ordering, recurrence, categories, widget (round 5, 2026-09-04)

*Planner's contract. Server, client and widget build to this; whoever must
deviate edits this section first and says so.*

### Preferences — `GET /api/prefs`, `PUT /api/prefs`

One JSON document, stored by the server at `$TASKMASTER_PREFS`
(default `~/.config/taskmaster/prefs.json`, atomic writes). `PUT` replaces the
whole document (validated; unknown keys dropped; 422 names the field).
Defaults apply for anything missing:

```
{
  "categories": { "order": ["personal","work","claude","fun","inbox"], "hidden": [] },
  "chips":      { "order": ["p:personal","p:work","p:claude","p:fun","p:inbox","t:claude","t:alert"],
                  "hidden": [] },                 // "p:<category>" | "t:<tag>"; unknown ones are ignored
  "sort":       { "mode": "due",                   // "due" | "priority" | "urgency" | "manual"
                  "group_by": "due" },             // "due" | "category" — how the phone's list is sectioned (round 7)
  "widget":     { "groups": ["overdue","today"],   // any of overdue,today,upcoming,none
                  "upcoming_days": 7,              // when "upcoming" is in groups
                  "category": null,                // null = all, else one category name
                  "rows": { "small": 3, "medium": 5, "large": 12 },
                  "show_category": false }
}
```

### Ordering moves to the server

`GET /api/tasks` (pending) now returns tasks **already in display order** and
each Task gains `"group": "overdue"|"today"|"upcoming"|"none"` (the client's
`groupOf()` rule, evaluated in the server's zone) and `"order": number|null`
(a Taskwarrior numeric UDA `order`, see below). Display order within a group:

- `sort.mode = "due"` (default): the canonical key from "Canonical order".
- `"priority"`: priority H>M>L>none first, then the canonical key.
- `"urgency"`: Taskwarrior `urgency` desc, then uuid.
- `"manual"`: tasks with `order` set first, ascending; the rest by the canonical key.
In every mode a non-null `order` wins inside its group when the mode is
`manual`; the other modes ignore it. Clients render in the order received and
only re-sort locally for optimistic rows (same rules, best effort).

`PATCH /api/tasks/{uuid}` accepts `"order": number|null`. Drag-to-reorder sends
the moved task a midpoint between its new neighbours' `order` values (the
client assigns 1000-spaced integers to a group the first time it is reordered,
one PATCH per task that changed). The UDA is declared in the user's `.taskrc`
(`uda.order.type=numeric`, `uda.order.label=Order`) — the server's install
script adds it if missing; tests declare it in their temp taskrc.

> **Added by the server, 2026-09-04 — `order` is refused when the UDA is not
> declared.** `PATCH {"order": …}` (a number *or* `null`) answers
> `409 {"error":"conflict"}` naming the two `.taskrc` lines, unless
> `task _get rc.uda.order.type` is non-empty. Verified on 3.4.2: with the UDA
> undeclared, `task <uuid> modify order:1500` exits **0** and sets the task's
> **description** to `"order:1500"` — the token is not an attribute Taskwarrior
> knows, so it falls through to the text — and `modify order:` sets it to
> `"order:"`. One drag would shred a screenful of real tasks, so the write is
> refused rather than attempted.
>
> An integral `order` comes back as an integer (`1500`, not `1500.0`).
> Taskwarrior is not consistent about which it exports for the same value, so
> the server normalises; a drag midpoint (`1250.5`) stays a float.

### Recurrence

Task gains `"until": "YYYY-MM-DD"|null`. `PATCH` accepts
`"recur": string|null` — one of `daily`, `weekdays`, `weekly`, `biweekly`,
`monthly`, `yearly`, or any Taskwarrior period Taskwarrior accepts — and
`"until": "YYYY-MM-DD"|null`. Semantics, all verified against the real `task`
in the tests:

- On a recurring **instance** (`parent` set): the change is applied to the
  parent template (`task <parent> modify recur:… until:…`); the response is the
  instance re-read. ~~(`recur` on instances mirrors the template)~~ — **it does
  not**, see the note below.
- On a plain pending task with a `due`: `recur:<value>` turns it into a
  template; Taskwarrior then spawns the first instance. The response is the
  **first instance** (status pending, `parent` set), and the client should
  replace the task it had with it. Without a `due` → 422 `invalid_request`
  ("recurrence needs a due date").
- `recur: null` on an instance = stop repeating: the parent template is
  deleted (`task <parent> delete`, confirmation off) and the current instance is
  kept as a plain task (~~`modify parent: recur: imask:` as far as Taskwarrior
  allows~~ — see below; the answer is "none of it"). ~~Other pending instances
  of that template are deleted with the template.~~ — they are not, and
  ~~on `recurrence.limit=1` there is only ever one~~ — there are **two**:
  3.4.2 keeps the *next* instance pending beside the current one (verified
  2026-10-08, pinned by `test_taskwarrior_keeps_tomorrows_instance_pending_too`),
  and a series that has slipped a day has three. `/api/tasks` lists them all;
  only the widget feed collapses them (round 10, below).

> **Server's findings on Taskwarrior 3.4.2, 2026-09-04.** All of this was run
> against the real binary in a throwaway data dir and is pinned by
> `server/tests/test_recurrence.py`; the tests fail if a Taskwarrior upgrade
> changes any of it.
>
> **1. `recur`/`until` on an instance are a snapshot, not a mirror.** After
> `task <template> modify recur:weekly until:2026-12-01`, the pending instance
> still exports `recur:daily` and no `until` at all. Reading them off the
> instance would show the user the schedule they had just replaced, so **the
> server reports `recur` and `until` from the parent template** (one extra
> `status:recurring` export per response, and only when some row has a
> `parent`).
>
> **2. Stopping cannot be spelled on the instance.**
> - `task <instance> modify recur:` → exit 2, *"You cannot remove the recurrence
>   from a recurring task."* `task import` with the field stripped out hits the
>   same check and is refused too.
> - `task <instance> modify parent:` → exit 0, and it is **harmful**: the
>   instance is promoted to a live `status:recurring` template and immediately
>   spawns a *fresh* instance. The row the user asked to keep leaves the pending
>   list; the series they asked to stop carries on.
> - `task <instance> modify imask:` → exit 0, and changes nothing that matters.
>
> So **"stop repeating" is `task <parent> delete` and nothing else.** That is
> enough: the surviving instance never spawns another (completing it produces
> nothing — verified), which is the behaviour the user asked for.
>
> **3. What remains, and what the API does about it.** In Taskwarrior's own
> records the stopped instance keeps `recur:daily` and a `parent` pointing at
> the now-deleted template, permanently. Since that state is unreachable and
> means nothing, **the server reports an instance whose template is gone as a
> plain task**: `recur`, `until` and `parent` all come back `null`. Without
> that, "stop repeating" would appear to do nothing — the row would say it
> repeats forever. A terminal `task <uuid> info` still shows the residue.
>
> **4. Deleting the template leaves other pending instances alone** (exit 0,
> instance untouched). With `recurrence.limit=1` — the default, and what this
> box runs — Taskwarrior only ever materialises one instance ahead, so in
> practice there is exactly one and it is the one being kept.
>
> **5. Starting again on a stopped task needs the parent cleared.**
> `modify recur:weekly` on a task that still carries a dead `parent` writes the
> field and spawns nothing, because a task with a `parent` is an instance, not
> a template. So the promotion path sends `parent: imask: recur:<value>`
> together, and that does produce a template and an instance. The response is
> the new instance, exactly as for a plain task.
>
> **6. `recur` without a `due`** exits 2 (*"You cannot specify a recurring task
> without a due date."*). The server checks first and answers the `422` the
> contract names. A `due` sent in the same PATCH counts.
>
> **7. An unsupported period** (`recur:bogusly`) exits 2 with *"The duration
> value 'bogusly' is not supported."*, which surfaces as the usual
> `502 task_failed` carrying the CLI's own words — the contract's "any
> Taskwarrior period Taskwarrior accepts" is enforced by Taskwarrior. The
> server only checks the token is `^[A-Za-z0-9]{1,20}$` before it reaches argv.
>
> **Periods are case-sensitive in both directions and the server folds
> neither.** `P1M` and `P10D` (ISO-8601) are accepted while `p1m` is not;
> `weekly`, `daily`, `weekdays`, `biweekly`, `monthly`, `yearly`, `3days` and
> `2w` are accepted while `Weekly` is not. Lower-casing would break the ISO
> forms and upper-casing would break the named ones, so the string is passed
> through exactly as sent. Clients should send the lower-case named periods.
>
> **9. `until` in the past** is accepted and does what it says: Taskwarrior
> spawns the instance and then reaps it, so the `200` describes a task that is
> gone by the next `GET /api/tasks`. Not guarded — "repeat until yesterday" is
> a coherent thing to have asked for — and the client refreshes after every
> write anyway (design.md D6), so the row does not linger.
>
> **8. `recur: null` addressed at a template itself** (not something the phone
> can reach — templates are in no list) deletes that template.

### Categories

`GET /api/meta` gains `"categories": [{name, count, hidden}]` in prefs order
(hidden ones included, flagged), followed by in-use categories not in the
order list. `count` is **pending** tasks — it is the number the filter chip
shows (design.md D9) — so a category only completed tasks use is listed with
`count: 0` rather than dropped. `projects` is unchanged, for the round-4
clients still reading it.

`POST /api/categories/rename` `{"from","to"}` → `204`
(~~`task project:<from> modify project:<to>`~~ — see below — over all
non-deleted tasks, bulk confirmation off; prefs order/hidden renamed too).
`POST /api/categories/delete` `{"name", "move_to": string|null}` → `204`
(tasks move to `move_to` or lose their category; removed from prefs).
Names match `^[A-Za-z0-9_.-]{1,40}$`. `move_to` equal to `name` is `422`.

> **Server's findings, 2026-09-04.** The command in the line above is not safe
> as written; the server runs
> `task rc.bulk=0 status.not:deleted project.is:<from> modify project:<to>`.
> Three reasons, all verified on 3.4.2:
>
> - **`project.is:`, not `project:`.** Taskwarrior attribute filters are
>   **prefix matches**: `task project:work modify project:job` also renames
>   `workshop` and `work.sub`. On the real database that is silent data loss.
> - **`rc.bulk=0`.** `rc.confirmation=off` does *not* cover the bulk prompt.
>   Over five tasks the modify asks *"Modify task 1 …? (yes/no/all/quit)"*,
>   reads EOF, prints "Task not modified." and exits **1** having changed
>   nothing — with the server's usual flags and no other clue than the exit
>   code.
> - **Count first.** With no matching task the modify exits 1 with empty
>   output, which would surface as a `502` whose `detail` is the empty string.
>   Renaming a category nobody has used yet is not an error — the prefs rename
>   is the point of the call — so a match count decides whether to run it.
>
> Renaming also moves the `p:<name>` filter chips and `widget.category`; a
> chip or a widget filter pointing at a category that no longer exists shows an
> empty screen with nothing to explain it. Deleting removes them (the widget
> filter follows `move_to`, or clears).

### Widget feed — `GET /api/widget`

The server applies `prefs.widget` and returns what the widget draws, nothing
else: `{"updated": iso, "total": int, "rows": [{uuid, text, due, overdue,
group, category}]}` — `due` is the label ("overdue" | "today" | "2:30 pm" |
"Thu Sep 4" | ""), `text` is the description flattened to one line, rows are
already in display order and limited to `prefs.widget.rows.large` (the widget
truncates further per family using the caps, which the response echoes as
`"caps": {"small": 3, "medium": 5, "large": 12}` — a separate key, since
`rows` is the array). Same allowlist/token rules as
`/api/tasks`. The widget stops sorting or classifying anything.

`category` is the row's category **only when `prefs.widget.show_category` is
true**, and `""` otherwise: the widget draws it whenever the string is
non-empty and has no other way to read the pref. An uncategorised task is `""`
either way.

`total` is the count **behind** the `rows.large` cap — what "+N more" counts up
to. `updated` is the server's clock, local with offset.

The `upcoming` window is a **date** comparison, like everything else that
touches `due` (design.md D3): `upcoming_days: 7` means "on or before the date
seven days from today", so a task due at 09:00 on the seventh day is in for the
whole of that day rather than falling out at lunchtime. It bounds only the
`upcoming` group; `overdue`, `today` and `none` are unaffected by it.

Labels in full, matching the client's `dueLabel()`: `""` (no due), `"overdue"`,
`"today"` (date-only today), `"2:30 pm"` (clocked today, still to come),
`"Tomorrow"` / `"Tomorrow · 2:30 pm"`, `"Thu Sep 10"` (date-only, weekday
carried), `"Sep 12 · 2:30 pm"` (clocked, weekday dropped so the row stays one
line), and `"Sat Jan 2, 2027"` once the year differs.

**One row per recurring series (2026-10-08, round 10).** Taskwarrior keeps
tomorrow's instance of a daily task pending next to today's (see the
Recurrence note), so with `upcoming` enabled the widget drew "feed cats"
twice, and three times once it had slipped a day. The feed now keeps only the
**earliest pending instance** of each template (`parent`) and drops the rest
before the group/horizon/category filters run, so `total` counts the series
once. A recurring instance is also **never sent under `upcoming`** (only
`overdue` / `today`): ticking today's instance must not surface tomorrow's,
which is what the first cut did an hour after shipping. Plain tasks and
orphaned instances (template deleted) are unaffected, and `/api/tasks` is
**not** collapsed — every pending task stays on the Tasks screen.

### Widget grouping by category (2026-09-04, round 6)

`prefs.widget.group_by`: `"due"` (default) | `"category"`. `GET /api/widget`
echoes it as top-level `"group_by"`. With `"category"`, rows are ordered by
category — `prefs.categories.order` first, then other categories
alphabetically (case-folded, raw name as tie-break), tasks with no category last under the name `""` — and within a
category in the normal display order; every row carries `category` regardless
of `show_category`. The widget draws a small header before the first row of
each category run (no-category rows get the header "No category") and counts
each header as roughly half a row against the family's cap. With `"due"`
nothing changes from round 5. (Client-side only: with the All chip lit the widget also
draws each run in a small outlined box and charges its header a little more
— design.md D18. Nothing on the wire changes.)

### List grouping by category (2026-09-14, round 7)

*Planner's contract, written before either side changed. From "have categories
be rearrangeable … in the Tasks list".*

`prefs.sort` gains **`group_by`**: `"due"` (default, and what every client
before round 7 does — the Overdue / Today / Upcoming / No date sections) or
`"category"`. Anything else is `422 invalid_request` naming the field; a
missing key reads as `"due"`. Nothing else in the contract moves: `GET
/api/tasks` still returns the pending half already sorted (design.md D8/D14),
and the widget's own `widget.group_by` stays a separate setting.

Under `"category"` the phone draws **one section per category**, in
`prefs.categories.order`, then the categories the user has never arranged
alphabetically (case-folded, raw name as tie-break — the same bands as
`category_key()` in `server/app/routers/widget.py`), then **No category**
last. Inside a section the rows keep the order the server sent; the client
does not re-sort. A row still shows its due label and its overdue colour, so
nothing the due grouping said is lost, only where it sits.

**The section headers drag.** Dropping one writes the *whole*
`categories.order` back through `PUT /api/prefs` — the list on screen, hidden
ones included in their current place — exactly what Settings → Categories'
arrows and drag write, so there is one order and the widget's category runs
follow it at their next refresh. The **No category** section is pinned last
and does not drag. Manual task ordering (`sort.mode: "manual"`) keeps working
inside a section: the midpoint rule is applied between the row's new
neighbours in that section, and `order` is still one global number.

### Widget category chips (2026-09-14, round 8)

*Planner's contract, written before either side changed. From "how about
filters for categories for the widget too" → "chips on the widget".*

**`GET /api/widget` gains two top-level keys.** `"category"`: the filter in
force — `prefs.widget.category`, `null` for all — echoed so the widget can
draw the active chip without a second request. `"categories"`: the chips to
offer, in order: every category in `prefs.categories.order` that is not in
`prefs.categories.hidden`, then the in-use categories not in the order list
alphabetically (case-folded, raw name as tie-break — `category_key()`'s
bands), hidden ones excluded — the widget is a picker here, and a hidden
category is one the user took out of the pickers. The active category is
always included, hidden or not, so the chip that is lit can always be seen
and un-lit. Categories with no pending task are still listed: a chip that
answers "Nothing due 🎉" is honest, and a row that reshuffles as tasks
complete is not. The widget draws as many as fit its family and always the
active one.

**`POST /api/widget/category`** `{"category": string|null}` → `204`. Sets
`prefs.widget.category` and nothing else, with the same validation as
`PUT /api/prefs` (`^[A-Za-z0-9_.-]{1,40}$` or `null`; anything else `422
invalid_request` naming `category`), the same atomic write (design.md D15).
Why a dedicated call and not GET + PUT of the document from Swift: the
extension gets one intent and one shot at the network, and a client that
re-sends the whole document is a client that can silently drop keys it was
not built to know (D15's "unknown keys are dropped" then cuts the wrong way).
Same allowlist/token gate as everything else. WidgetKit reloads the timeline
when the intent returns; the next `GET /api/widget` is the account of record.

Nothing else moves: rename and delete already move `widget.category`
(Categories, above), and the phone's Settings → Widget → Category shows the
same value the chips set.

### Two users, a shared store (2026-10-08, round 9)

*Planner's contract, written before either side changed. From "let's think
about multiple users and how we can share tasks and categories between
users" → "private plus shared, her phone is on the tailnet". design.md D19 has
the reasoning; this section is the wire.*

**Who is calling is decided by the client address**, never by a header. The
env file (`~/.config/taskmaster/env`, outside the repo) carries

```
TASKMASTER_USERS="trey=100.64.1.2,100.64.1.3;partner=100.64.1.9"
```

`name=addr[,addr…]` entries separated by `;`. Names match
`^[a-z][a-z0-9_]{0,15}$`; `shared` is reserved. **The first entry is the
default user**, whose private store is the ambient `TASKRC`/`TASKDATA` the
server has always run against (`~/.task`, the hooks, `pa` — all unchanged).
An address in the map is that user, loopback included; loopback and any
address not in the map resolve to the default user, so a box with the
variable unset, or a phone not yet mapped, sees exactly what it sees today. With the variable unset there is no shared store at all and the
server is single-user, byte for byte as before. Why the address and not a
token: the widget sends no `Authorization` header and the updater cannot
(Access, above), and D4 already trusts the tailnet address as the gate.

**Stores.** Each non-default user gets `$TASKMASTER_STORES/<name>/`
(default `~/.local/share/taskmaster`) holding `taskrc`, `data/` and
`prefs.json`; the shared store is `$TASKMASTER_STORES/shared/` holding
`taskrc`, `data/` and `categories.json`. The server writes any missing
`taskrc` at startup — `data.location`, `hooks=off`, the `order` UDA — and
passes `TASKRC`/`TASKDATA` to the `task` child for that store exactly as the
tests do, with `rc.hooks=off` on the argv as well. 3.4.2 looks for hooks
under `TASKDATA`, and those stores have none, so nothing in them reaches
`pa-pushnow`, retag or the Scriptable feed. The default user's prefs stay at
`$TASKMASTER_PREFS`. A malformed map — a bad name, `shared`, a non-address,
one address under two names, a name twice — **stops the service from
starting** and says why in the journal: a lenient parse would quietly make her
phone an unmapped address, which is you.

**The Task object gains `"shared": true|false`** — which store it lives in;
always present, `false` throughout in single-user mode, so the client sees one
shape. Likewise `categories[].shared` in meta.

**`GET /api/tasks`** returns the caller's private store and the shared store
merged: pending half sorted by the canonical order across both (`order` is a
plain number, so manual midpoints work across the merge), `group` as before,
completed half the last 30 days across both. The ETag is over the merged
body. **`GET /api/widget`** is the same merge under the caller's own prefs.

**Every uuid path** (`GET`/`PATCH`/`DELETE /api/tasks/{uuid}`, `/done`,
`/undone`, `/annotate`) resolves the uuid in the caller's private store
first, then the shared store. A uuid that is in neither — including one in
*another* user's private store — is `404`, never `403`. If the same uuid is
found in both (a move that failed between its import and its purge, below),
the shared copy wins and the stale private one is purged on the spot.

**`POST /api/tasks`** goes to the shared store when `project` is a shared
category, else to the caller's private store. A task with no category is
private. There is no `shared` field on Create or Update: the category *is* the
sharing decision (design.md D19).

**`PATCH` of `project` across the boundary moves the task** — private to
shared when the new category is shared, shared to private when it is not —
with the uuid, annotations, tags, due, priority and `order` intact. Verified
on 3.4.2 in a throwaway pair of stores: `task export` → `task import` in the
other store keeps the uuid and every field; `task <uuid> delete` then
`task <uuid> purge` leaves the source with no record of it; the same uuid can
be imported back later. The import reads the JSON on stdin (`task import
-`), argv-only; the new `project` is written into the imported record, so the
move and the category change are one step. Order of operations is import,
delete, purge; a failure after the import is a `502` whose detail says so,
and the duplicate resolves itself at the next lookup (above). **Refused with
`422`** naming `project`: a template, or an instance whose template is still
live, because its siblings and template would stay behind. An instance whose
repeating was stopped is already reported as plain (`parent: null`) and
moves like any other task (verified: it imports and spawns nothing).
`depends` is carried as-is; a dependency uuid the destination store cannot
see reads as not blocked.

**`GET /api/meta`** gains `"user": "<name>"` — who the server thinks is
calling, so Settings can say so; **`null` in single-user mode**, which is how
the client knows to hide Share / Make private — and `"shared": true|false` on each entry
of `categories`. `categories` counts pending tasks across the caller's two
stores; the shared ones are listed even with no task, from `categories.json`,
because an empty shared category must survive being created. `projects` is
the pa five (default user only; the other user is not offered them), then the
caller's in-use categories, then the shared ones. `tags` is the union.

**Shared categories.** `categories.json` in the shared store is
`{"categories": ["groceries", …]}`, atomic writes like prefs. A category
name means one thing on the box: it is either in that list, or it is private
to whoever uses it. Two users may both have a private `work`; nobody may have
a private category whose name is in the shared list, because the name would
resolve to the shared one.

- **`POST /api/categories/share`** `{"name"}` → `204`. Adds `name` to the
  list and moves every non-deleted task of the caller's with that category
  into the shared store (the same export/import/purge, bulk; recurring ones
  are left behind and the response is still `204` — the count moved is in
  the `X-Moved` header and the count left behind in `X-Left`, so the client
  can say "3 moved, 1 recurring left private"; both are integer strings on
  every `204`, zero included, and both are in CORS `expose_headers` beside
  `ETag`, or the app at `capacitor://localhost` cannot read them). The name
  goes into `categories.json` only after the move succeeds, so a share that
  dies halfway is simply retried. `409 conflict` if another user has a non-deleted private task in
  a category of that name: sharing would publish their tasks without asking
  them. Already shared → `204`, nothing moved. Single-user mode → `409`
  "no users configured".
- **`POST /api/categories/unshare`** `{"name"}` → `204`. Moves every task in
  that shared category into the **caller's** private store and removes the
  name from the list and from every user's `prefs` (order, hidden, chips,
  `widget.category`). Recurring tasks stay in the shared store and are
  counted in `X-Left`. The other user loses sight of those tasks; it is a
  household, and the alternative — splitting a category by who typed each
  row — is the thing D19 rules out. Not shared → `204`, `X-Moved: 0`.
- **`rename`** of a shared category runs in the shared store, renames it in
  `categories.json` and in every user's prefs. Renaming a *private* category
  **to a shared name**, or a shared one to a name any user holds privately,
  is `409 conflict` — rename stays a rename; share/unshare is how a name
  crosses the line.
- **`delete`** of a shared category: `move_to` must be a shared category or
  `null` (`422` naming `move_to` otherwise); tasks move inside the shared
  store; every user's prefs are updated. Of a private one: unchanged, the
  caller's prefs only — except that `move_to` naming a shared category is
  `409 conflict`, the rename rule again.

**Prefs are per user** (`GET`/`PUT /api/prefs`, `POST /api/widget/category`):
the same document, the same validation, the caller's file. Order, hidden
and chips may name shared categories; each user arranges them their own way.
A non-default user's document **defaults to an empty `categories.order` and
`chips.order`**: the five `pa` names in the class defaults are the default
user's vocabulary, and walking them for her would put zero-count chips she
never made on her screen.

**The client.** A shared category is marked wherever a category is offered
or shown — the picker in the sheet, the chip row, the section headers, the
Settings → Categories list — so that choosing it is visibly choosing to
publish the task. Settings → Categories gains **Share** / **Make private**
beside Rename and Delete, confirm-first, naming the count that will move.
Settings shows `meta.user`. An optimistic add into a shared category renders
`shared: true` from the meta list before the server answers (D6). Nothing
else in the client moves; the widget's Swift is untouched.

**`/health`** is unchanged: `pending` counts the default store. Nothing
here is reachable without passing the address allowlist first, as before.

**Shipping.** Server: the env line plus `systemctl --user restart
taskmaster-api`; **set the map before her phone installs**, or an unmapped
phone is the default user and sees your list. Client: a bundle (D11). No
native change. `pa` is untouched and does not read the shared store: no
reminders and no `+claude` dispatch for shared tasks (D19, by choice).
