# Changelog

All notable changes to Effort Tracker are documented here.

## [1.7.0] - 2026-12-02

Extension 1.7.0 and API 1.9.1.

### Added
- **Approvers may approve their own effort**, where a project turns it on in Project Settings › Options (off by
  default): where one person approves alone, they approve, send back and reopen their own periods as they do anyone
  else's ([Approvals](Approvals))

### Changed
- **Effort Approvals spans the page**, as the other pages do, with Approve selected at the far right; an empty tab keeps
  its table, headings and all, with its message inside
- **Project Settings and Organization Settings** are laid out alike: each subject in its own card, a field's label above
  it, a setting that depends on another set in under it, and the words say effort records. Empty Activity types and
  Users tabs say what will appear there ([Admin Guide](Admin-Guide), [Org Admin Guide](Org-Admin-Guide))
- **Organization Settings › Settings** saves each duration as soon as you change it; the Save button is gone
- **The API runs on .NET 10**, Microsoft's long-term support release, supported until November 2028

### Fixed
- **Hours typed with a decimal comma**, such as 1,5, are saved as 1.5 hours, and hours typed with a unit, such as 2h,
  are refused instead of saved as another amount
- **When stored data can't be read**, the page says so instead of showing no records or 0, and a work item's Completed
  Work is no longer set to 0
- **The API no longer stalls for up to two minutes** after a browser cancels a request
- **A paying organization is no longer marked cancelled** when Paddle can't be reached, and organizations past Paddle's
  first page of subscriptions are checked too
- **Project Settings › About** counts the people with effort also when it is the first tab opened
- **The public API's health check** reports the right build time

### Security
- **Tighter access checks**, from a code review: downloading effort records takes an administrator of the project or
  the organization, and reading the action log an organization administrator; an effort record is created in someone
  else's name only by an administrator; a project's import changes only that project's records; and a Paddle checkout
  changes only the organization it was made for

## [1.6.1] - 2026-11-28

Extension 1.6.1 and API 1.7.12.

### Fixed
- **Purge ALL** in Project Settings and Organization Settings also removes the purged projects' submitted and approved
  weeks and months, so a project made again under the same name starts clean; a purge with filters keeps them
- **Organization Settings › Settings** lets you change the two cache durations once their saved values have loaded, so
  Save no longer keeps the old values when you type too soon
- **The Sprints page's Effort tab** no longer reports a harmless browser notice as an error

## [1.6.0] - 2026-11-28

Extension 1.6.0 and API 1.7.11.

### Added
- **People by Days and Weeks** on the Sprints page's Effort tab: each person's effort per day or week against their
  capacity from Azure DevOps' Capacity page, a ✓ when it is met, the work item they spent the most on, days off as
  *Off* and a working day with nothing logged as 0:00; Billable and Not billable columns where billable is on; where each
  person sees only their own effort, members see only their own row ([Sprint View](Sprint-View))

### Changed
- **Access checks ask Azure DevOps fewer questions**: the caller is looked up once and remembered, so pages answer sooner

## [1.5.1] - 2026-11-26

Extension 1.5.1.

### Fixed
- **The Effort tab on a work item** says "1 entry", not "1 entries"
- **The Sprints page's Effort tab** says how to give a sprint without dates its start and end, instead of a bare line

## [1.5.0] - 2026-11-26

Extension 1.5.0 and API 1.7.10.

### Added
- **My Effort Records**: your own week as a grid and your month as a calendar; type a time in a cell, copy last week's
  rows, or add effort from a dialog ([My Effort Records](My-Effort-Records))
- **Add effort from a work item's menu** on queries, backlogs and boards
- **Approvals**: members submit a week or a month; approvers approve it or send it back; approved effort is locked and
  every decision is logged ([Approvals](Approvals))
- **Budgets**: effort against Azure DevOps' Original Estimate with pace, burndown and forecast, in Reports and on the
  work item's Summary ([Budgets](Budgets))
- **Sprint view**: an Effort tab on the Sprints page ([Sprint View](Sprint-View))
- **Dashboard widgets**: Hours this sprint, Time by person, Time by activity type and Budget ([Dashboard Widgets](Dashboard-Widgets))
- **Reports**: a Charts view, saved views (private or shared, with relative dates), bulk change, move and delete, and an
  Approval filter ([Reports Guide](Reports-Guide))
