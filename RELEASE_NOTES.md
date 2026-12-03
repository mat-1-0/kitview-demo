## 1.0.1 (2026-12-02)

### S6a: the header's mark as the tab icon and the shortcut icon (2026-12-02)

* The owner's request (D-045): the mark in the page's top left is also the tab's icon and the
  shortcuts' icon. `static/look/icon.svg` draws it with the header's geometry and look D's colours
  (light, and dark under `prefers-color-scheme: dark`); `index.html` links it in its `<head>`.
* `GET /favicon.ico` serves `static/look/kitview.ico` for browsers that ignore the SVG link, behind
  rule 8's guard like every path; `.ico` is served as `image/x-icon`.
* `static/look/kitview.ico` (16, 32, 48 and 256 px, PNG-compressed): the mark in the dark colours on
  a rounded tile of `#080b14`, for the desktop and Start menu shortcuts. The page does not use it.
* `tools/make_icon.py` (standard library only) writes both files from the mark's geometry;
  `--check` is the drift guard that `tests/test_icon.py` runs. `tests/design/test_static.py` skips
  the binary `.ico` when it reads the static files as text.

## 1.0.0 (2026-12-01)

### S5a: the kit text for the bus (2026-12-01)

* Proposal P-001 for agent-kit: the lines that tell a project's builders, mainline and conductor how
  to use the bus, a settings template with the deny rules of rules 4 and 5, a STOP check for a
  builder queue and the gate-wait marker for a gate script. Tests keep the proposal's text equal to
  tested copies, and the template equal to what the installer writes. It is applied to agent-kit
  only on the owner's yes.

### S3e part C: a held message says for whom (2026-12-01)

* The message log's status for a held message names who holds it: "held for the mainline" for the
  mainline, otherwise "held for <role>" (for example a request held for the conductor, its
  addressee). The status is said once, in the row; a refusal's reason stays on its own line.

### S3e part B: the message log shows the bus (2026-12-01)

* A bus message's log row shows its text, always as plain text, never as markup. A refused message
  shows its reason and no text. A builder's card shows its progress ("2/5" and its note). The bus
  line reads "last record n, m held" for a project with a bus and "no bus yet" for one without.
* After Pause all, the header's paused note and the Resume button take Pause all's red.

### S3e part A: the bus in the snapshot's messages (2026-12-01)

* A message held on the bus says for whom (`holder`, added within snapshot schema 2). The recorded
  kit day now holds a small bus (a delivered message, a held request, a refusal, a progress record),
  and the old schema 1 contract file is gone.

### S3d part B: the bus costs nothing while it is unchanged (2026-12-01)

* While a project's `bus.jsonl` is unchanged, the view keeps what it derived from the records
  (claims, holds, progress and the newest 200 messages) and works out only the names and the
  claims' `stale` again at each refresh (A-004.P2-F2). The performance gate now includes a bus of
  6,000 records in one project.

### S3d part A: one answer for a stale claim; the whole history at first sight (2026-12-01)

* The page and the bus server now judge a claim stale with one function over every live session,
  so a claim held by a live session of another project is no longer shown as stale (A-004.P2-F4).
* When the view first reads a bus, it reads the last 4 MiB, the server's own history, so older
  holds and claims are counted after a start (A-004.P2-F3).

### S4b part B: switching the bus on in a project (2026-12-01)

* `scripts\install.py --project <folder>` (run with the release folder's interpreter) writes the
  project's `.mcp.json` entry for `kitbus`, the two hooks and the deny rules of rules 4 and 5 into
  its `.claude\settings.json`, and creates `<project>-agent-target\bus\`. It keeps a record of what
  it added in `<agent target>\kitview-install.json`; `--remove` undoes exactly that, keeps a bus
  that holds records, and never touches a STOP file. It refuses a folder that is not a release, a
  worktree, and `kitview` itself, and warns when the project names no mainline or conductor.
* The deny rules' path form (`//c/...`) was checked against Claude Code in a temporary project:
  writes into the bus folder and the release folder, and edits of the project's settings, were
  denied.

### S4a-F: the STOP check fails closed (2026-12-01)

* When the hook cannot check the STOP file (for example a permission error), it treats STOP as
  present: the four read tools still run, any other tool is refused with a reason naming the
  error and a `stop_unreadable` line in `hook.log` (D-034).

### S4b part A: the installer's core (2026-12-01)

* `src/kitview/install/`: the release folder's checks (`tree\src` and `venv`, a 3.12 interpreter,
  named `...\kitview-target\release\<version>`, outside every checkout and worktree, plain path
  characters), the hook commands and the `kitbus` server entry built from the bus's entry points
  under `<release>/tree`, and the merge into a project's `.claude\settings.json` (the two hooks,
  rule 4's and rule 5's deny rules) and `.mcp.json`, with an unmerge that removes exactly what one
  merge added. Nothing writes files yet: `scripts\install.py` is S4b part B.

