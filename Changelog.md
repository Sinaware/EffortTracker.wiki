# Changelog

All notable changes to Effort Tracker are documented here.

## [API 1.16.9] - 2026-12-12

API 1.16.9; the extension stays 1.8.1.

### Removed
- **The way back past the org-id switch**: the API no longer reads the `OrganizationTablesById` setting and has no
  "switched off" path, which copied each organization's data back to the tables of its shortened name. Nothing changes
  for people: every organization seen since 2026-12-11 is on its id's tables, and one not seen since is still copied
  at its first request.

## [API 1.16.8] - 2026-12-12

API 1.16.8; the extension stays 1.8.1.

### Fixed
- **A moment's fault in Azure DevOps refused calls as if their sign-in were bad**: every call's sign-in is checked with
  Azure DevOps, and a server error there was answered 401. It is now asked once more half a second later, and if it
  fails again the call is answered 503 with `Retry-After` (try again), which the pages repeat for reads; a save says to
  try again

## [1.8.1] - 2026-12-11

Extension 1.8.1; the API stays 1.16.7.

### Fixed
- **A page went on failing after Azure DevOps stopped taking its sign-in**, until it was opened again, and the error it
  logged was lost with it: a request refused that way (401) is now sent once more with a new token

## [1.8.0] - 2026-12-11

Extension 1.8.0 and API 1.16.7.

### Added
- **Log effort for a team member:** the work item tab, as the first of its fields, and a work item's ⋯ menu's Add effort
  have a Person field for administrators and, while approvals are on, approvers; the organization's log keeps who logged
  it. My Effort Records holds your own records only and has none ([User Guide](User-Guide),
  [My Effort Records](My-Effort-Records))
- **Approval by a specific approver:** Project Settings' **Who approves a submission** is anyone in the approvers group,
  as before, or a specific approver the member picks beside Submit, the last pick first; approvers see only what was
  sent to them, and administrators among the approvers see whom, filter by approver and reassign ([Approvals](Approvals))
- **The Pivot View by work item:** Rows switch between Person › Area › Type and Person › Work item › Type, each work
  item with its title; saved views keep the choice ([Reports Guide](Reports-Guide))
- **Effort Approvals' Show entries shows each work item's title** after its number, the entries and their titles at once
  ([Approvals](Approvals))
- **Purge by dates** in Project Settings and Organization Settings: From and To, both days purged, alone or with the
  other filters ([Admin Guide](Admin-Guide), [Org Admin Guide](Org-Admin-Guide))
- **Reports' List View has an Approval column** where approval of effort is on ([Approvals](Approvals))

### Changed
- **A renamed project keeps its effort records and settings**, and a new project given an old name starts empty: the
  extension sends the project's id with its name ([Troubleshooting](Troubleshooting)) (API 1.16.0)
- **A personal access token can only read**: the public API and the Power BI feed work as before; a change sent with a PAT
  is refused (403 `PAT_READ_ONLY`) and is made in Effort Tracker in Azure DevOps ([Public API](Public-API)) (API 1.16.0)
- **The Power BI feed with `$orderby`, `$skip`, `$top` or `$count`** refuses more than 100,000 matching records, saying to
  refresh without them ([Power BI](Power-BI)) (API 1.16.0)
- **A seat that can't be counted just now** asks to try again rather than count too few seats; Budgets over large trees
  read only their work items (API 1.16.0)
- **A timer closed automatically after its maximum duration** isn't saved when it would be its owner's first record
  and no seat is free, as **Stop** already did; the organization's log notes the dropped time ([Licensing](Licensing))
- **Each organization's data is kept under its Azure DevOps id** rather than its shortened name, so two organizations
  whose names shorten alike never share data. It is copied once, at the organization's first visit after the update; a
  page opened while a large organization's data is copied may ask to try again in a minute ([Troubleshooting](Troubleshooting))
- **Effort Approvals shows one week or month at a time**, with ‹ › to step and a People filter of one person or all;
  periods waiting from other weeks or months are named under the list and listed by Show them, so a visit stays quick however long the
  project's history ([Approvals](Approvals))
- **Switching approval between weekly and monthly** takes effect from this month's 1st: the admin first sees how many
  periods it takes back, and their people submit those days again in the new kind; the week across the 1st keeps its
  earlier days and earlier periods stay as they were ([Approvals](Approvals))
- **A report reads at most 50,000 records**, the latest, and says so; Download holds them all. The public API's query
  does the same, with `cappedFrom` ([Reports Guide](Reports-Guide), [Public API](Public-API))
- **Reports' filter choices** come from the records in the report's dates
- **The OData feed reads each record once per refresh**, going on where each page stopped ([Power BI](Power-BI))
- **Organization statistics** are counted in one read
- **Reads by one person or by dates stay quick however large the organization's history** (My Effort Records,
  submitting a week or month, Reports, exports, the public API, the Power BI feed): they come from an index of the
  effort records by person and by month, kept with every change and built on its own within minutes of the first such
  read (API 1.11.0)
- **Pages answer a little sooner**: the API no longer asks storage to make its tables before every use; a table is made
  when a call first finds it missing (API 1.11.0)