- **Power BI, Excel and Fabric**: an OData feed of the organization's effort records ([Power BI](Power-BI))

### Changed
- **Azure DevOps Services only**: the extension is no longer offered for Azure DevOps Server, where it never worked
- **The pages take Azure DevOps' look**: its theme colours, fonts and control sizes, in Light and Dark, and they work on a phone
- **Work item numbers are links** everywhere, and empty pages say what will appear there
- **Reports opens on the last 30 days**
- **Saving is faster** for someone who already holds a seat: the seat check no longer reads every record
- **The Quick Timer checks the seat limit when it starts**, not when it stops

### Security
- Administrator checks always ask Azure DevOps itself, and "own records only" can't be got round through another project
- OData filters that could fail the API are refused

## [1.4.5] - 2026-11-06

### Fixed
- **The nightly audit-log cleanup reports how many rows it deleted.** Its "Deleted N audit-log rows"
  line was logged as information, and the Application Insights SDK in the worker exports only warnings
  and errors, so the count never reached telemetry. The first unattended run (955 rows) could only be
  proven by comparing backups. That one line is now let through; every other information line stays out

## [1.4.4] - 2026-11-05

### Changed
- **Audit logs are deleted after 14 days.** Until now nothing ever removed them; rows went back to
  January. A nightly job (02:30 UTC, after the backup) deletes each organization's audit rows older than
  14 days. It only touches `{org}Logs` tables, and only rows carrying a log level, so time entries in
  `{org}EffortLogs` can never match
- **IP addresses are no longer collected.** The extension's log endpoint read `X-Forwarded-For`, a header
  that never reached it, so no IP was ever stored (0 of 213,977 rows), and two methods that would have
  stored one had no callers. All of it is removed, so the privacy notice can say it plainly

## [1.4.3] - 2026-11-05