### S3c: A-004 phase 2's server fixes (2026-12-01)

* A refused `bus_claim` names the file's holder as `bus_read` names a sender: the role of a
  `main` holder, `b:<agent_id>` for a subagent, `unverified` (spec 3.4, "a second claim returns
  the holder's name"; D-033). The bus record keeps the key.
* Four guards that had no failing test now have one (A-004.P2-F5 a to d): a finished builder
  whose worktree remains loses its claim; the Roster passes `placed` and the config's join cache;
  `bus_read` answers `more` while bytes remain without mail; the unread count is 0 for a damaged
  position with nothing after it. The standard-library-only check covers `kitview.bus.roster` and
  `kitview.readers.bus`.

### S4a part B: Pause all and Resume (2026-12-01)

* Pause all writes `STOP` in the agent target of every watched project; Resume (the view token,
  asked once) removes them. A project without an agent target folder is skipped, never created;
  a failed write is listed and the rest are still done (the page says "Pause failed for: ...").
  An existing `STOP` is kept. These are the only files the view writes (rule 8).
* The header shows the paused state with Resume, read from `GET /api/pause` at each snapshot, so
  a reload keeps it. With part A's hook, a paused project's agents can only read until Resume.

### S4a part A: the hook scripts (2026-12-01)

* `src/kitview/hooks/pre_tool.py`: under `STOP` only `Read`, `Glob`, `Grep` and
  `mcp__kitbus__bus_read` run; any other tool call is refused (exit 2, the reason on stderr, a
  `hook.log` line). Otherwise it creates the caller's read position at first sight and writes the
  ticket for a `kitbus` call. `post_tool.py` adds a nudge when the caller has unread bus mail.
  Nothing registers them yet: the installer (S4b) does.

### S2g: the owner's look answers and the week figure (2026-12-01)

* L1: when the graph is drawn below a scale of 0.9, labels grow so they stay at 9 px on screen
  (owner-approved, spec 3.2).
* L2: builders with no transcript that do not fit the middle orbit are gathered into one node
  ("14 builders, no transcript found") that lists them on click (owner-approved, spec 3.2).
* K1: a card shows its tool calls whenever the node has them, whatever its state.
* X5: a Usage line that names "all models" carries the week figure, as one naming the week does
  (D-032), so the strip shows the week again for such lines.

### S3b: the `kitbus` server and the bus on the page (2026-12-01)

* `src/kitview/bus/server.py`: the `kitbus` stdio MCP server with its five tools (`bus_post`,
  `bus_read`, `bus_claim`, `bus_release`, `bus_progress`), none with a sender argument; the sender
  comes from the pre-tool hook's ticket, else the call is marked unverified (D-019 §6). Messages to
  a queued Codex stage are held for the mainline. `src/kitview/bus/roster.py` builds each call's
  roster from the view's readers.
* When a read position is damaged, the unread count is at least 1 if unread records lie before the
  tail it scans (D-031).
* Snapshot `schema: 2`: `readers/bus.py` reads each project's bus. The snapshot carries bus
  messages beside the transcripts' (held until settled, then delivered or refused; text scrubbed,
  none on refusals), each project's bus (last `seq`, held count, claims with `stale`) and each agent's
  progress (`no_progress` when the bus has none); the page's bus binding reads the new object.
  `tests/contract/snapshot_v2.json` and the golden files changed with it.

### S3f: A-004 phase 1's fixes on the bus (2026-12-01)

* A claim held by a verified agent that is neither a session's main agent nor a builder the roster
  shows goes stale after 120 s, so a builder that finished long ago no longer keeps its claim
  (A-004.F1, D-029).
