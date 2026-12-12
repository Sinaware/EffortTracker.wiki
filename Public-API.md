# Public API

The Effort Tracker Public API provides read-only programmatic access to your organization's effort tracking data. Use it to build integrations, generate custom reports, or sync data with external systems.

## Base URL

```
https://efforttrackerapi.sinaware.com/api/v1/
```

## Interactive Documentation (Swagger)

Explore and test the API interactively using the built-in Swagger UI:

**[Swagger UI](https://efforttrackerapi.sinaware.com/api/swagger/ui)**

The OpenAPI specification is available at:
```
https://efforttrackerapi.sinaware.com/api/openapi/v3.json
```

### Using Swagger UI

1. Open the Swagger UI link above
2. Click **Authorize** and enter your Azure DevOps PAT in the bearer token field
3. For each endpoint, fill in the **X-Organization** header parameter with your Azure DevOps organization name (e.g., `myorganization`)
4. Fill in any other required parameters and click **Execute**

> **Note:** The `X-Organization` header is required for all endpoints. Swagger UI will show it as a required parameter field on each endpoint.

## Authentication

All requests require an Azure DevOps Personal Access Token (PAT) and organization name.

### Required Headers

| Header | Description | Example |
|--------|-------------|---------|
| `Authorization` | Bearer token with your Azure DevOps PAT | `Bearer your-pat-token` |
| `X-Organization` | Your Azure DevOps organization name | `myorganization` |

### Getting a PAT

1. Go to `https://dev.azure.com/{your-org}/_usersSettings/tokens`
2. Click **New Token**
3. Select scopes:
   - **Work Items (Read)** — minimum, to read effort data
   - **Identity (Read)** — needed for us to see that you are an Organization or Project
     Administrator. Without it we cannot check your group membership, so every response falls back to
     your own entries and reports `reason: graph-access-denied`.
4. Copy the generated token

A PAT can only read. The public API and the feed only read anyway; changes (effort records, settings, imports, purges,
people and billing) are made in Effort Tracker in Azure DevOps, and one asked with a PAT is refused with 403
`PAT_READ_ONLY`.

<a id="who-sees-what"></a>

### Who sees what

A token proves that you belong to the organization, not that you administer it. The API applies the
same visibility rules as the extension:

| Request | Sees everything | Everyone else sees |
|---------|-----------------|--------------------|
| With project context — an `X-Project` header, or exactly one project in `projects` | Project Administrators (including the additional-admin group) and Organization Administrators, subject to the project's data-visibility setting | their own entries |
| Without project context (organization-wide) | Organization Administrators | their own entries |

Note that a Project Administrator is limited to their own entries on an organization-wide request —
their authority does not extend to projects they do not administer — and can still read a project in
full by naming it. `stats/summary` and `stats/user-counts` follow the same rule, so the totals always
describe the rows you are allowed to read.

### Example Request

```bash
curl -H "Authorization: Bearer YOUR_PAT" \
     -H "X-Organization: your-org-name" \
     https://efforttrackerapi.sinaware.com/api/v1/stats/summary
```

## Rate Limits

The API enforces rate limits to ensure fair usage:

| Limit | Value |
|-------|-------|
| Per-token per minute | 30 requests |
| Per-token per hour | 250 requests |
| Per-organization per minute | 100 requests |
| Export endpoint per hour | 10 requests |

### Rate Limit Headers

Every response includes rate limit information:

| Header | Description |
|--------|-------------|
| `X-RateLimit-Remaining` | Requests remaining in the current window |
| `X-RateLimit-Reset` | Unix timestamp when the limit resets |

When rate limited, you'll receive a `429 Too Many Requests` response with a `Retry-After` header indicating how many seconds to wait.

## Response Format

All responses follow a standard envelope:

```json
{
  "data": [...],
  "pagination": {
    "page": 1,
    "pageSize": 50,
    "totalCount": 234,
    "totalPages": 5
  },
  "meta": {
    "requestedAt": "2026-05-08T12:00:00Z",
    "scope": "own-records",
    "reason": "not-org-admin"
  }
}
```

- `data` — The response payload
- `pagination` — Present on paginated endpoints. `POST /effortlogs/query` reads at most 50,000 matching records: where
  more match, it pages through the latest 50,000 and `pagination.cappedFrom` names the first day they hold (absent
  otherwise). Narrow the dates or filters to reach the rest, or use the export or the OData feed, which hold them all.
- `meta` — Request metadata, including how much of the organization the response covers

### How much of the organization a response covers

Every response reports its own scope, so a narrowed result is never mistaken for a complete one that
happens to be short. The values appear both in `meta` and as headers — the headers are the only place
a CSV export can carry them.

| Header | `meta` field | Values |
|--------|--------------|--------|
| `X-EffortTracker-Scope` | `scope` | `organization`, `own-records` |
| `X-EffortTracker-Scope-Reason` | `reason` | see below |

| `reason` | Meaning | What to do |
|----------|---------|------------|
| `org-admin` | You are an Organization Administrator; the response covers the whole organization | Nothing |
| `project-visibility-allows-all` | You named a project and its settings let you read every user's entries | Nothing |
| `not-org-admin` | Your token is fine, but you are not an Organization Administrator, so an organization-wide request returns only your own entries | Name a single project you administer, or ask an Organization Administrator to run it |
| `project-restricts-data-to-own-user` | The named project is configured to restrict users to their own entries | Ask a Project Administrator about the project's data-visibility setting |
| `graph-access-denied` | **Your token cannot read Azure DevOps Graph**, so we could not establish whether you are an administrator, and fell back to your own entries | Reissue your PAT with **Identity (Read)** scope — see [Getting a PAT](#getting-a-pat) |
| `admin-status-undetermined` | The administrator check failed temporarily | Retry; if it persists, contact support |

`graph-access-denied` and `not-org-admin` narrow a response identically, which is why the reason
exists: the first is fixed by reissuing your token, and the second is not a fault at all.

## Endpoints

---

### GET /effortlogs

Get paginated effort logs for a specific work item.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `workItemId` | integer | Yes | Azure DevOps work item ID |
| `page` | integer | No | Page number (default: 1) |
| `pageSize` | integer | No | Results per page (default: 50, max: 500) |

**Example:**

```bash
curl -H "Authorization: Bearer YOUR_PAT" \
     -H "X-Organization: myorg" \
     "https://efforttrackerapi.sinaware.com/api/v1/effortlogs?workItemId=123&page=1&pageSize=25"
```

**Response:**

```json
{
  "data": [
    {
      "id": "abc-123",
      "workItemId": 123,
      "date": "2026-05-01",
      "hours": 2.5,
      "activityType": "Development",
      "notes": "Implemented feature X",
      "userId": "user-guid",
      "userDisplayName": "John Doe",
      "projectName": "MyProject",
      "organizationName": "myorg",
      "areaPath": "MyProject\\Backend",
      "createdAt": "2026-05-01T10:30:00Z",
      "updatedAt": "2026-05-03T08:15:00Z",
      "billable": true
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 25,
    "totalCount": 42,
    "totalPages": 2
  },
  "meta": {
    "requestedAt": "2026-05-08T12:00:00Z"
  }
}
```

---

### POST /effortlogs/query

Query effort logs with advanced filters. Use POST because the filter body can be complex.

**Request Body:**

```json
{
  "dateFrom": "2026-01-01",
  "dateTo": "2026-03-31",
  "usernames": ["John Doe", "Jane Smith"],
  "areas": ["MyProject\\Backend"],
  "workItemIds": [100, 101, 102],
  "activityTypes": ["Development", "Testing"],
  "projects": ["MyProject"],
  "notes": "search text",
  "userStatus": "active",
  "billable": true,
  "page": 1,
  "pageSize": 50,
  "sortBy": "date",
  "sortDesc": true
}
```

All filter fields are optional. Only include the ones you need.

| Field | Type | Description |
|-------|------|-------------|
| `dateFrom` | string | Start date (YYYY-MM-DD), inclusive. Filters on the day the work happened |
| `dateTo` | string | End date (YYYY-MM-DD), inclusive. Filters on the day the work happened |
| `createdFrom` | string | Entries created at or after this ISO-8601 instant |
| `createdTo` | string | Entries created strictly before this ISO-8601 instant |
| `updatedFrom` | string | Entries created **or last edited** at or after this ISO-8601 instant. See [Incremental syncs](#incremental-syncs) |
| `updatedTo` | string | Entries created or last edited strictly before this ISO-8601 instant |
| `usernames` | string[] | Filter by display names. Display names are not unique — prefer `userIds` when you need one specific person |
| `userIds` | string[] | Filter by Azure DevOps user id |
| `areas` | string[] | Filter by area paths |
| `workItemIds` | integer[] | Filter by work item IDs |
| `activityTypes` | string[] | Filter by activity types |
| `projects` | string[] | Filter by project names. Naming exactly one project also supplies project context (see [Who sees what](#who-sees-what)) |
| `notes` | string | Search within notes (contains) |
| `userStatus` | string | `all` (default), `active`, or `inactive` |
| `billable` | boolean | Omit for all, `true` for billable only, `false` for non-billable only |
| `page` | integer | Page number (default: 1) |
| `pageSize` | integer | Results per page (default: 50, max: 500) |
| `sortBy` | string | Sort field: date, hours, activityType, userDisplayName, projectName, areaPath, createdAt, updatedAt |
| `sortDesc` | boolean | Sort descending (default: true) |

**Example:**

```bash
curl -X POST \
     -H "Authorization: Bearer YOUR_PAT" \
     -H "X-Organization: myorg" \
     -H "Content-Type: application/json" \
     -d '{"dateFrom":"2026-01-01","dateTo":"2026-03-31","pageSize":100}' \
     "https://efforttrackerapi.sinaware.com/api/v1/effortlogs/query"
```

---

### GET /effortlogs/export

Export effort logs as CSV or JSON. Rate limited to 10 requests per hour.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `format` | string | No | `csv` or `json` (default: json) |
| `dateFrom` | string | No | Start date (YYYY-MM-DD), inclusive |
| `dateTo` | string | No | End date (YYYY-MM-DD), inclusive |
| `createdFrom` | string | No | Entries created at or after this ISO-8601 instant |
| `createdTo` | string | No | Entries created strictly before this ISO-8601 instant |
| `updatedFrom` | string | No | Entries created or last edited at or after this ISO-8601 instant |
| `updatedTo` | string | No | Entries created or last edited strictly before this ISO-8601 instant |
| `usernames` | string | No | Comma-separated usernames |
| `areas` | string | No | Comma-separated area paths |
| `activityTypes` | string | No | Comma-separated activity types |
| `projects` | string | No | Comma-separated project names |
| `workItemIds` | string | No | Comma-separated work item IDs. Values that are not numbers are ignored |
| `notes` | string | No | Search within notes (contains) |
| `billable` | boolean | No | `true` or `false`; omit for all |
| `userStatus` | string | No | `all` (default), `active`, or `inactive` |

**Example (CSV):**

```bash
curl -H "Authorization: Bearer YOUR_PAT" \
     -H "X-Organization: myorg" \
     "https://efforttrackerapi.sinaware.com/api/v1/effortlogs/export?format=csv&dateFrom=2026-01-01" \
     -o export.csv
```

**Example (JSON):**

```bash
curl -H "Authorization: Bearer YOUR_PAT" \
     -H "X-Organization: myorg" \
     "https://efforttrackerapi.sinaware.com/api/v1/effortlogs/export?format=json&dateFrom=2026-01-01"
```

**CSV Output Columns:**

```
Id, WorkItemId, Date, Hours, ActivityType, Notes, UserId, UserDisplayName, ProjectName, AreaPath, CreatedAt, Billable, UpdatedAt
```

`UpdatedAt` is appended after `Billable` rather than placed beside `CreatedAt`, so every column
that was already there keeps its position.

The JSON form of the export returns the same fields as the other endpoints, including
`organizationName`: the organization's name. Records saved by the Quick Timer, its automatic close or an import before
API 1.14.1 carry its shortened name instead (lowercase letters and digits, at most 20 characters).

---

## Power BI, Excel and Fabric (OData feed)

Power BI, Excel and Fabric read effort records with their built-in **OData feed** connector, at:

```
https://efforttrackerapi.sinaware.com/api/odata/v1/{organization}
```

Organization Administrators see the whole organization through it, and everyone else their own records, as with the
REST API without `X-Project`. For one project, add `/projects/{project}`: the feed then shows what Reports shows that
person in that project.

**Sign in** with Basic: any user name, and a personal access token as the password, with the scopes in
[Getting a PAT](#getting-a-pat). The organization is in the address because these tools cannot send `X-Organization`
on a scheduled refresh.

**What it answers.** Anything else is refused with a 400 that says what, never quietly ignored.
- One table, `EffortRecords`: Id, Date, Hours, WorkItemId, ActivityType, Notes, UserId, UserName, ProjectName,
  AreaPath, Billable, CreatedAt, UpdatedAt.
- `$filter` with `eq`, `ne`, `gt`, `ge`, `lt`, `le`, `and`, `or`, `not`, parentheses, `contains`, `startswith`,
  `endswith`, `tolower` and `toupper`.
- `$select`, `$orderby`, `$top`, `$skip`, `$count`, and `/EffortRecords/$count`.
- Pages of about 5,000 records, each with an `@odata.nextLink` to the next. Without `$orderby`, `$skip`, `$top` or
  `$count`, as Power BI refreshes, the records come in the table's own order and the link carries a `$skiptoken`
  that goes on where the page stopped, so a refresh reads each record once; follow the link as it is.
- With `$orderby`, `$skip`, `$top` or `$count`, at most 100,000 records may match: more is refused (400), saying to
  refresh without them, which reads each record once at any size, or to filter by Date to ask for fewer.

**Incremental refresh:** filter Date between RangeStart and RangeEnd (with `Date.From`). The date range narrows what
the feed reads, so refreshing recent days stays quick. A deleted record drops out when its days are refreshed.

**Limits:** the [rate limits](#rate-limits) of the REST API, counted together with the same token's REST calls.

## Incremental syncs

For Power BI, Fabric, ADF, Power Automate or any warehouse load that pulls "what changed since my
last run", filter on `updatedFrom` — not on `dateFrom`.

`date` is the day the work happened, chosen by the person logging it. `updatedAt` is when the row
was written. They move independently: someone can log time today for a date last month, or correct
an entry from six weeks ago. A sync that walks forward over `date` never sees either of those, and
nothing about the response indicates it missed them.

Every entry carries both `createdAt` and `updatedAt`. `updatedAt` moves on edits as well as
creates, so it is the one to keep as your watermark.

**The pattern:**

```json
{
  "updatedFrom": "2026-08-06T09:00:00Z",
  "sortBy": "updatedAt",
  "sortDesc": false,
  "pageSize": 500
}
```

Store the highest `updatedAt` you received and send it as the next run's `updatedFrom`.

- **Check `pagination.cappedFrom`.** A query reads at most 50,000 matching records, the latest by date. A first pull
  or a long gap can match more: where `cappedFrom` is present, records dated before it were left out. Pull again in
  narrower `updatedFrom` / `updatedTo` windows until no answer carries it, or take the first full load from the export
  or the OData feed, which hold every record.
- **Ranges are half-open** — `from` is included, `to` is excluded. One run's `updatedTo` can be the
  next run's `updatedFrom` with no row dropped or counted twice. (Note this differs from
  `dateFrom`/`dateTo`, which include both ends, because a calendar day has a last moment and an
  instant does not.)
- **Timestamps are UTC.** A value with an offset is converted; one without is read as UTC. A bare
  date such as `2026-08-01` means midnight UTC.
- **Overlap your window by a few minutes** (`updatedFrom` = last watermark minus 5 minutes) and key
  your load on `id`. Rows are upserts, so re-reading one is harmless.
- **Sort ascending by `updatedAt` when paging.** Paging is by offset, so rows written mid-pull
  append to the end of an ascending result instead of shifting earlier rows across page boundaries.
- **Use the export endpoint for the first backfill.** It is unpaged, so a 100k-row history is one
  request rather than 200 — which matters against the 250 requests/hour standard limit.

### Deletions are not reported

An incremental pull returns entries that were created or edited. It cannot tell you that an entry
was **deleted**, because deleted rows are removed outright and leave nothing behind to return.

A warehouse loaded only from `updatedFrom` will therefore keep entries that no longer exist in
Effort Tracker, and its totals will drift upward over time. Nothing in the response indicates this.

Until a change feed exists, reconcile periodically: on a schedule (weekly is usually enough), pull
the full set of `id`s for a trailing window with the export endpoint and delete from your copy any
`id` that is no longer present.

One more thing to expect: if we ever run a bulk data migration, it rewrites rows and moves their
`updatedAt`. Your next incremental run then returns rows whose content has not changed. Harmless
for an id-keyed upsert, but worth knowing before the row count in a run surprises you.

---

### GET /activitytypes

Get all active activity types configured for the organization.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `project` | string | No | Filter by project name |

**Example:**

```bash
curl -H "Authorization: Bearer YOUR_PAT" \
     -H "X-Organization: myorg" \
     "https://efforttrackerapi.sinaware.com/api/v1/activitytypes"
```

**Response:**

```json
{
  "data": [
    {
      "id": "development",
      "name": "Development",
      "isActive": true,
      "displayOrder": 1,
      "projectName": "MyProject"
    },
    {
      "id": "testing",
      "name": "Testing",
      "isActive": true,
      "displayOrder": 2,
      "projectName": "MyProject"
    }
  ],
  "meta": {
    "requestedAt": "2026-05-08T12:00:00Z"
  }
}
```

---

### GET /stats/summary

Get summary statistics for the entire organization.

**Example:**

```bash
curl -H "Authorization: Bearer YOUR_PAT" \
     -H "X-Organization: myorg" \
     "https://efforttrackerapi.sinaware.com/api/v1/stats/summary"
```

**Response:**

```json
{
  "data": {
    "totalRecords": 1250,
    "totalHours": 4567.5,
    "userCount": 12,
    "projectCount": 5
  },
  "meta": {
    "requestedAt": "2026-05-08T12:00:00Z"
  }
}
```

---

### GET /stats/user-counts

Get the number of effort log entries per user.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `project` | string | No | Filter by project name |

**Example:**

```bash
curl -H "Authorization: Bearer YOUR_PAT" \
     -H "X-Organization: myorg" \
     "https://efforttrackerapi.sinaware.com/api/v1/stats/user-counts"
```

**Response:**

```json
{
  "data": [
    { "userId": "11111111-1111-1111-1111-111111111111", "user": "John Doe", "count": 150, "active": true },
    { "userId": "22222222-2222-2222-2222-222222222222", "user": "Jane Smith", "count": 98, "active": false }
  ],
  "meta": {
    "requestedAt": "2026-05-08T12:00:00Z"
  }
}
```

| Field | Description |
|-------|-------------|
| `userId` | Azure DevOps user id — counts are grouped on this, so two people who share a display name are reported separately |
| `user` | Most recent display name seen for that id |
| `count` | Number of effort entries |
| `active` | `false` when the user has been deactivated (their seat is freed and their account is read-only) |

---

### GET /health

Report service status and the running build. **No authentication required** — this is the first thing
to check when you suspect a deployment problem.

**Example:**

```bash
curl "https://efforttrackerapi.sinaware.com/api/v1/health"
```

**Response:**

```json
{
  "data": {
    "status": "ok",
    "apiVersion": "1.0.0",
    "buildVersion": "1.0.0.0",
    "builtAt": "2026-08-03T14:04:28Z"
  },
  "meta": {
    "requestedAt": "2026-08-03T14:10:00Z"
  }
}
```

`builtAt` is when the running build was deployed, which is the quickest way to confirm whether a
feature you expect is actually live.

---

## Error Responses

All errors follow this format:

```json
{
  "error": "Description of what went wrong"
}
```

### HTTP Status Codes

| Code | Meaning |
|------|---------|
| 200 | Success |
| 400 | Bad Request — Invalid parameters or request body |
| 401 | Unauthorized — Invalid or missing token |
| 404 | Not Found — No such endpoint (the OData feed: only `$metadata` and `EffortRecords`) |
| 429 | Too Many Requests — Rate limit exceeded |
| 500 | Internal Server Error — Something went wrong on our end |
| 503 | Service Unavailable — Azure DevOps could not check the token just then, or the organization's data is being moved to its new storage, once, after an update; try again after the seconds in the `Retry-After` header (30) |

---

## Code Examples

### Python

```python
import requests

BASE_URL = "https://efforttrackerapi.sinaware.com/api/v1"
HEADERS = {
    "Authorization": "Bearer YOUR_PAT",
    "X-Organization": "your-org-name"
}

# Get summary stats
response = requests.get(f"{BASE_URL}/stats/summary", headers=HEADERS)
stats = response.json()["data"]
print(f"Total hours: {stats['totalHours']}")

# Query effort logs
query = {
    "dateFrom": "2026-01-01",
    "dateTo": "2026-03-31",
    "activityTypes": ["Development"],
    "pageSize": 100
}
response = requests.post(f"{BASE_URL}/effortlogs/query", json=query, headers=HEADERS)
logs = response.json()["data"]
```

### PowerShell

```powershell
$headers = @{
    "Authorization" = "Bearer YOUR_PAT"
    "X-Organization" = "your-org-name"
}

# Get summary stats
$stats = Invoke-RestMethod -Uri "https://efforttrackerapi.sinaware.com/api/v1/stats/summary" `
    -Headers $headers
Write-Host "Total hours: $($stats.data.totalHours)"

# Query effort logs
$body = @{
    dateFrom = "2026-01-01"
    dateTo = "2026-03-31"
    pageSize = 100
} | ConvertTo-Json

$logs = Invoke-RestMethod -Uri "https://efforttrackerapi.sinaware.com/api/v1/effortlogs/query" `
    -Headers $headers -Method Post -Body $body -ContentType "application/json"
```

### JavaScript / Node.js

```javascript
const BASE_URL = "https://efforttrackerapi.sinaware.com/api/v1";
const headers = {
  "Authorization": "Bearer YOUR_PAT",
  "X-Organization": "your-org-name",
  "Content-Type": "application/json"
};

// Get summary stats
const statsRes = await fetch(`${BASE_URL}/stats/summary`, { headers });
const stats = await statsRes.json();
console.log(`Total hours: ${stats.data.totalHours}`);

// Query effort logs
const queryRes = await fetch(`${BASE_URL}/effortlogs/query`, {
  method: "POST",
  headers,
  body: JSON.stringify({
    dateFrom: "2026-01-01",
    dateTo: "2026-03-31",
    pageSize: 100
  })
});
const logs = await queryRes.json();
```

---

## Notes

- The public API is **read-only**. Create/update/delete operations are only available through the Azure DevOps extension UI. Because nothing is written, the Tracking control locks and the deactivated-user rules never apply here.
- All dates use **YYYY-MM-DD** format.
- The API returns data scoped to the organization specified in the `X-Organization` header, and within that to what your identity may read — see [Who sees what](#who-sees-what).
- Your PAT must have access to the specified organization.
- Maximum page size is **500** records per request.
- `billable` is returned on every entry. In projects that have not enabled the field it is always `false`.