### Changed
- **Telemetry keeps what's useful and drops the repeats, roughly 60% less of it.** Only 5% of what
  the API sent was request records and errors; the rest repeated them. The host now logs warnings
  and errors only (every request is still recorded), the per-function summary metrics and the
  CPU/memory counters are off (Azure's free platform metrics cover those), and the in-process
  records the Azure SDK wraps around each storage call are dropped, because the call itself is still
  recorded. A busy day now sits far below the log workspace's 0.2 GB daily cap, which used to be
  reachable at about 8,300 requests a day

## [1.4.2] - 2026-08-07

### Changed
- **Requests are cut off after two minutes instead of thirty.** `functionTimeout` was unset, so the
  platform default applied: four requests on 2026-08-06 ran the full 30 minutes before being killed,
  each holding an instance for the duration. No endpoint needs anything like that — the 99th
  percentile across all of them is under five seconds

### Added
- **The real caller is recovered from `CF-Connecting-IP` / `CF-IPCountry`** when the API is served
  through a proxy, so the client address in diagnostics stays the caller rather than the proxy. Does
  nothing when those headers are absent. Groundwork for putting the API behind a CDN; the headers are
  only trusted because the origin will accept traffic from nowhere else

## [1.4.1] - 2026-08-07

### Changed
- **Rate limiting now covers the extension's own endpoints, not just the public API.** The limiter
  only ever applied to `/api/v1/*`, which carries about 1,000 calls a month; everything the
  extension itself uses — activity types, project settings, timers, effort logs — had no limit at
  all, and that is ~99% of all traffic. Internal routes now draw on their own much larger
  allowance: **120 requests per minute per user** and **600 per minute per organization**, sized
  well above the busiest hour ever recorded (141/min across an entire organization). Normal use
  cannot reach them
- The check runs before the function body, so a refused request no longer pays for the Azure DevOps
  token validation call it would otherwise have made first

### Notes
- Public API limits are unchanged (30/min, 250/hour, 10 exports/hour), and a caller's public and
  internal allowances are counted separately — exhausting one does not affect the other
- Unauthenticated requests are still not rate limited: with no valid token there is no identity to
  count against. They are rejected in a few milliseconds by the existing auth check

## [1.4.0] - 2026-08-06

### Changed
- **The Quick Timer is now an optional work item form control, not a panel that appears by
  itself.** It used to be contributed as a form *group*, which Azure DevOps shows on every work item
  type by default — so it loaded, and made five API calls, every time anyone opened any work item,
  whether the team used it or not. That was the bulk of all API traffic. As a control it appears
  only where an administrator places it, so an organization that does not want it carries no cost
  for it at all — no panel, no empty header, no requests.
  **Existing installations must add it back**: *Organization Settings > Process > (an inherited
  process) > work item type > Layout > Add custom control > Effort Tracker*. Azure DevOps only
  allows this on inherited processes. Nothing is lost by waiting — the **Effort Tracker tab** is
  unaffected and needs no setup, so time can still be logged, started and stopped there

### Added
- **Reuse window** (project setting, default 10 minutes, maximum 1440). Project settings and
  activity types are read whenever a work item with the control is opened, but only change when an
  administrator edits them, so the extension reuses both for this long before asking again. `0`
  re-fetches every time. An administrator's own edits take effect immediately for them

### Fixed
- **A timer stopped somewhere else no longer leaves a Stop button that can never work.** Two copies
  of the control on one form, the same work item open in another tab, or an administrator stopping
  a timer all left the other views holding a timer the server no longer had. Pressing **Stop** there
  answered 404, which was read as "still running, try again" — so the button stayed forever. That
  copy now clears the timer, refreshes the total and says so. A genuine failure still keeps **Stop**
  on screen, because then the timer really is running
- **Starting a timer that is already running now catches up instead of reporting an error.** The
  timer the user wanted is running, so the control simply shows **Stop**
- **Conflicts are no longer all reported as subscription problems.** Any 409 from the API was
  rendered as "your organization already has an active subscription. Refresh this page and use
  Update Seats to change your seat count" — untrue and unactionable for someone pressing **Start**.
  Each endpoint's own message now reaches the user

### Performance
- Organization initialization now runs once per browser tab instead of once per work item view.
  On its own this removes roughly a fifth of all API requests, for every customer, with no
  configuration
- Project settings and activity types are reused rather than re-fetched per view, taking the
  steady-state cost of a placed control from five requests per view to two

## [1.3.0] - 2026-08-06

### Changed
- **Additional Project Administrators is now chosen by permission group, not by team.** The picker
  mirrors *Project Settings > Permissions*: the project's permission groups, Entra ID groups added
  to the project, and its teams. Teams have not been lost — a team *is* a group in Azure DevOps, so
  every team still appears. Each entry shows its qualified name (`[MyProject]\Release Leads`)
  because groups in different scopes can share a display name. Membership continues to be followed
  through nested groups, so an Entra group inside the chosen group counts

### Notes
- **Action needed on projects that used the old team setting.** The pre-groups team is no longer
  honoured, so members of that team lose their Effort Tracker administrator rights until a
  permission group is chosen. The team is still in the picker — selecting it restores exactly what
  was there before. Real Project Administrators and Organization Administrators are unaffected
- Clearing the setting is now explicit. The settings API distinguishes "no group" from "field not
  sent", so a client that predates the change cannot silently switch the feature off
- The internal `GET /api/project-teams` endpoint is replaced by `GET /api/project-groups`

## [1.2.0] - 2026-08-06

### Added
- **Billable default per project** - A **Billable default for new entries** setting (Yes / No,
  default Yes) next to the Billable feature toggle. It sets what the Billable control starts on for
  a new entry on the work item form, in Quick Add and when starting a timer. Editing an entry still
  shows the value saved with it, and entries already logged are untouched. The REST API and CSV
  import are deliberately unchanged: both still read a missing `billable` value as No
- **Public API — incremental sync filters** - `createdFrom` / `createdTo` and `updatedFrom` /
  `updatedTo` on `POST /v1/effortlogs/query` and `GET /v1/effortlogs/export`, plus `updatedAt` on
  every entry and as a `sortBy` value. Filtering on `dateFrom`/`dateTo` alone could never pick up an
  entry created or corrected today for a past date, so an integration that syncs by date period
  silently missed it. `updatedAt` covers creates and edits both, which makes it the value to keep as
  a watermark between runs. Ranges are half-open (`from` included, `to` excluded) so consecutive
  windows join without dropping or double-counting a row. An unreadable timestamp is answered with
  `400` naming the field rather than being ignored. Deletions are still not reported — see
  [Incremental syncs](Public-API#incremental-syncs) for how to reconcile them
- CSV export carries an `UpdatedAt` column, appended after `Billable` so existing column positions
  are unchanged

## [1.1.0] - 2026-08-03

### Added
- **Live Timers & Quick Add** - Start and stop a timer from the work item **Details** tab, or add an
  entry inline. A forgotten timer is closed automatically after the project's configured number of
  hours and annotated `Auto-closed by system`. Stopping a timer is allowed even for a deactivated
  account, so tracked time is never lost
- **Summary View** - Hours rolled up over a work item **and all of its children**, broken down by work
  item, team member and activity type
- **Billable Field** (optional, per project) - Checkbox on the entry form, filter in the Reports hub
  and in Purge, and a column in import/export. Projects with the feature off ignore the column on
  import instead of rejecting the file
- **Additional Project Administrators** - Nominate an Azure DevOps team whose members gain Effort
  Tracker administrator rights: see all records, edit others' entries, bypass Tracking Control
- **Tracking Control** - Lock entries older than N days, block future-dated entries, lock entries on
  work items closed longer than N hours, and auto-close running timers after N hours. Administrators
  bypass all locks
- **Active / Inactive seat management** - Deactivate a user to free their licensed seat and make the
  account read-only while keeping their history; reactivate when a seat is free. Reports and purge
  gained an "User Type" (all / active / inactive) filter
- **Organization cache settings** - Separate windows for administrator checks (default 1 minute) and
  Azure DevOps identifier lookups (default 60 minutes), each with its own immediate, cluster-wide
  reset
- **Public API**: `GET /v1/health` (unauthenticated build check); `billable` on entries and as a
  filter; `workItemIds`, `notes` and `userStatus` on export; `userId` and `active` on
  `stats/user-counts`

### Changed
- **Public API visibility** - The API now applies the same rules as the extension. With project
  context the project's data-visibility setting decides; without it, only Organization Administrators
  read the whole organization and everyone else reads their own entries. Previously any member's token
  could read every user's entries
- Purge filters users by identity rather than display name, so two people who share a name can be
  told apart
- Rate limit headers (`X-RateLimit-Remaining`, `X-RateLimit-Reset`) are returned on successful
  responses, not only on `429`
- Seat count cannot be set below 6 or below the number of active users
- Public API responses are produced from the published contract type, so the documented schema and the
  payload can no longer drift apart

### Fixed
- Administrators were treated as ordinary users in the work item panel on some Azure DevOps hosts —
  the panel sent the extension's own CDN origin as the Azure DevOps base URL
- A failed administrator lookup could be cached as "not an administrator" for the whole cache window
- An invalid token reported "service error" instead of saying the token was rejected
- Project export no longer includes the Billable column when the project has the feature off
- Blank Billable cells in an organization-level import are skipped instead of being stored as `false`

## [1.0.141] - 2026-05-29

### Added
- **Data Visibility Restriction** - Project Admins can now restrict non-admin users to only see their own effort logs
  - New "Options" tab in Project Admin Hub
  - Toggle: "Restrict data visibility to own records for non-admin users"
  - Applies to Work Item tab, Reports hub queries, and exports
  - Project Admins and Org Admins always see all data
  - Per-project setting (each project can have different rules)

### Fixed
- CORS duplicate header issue on export endpoint (Access-Control-Allow-Origin returned multiple values)

## [1.0.103] - 2025-12-28

### Changed
- Checkout success message now displays at top of License Management tab
- Improved message positioning for better visibility
- Website pricing page updated to direct users to extension for subscription management

---

## [1.0.102] - 2025-12-28

### Added
- Secure checkout endpoint (`POST /subscription/checkout`) - org ID from auth token
- Seat update endpoint (`POST /subscription/update-seats`) for modifying subscription quantities
- Portal endpoint (`POST /subscription/portal`) for customer portal access
- Seat management UI in Organization Admin License tab
- User grid pagination (25 records per page)
- Documentation link to GitHub Wiki across all pages

### Changed
- Production API URL: `https://efforttrackerapi.sinaware.com`
- Removed public API reference documentation
- Updated all documentation links to GitHub Wiki

### Security
- Organization ID now extracted from authenticated token, not request body
- Single subscription per organization enforced (prevents duplicate purchases)

- MINOR: New features (backward compatible)
- PATCH: Bug fixes

---

## Roadmap

The plan, with what is done and what is missing compared with 7pace Timetracker, lives in
[ROADMAP.md](../ROADMAP.md).