* Bus roles come from the STATE.md "Sessions" bullet's name only, and a session id the registry
  places in another project gives no role here; `role_of` and `project_roles` take the join cache's
  path and the registry's placements (F2).
* Role mail and held mail reach only a session's main agent; a subagent whose type shares a
  session's role name gets its own and `all` mail only, and settles no hold (F3).
* `store.read_after` is the one reader of the offset hint and never reads the whole file;
  the unread count reads at most 1 MiB after the position and reports at least 1 when more remains
  (F4). Three rule tests are tighter (F5); `ARCHITECTURE.md` lists the bus's known limits (F7).

### GF1: the gate-fixer for S3q's findings (2026-12-01)

* Gate 5 allows the running interpreter's own folders (`sys.base_prefix`, the venv) in the run
  logs, as it allows kitview's build folders, so a gate 6 traceback no longer fails an `-Agent` run;
  tracked files are scanned as before.
* The look layout check waits for the strip's six tiles to have a box before it measures (a guard
  on the light-theme flake of S3q's run 3, whose cause was not found).

### S3q: gate evidence and margins (2026-12-01)

* `scripts\verify.ps1` keeps the RESULT line and `test-output`'s text files in the run log, so the
  next run no longer clears them (A-003.F2); `scripts\probe.ps1` tees a hand run into `logs\`.
* Gate 6 writes the machine's CPU load over its 60 s window (`GetSystemTimes`) beside the server's
  figure, and the gate line carries it; the warm-build timing test gets a floor of
  `2 x base + 5 ms` (A-003.F3). Gate 6's event-stream listener ends quietly when the server stops,
  so its transport error is no longer charged to the next test.
* Under `-Agent`, a gate 6 budget failure is reported and the run goes on to gate 5 (D-028
  decision 4); without `-Agent` it still fails.
* `tests/conftest.py` stops the session at start when `basetemp` is too long for the kit day's
  deepest path, naming the length and the limit (A-003.F5).

### S3r: the real-data check and the kit day in the real shapes (2026-12-01)

* `scripts\realdata.ps1` with `scripts/realdata_check.py` (A-003.F1, W13): the snapshot on the real
  root, held in memory; one printed line of the exit code, counts, time and four invariants (no
  exception; no time after `now`; a week figure when a Usage line exists; no Missing code the kit
  day's golden files never hold), never content. Outside the gates; run at every stage close that
  touches a reader, the snapshot or the page. `tests/test_realdata_check.py`.
* `tests/test_fixture_times.py`: no kit-day file holds a time later than its stamp, apart from
  times ahead by nature (resets); `tests/kitday.py` stamps each file no earlier than its newest
  written time.
* The kit day's Usage lines and queue cells in the survey's real shapes (`ARCHITECTURE.md`
  "Sources", "Variants of the shapes"): the strip's week figure in the golden files goes from 12 to
  22 %, alpha's line is dated by its time of day (X4's shape), cubeworld gets a Usage line.

### S3a: the bus store and routing (2026-12-01)

* `src/kitview/bus/store.py` (S3a-1), the one parser and writer of the bus (D-019 §1 to §3, §6, §7,
  §9, §10): `bus.jsonl` records of `schema` 1, appended under an operating-system lock with a 2 s
  timeout (`busy`), a torn last line skipped, a newer schema never written over; read positions,
  call tickets, `count_unread`, `audit_folder`; nothing is appended while `STOP` exists. Standard
  library only.
* `routing.py` and `limits.py` (S3a-2; D-019 §4, §5, §8): every `to` form and its refusals,
  `request` held every time, held for the mainline or the conductor by addressee, Codex stages held
  for the mainline, settling a hold, claims with their stale rule, progress, what `bus_read`
  selects (the conductor's feed: every message), 20 posts an hour, 2,048 bytes, the 7th message
  between two agents with no worktree change paused with an alert to the conductor. `role_of` reads
  STATE.md "Sessions" through the join.
* Rules 1, 2, 3 and 6 tested (`tests/bus/test_rules.py`, `test_store*.py`), each failing with its
  guard removed; 165 bus tests. No server yet (S3b).
* The WIP-point trial's hook, `scripts/agents/wip_point.py`, with `tests/test_wip_point.py`
  (D-027 decision 3; not yet registered).