- **Counts stay quick however large the organization's history**: Organization statistics, the user and activity type
  counts, the people, areas and types offered by the admin pages' filters and widgets' settings, and the public API's
  stats come from counts kept with every change. After an import or purge, and before the first count, they are read
  from the records until the next count, which runs on its own within minutes; Organization Settings says which, and
  **Count again** asks for a new count ([Org Admin Guide](Org-Admin-Guide)) (API 1.12.0)
- **A renamed person** is offered under their newest name in the filters, as the public API's user counts already did
  (API 1.12.0)
- **Reports' next pages and sorts answer sooner however many records the report holds**: the List View, the public
  API's query and the Power BI feed with `$orderby`, `$skip`, `$top` or `$count` read their dates once and page from that
  read until a record changes; the people lists of the admin pages and the older filter requests come from the kept
  counts (API 1.13.0)

### Fixed
- **A purge of some 100,000 records said it failed** while it went on deleting: past Cloudflare's 100 seconds. It now
  deletes eight batches of records at a time (API 1.16.4)
- **Project and Organization Settings said Access denied to an administrator** when Azure DevOps didn't answer: they ask
  once more, then say the permissions couldn't be checked, with Reload (Dev 0.0.207)
- **A dashboard widget's preview could say "Widget failed to load"** when a setting was changed just after its settings
  panel opened: the widget now takes the change once it has started (Dev 0.0.208)
- **Records saved by the Quick Timer, its automatic close or an import** carried the organization's shortened name,
  which the public API, the CSV export and the Power BI feed show; they carry its name, as records added on the pages do
- **Approve selected** approved ticked rows a filter or another tab had hidden: it approves only the ticked rows shown,
  and says how many
- **A purge with a half-typed date** covered every date: the page asks to finish or clear the date, and the
  confirmation names all the purge covers
- **Re-importing an export** lost quotes in notes and refused a note with a line break; an import took a work item
  number with letters after it as the number alone
- **The Person field** opens faster, says while it loads and when it couldn't load, and says that someone in a team only
  through a group isn't listed
- **Reports:** the Charts table and the Pivot by work item show a page at a time, with every work item's title; the
  Pivot keeps the Work item ID and Notes filters in view and cuts long titles; choosing no saved view goes back to
  Person rows; the filters' choices always match the dates queried
- **A sprint's burndown** counted effort logged before the sprint started and after it ended
- **My Effort Records** shows which days are locked and why, and says so when effort was added for someone else
- **Approvals:** the "more waiting" line shows only on Waiting, stepping to another period says it's loading, and
  Reassign offers only people the save accepts
- **Settings pages:** Previous and Next are readable in Dark; the people list says while it loads and when it
  couldn't load; Organization Settings clears all of a purge's filters after it; disabled fields look disabled; a
  failed read of the settings says so
- **The work item's Summary** says when it couldn't load, with Try again; every work item number in it is a link
- **Your own effort records and timers carry your Azure DevOps name** (the custom name if an administrator set one),
  whatever the browser sends; a record logged for someone else keeps the person chosen
- **Who approves in a project** is listed only to those who pick an approver there, its administrators and approvers;
  a project that restricts data to own user shows only you in the older tabs' people list too
- **An error gives a reference to quote to support** instead of the storage service's own text
- **A cancellation deactivates nobody** while the organization's own subscription is past due or paused
- **Every organization keeps up with its subscription** as their number grows: the hourly check reads Paddle once, not
  once an organization
- **Big imports ran out of time** and saved part of the file without saying how much: an import now goes in parts of
  1,000 effort records, each written in batches, so tens of thousands import in seconds. A part that fails says how
  far the import got, and importing the same file again adds the rest without adding the saved ones twice
  ([Troubleshooting](Troubleshooting))
- **A closed sprint's burndown** on the Sprints page ran on to today, its ideal line dropping early on the long axis: it
  now ends on the sprint's last day, with no Today line or forecast
- **My Effort Records' Week after a day opened in Month** showed the week of the month's 1st or of today: it now shows
  that day's week, and Month that day's month
- **The hourly subscription sync** wrote a log row every hour listing every paying organization: it now writes one only
  when it fails or runs late, naming only the organizations that failed, and it keeps when a subscription was first
  recorded
- **Reports' Budgets view, the work item's Summary and My Effort Records' titles** failed when Azure DevOps refused a
  whole batch of work items over one of them, as it did on dev for a while: they now leave out that one work item and
  show the rest, and note it in the organization's log
- **Errors a page catches itself** (40 places, such as a failed read of work item titles or of the organization's
  settings) were only written to the browser console: they now reach the organization's log too, each once a visit
- **A request that got no answer at all** (the connection dropping before the server saw it) failed with the browser's
  bare "Failed to fetch": a report query is now sent once more, and a failed save says Effort Tracker didn't answer
- **A failed Add on the work item's Effort Tracker tab lost what was typed:** the form now clears only once the record
  is saved
- **The work item's Effort Tracker tab shrinks to fit its content:** switching from Effort Log to a shorter Summary left
  blank space under it
- **A number typed with a decimal in Project Settings, or emptied,** was answered with a server error and not saved: a
  decimal is now rounded, and an emptied number is refused naming the setting while the field shows the saved value
- **A week or month with nothing logged** can no longer be submitted for approval: there is nothing to approve, and its
  lock only kept effort out
- **Seats are never counted past the plan's limit** when several new people start at once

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

