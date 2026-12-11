# Admin Guide

This guide covers project-level administration for Effort Tracker: activity types, import/export, purging, users and the
project's options (data visibility, billable, approval of effort, Tracking control).

## User Roles & Permissions

| Feature | Normal User | Project Admin | Org Admin |
|---------|:-----------:|:-------------:|:---------:|
| **Work Item Tab** | | | |
| └─ Log own effort | ✅ | ✅ | ✅ |
| └─ View all logs | ✅* | ✅ | ✅ |
| └─ Edit/Delete **own** logs | ✅ | ✅ | ✅ |
| └─ Edit/Delete **others'** logs | ❌ | ✅ | ✅ |
| └─ Log effort for someone else (Person) | Approvers, while approvals are on | ✅ | ✅ |
| **Reports Hub** | | | |
| └─ View/Query/Export reports | ✅* | ✅ | ✅ |
| └─ Save views, share them with the project | ✅ | ✅ | ✅ |
| └─ Bulk change (up to 100 records at once) | own records | ✅ | ✅ |
| **My Effort Records** | | | |
| └─ Own week and month, Add effort | ✅ | ✅ | ✅ |
| **Effort Approvals** | | | |
| └─ Submit own week or month | ✅ | ✅ | ✅ |
| └─ Approve or send back | Approvers group | ✅** | ✅** |
| **Project Admin Hub** | | | |
| └─ Access page | ❌ | ✅ | ✅ |
| └─ Manage Activity types | ❌ | ✅ | ✅ |
| └─ Import/Purge project data | ❌ | ✅ | ✅ |
| └─ Configure data visibility | ❌ | ✅ | ✅ |
| └─ Configure Tracking control | ❌ | ✅ | ✅ |
| └─ Bypass Tracking control locks | ❌ | ✅ | ✅ |
| └─ Deactivate/reactivate users | ❌ | ✅ | ✅ |
| **Org Admin Hub** | | | |
| └─ Access page | ❌ | ❌ | ✅ |
| └─ Manage subscription/seats | ❌ | ❌ | ✅ |
| └─ Export/Purge all org data | ❌ | ❌ | ✅ |

> *\* When data visibility restriction is enabled, normal users can only see their own effort records.*
> *\*\* When the project has an Approvers group, its members approve; with none chosen, the project's administrators do
> (see [Approvals](Approvals)).*

### Who is a Project Admin?
Members of your Azure DevOps project's **Project Administrators** group, plus members of the team
nominated under **Options > Additional project administrators**.

### Who is an Org Admin?
Members of your Azure DevOps organization's **Project Collection Administrators** group.

> **Note**: Org Admins automatically have all Project Admin permissions.

## Accessing Project Settings

Navigate to **Project Settings** > **Effort Tracker Settings** (under Boards).

> **Access denied?** You must be a **Project Administrator** to access this page. Contact your project admin if you need access.

## Admin Interface Overview

The admin interface has six tabs:

1. **Activity types** - Manage activity categories
2. **Import / export** - Data migration tools
3. **Purge data** - Delete records
4. **Users** - View users in this project, deactivate or reactivate them
5. **Options** - Project-level settings: data visibility, billable, approval of effort, performance, additional
   administrators, Tracking control and timer auto-close
6. **About** - Version and support links

---

## Activity types

Activity types categorize effort entries (e.g., Development, Testing, Code Review).

![Project Settings: Activity types](images/project-settings-activity-types.webp)

### Viewing Activity types

The Activity types tab shows all types for your project:

| Column | Description |
|--------|-------------|
| Name | Display name of the activity type |
| Order | Display order in dropdowns |
| Active | Whether the type is available for selection |
| Records | Number of effort entries using this type |
| Actions | Edit and delete buttons |

### Adding an Activity Type

1. Click **Add type** button
2. Enter the **Name** (e.g., "Bug Triage")
3. Set the **Display order** (lower numbers appear first)
4. Ensure **Active** is checked
5. Click **Save**

### Editing an Activity Type

1. Click the **Edit** (pencil) icon on the row
2. Modify the name, order, or active status
3. Click **Save**

> **Note**: Changing a name does **not** update previously saved records. Existing effort entries retain their original activity type name.

### Deactivating an Activity Type

Instead of deleting, you can deactivate a type:

1. Edit the activity type
2. Uncheck **Active**
3. Click **Save**

Deactivated types:
- Won't appear in dropdowns for new entries
- Will still display on existing entries
- Can be reactivated later

### Deleting an Activity Type

1. Click the **Delete** (trash) icon
2. Confirm the deletion

> **Tip**: Consider deactivating instead of deleting if you may need the activity type later. Existing effort entries will retain their activity type.

---

## Import / export

![Project Settings: Import / export](images/project-settings-import-export.webp)

### Exporting Data

Export all effort data from your project:

1. Go to **Import / export** tab
2. Click **Export All Project Data**
3. A ZIP file downloads containing:
   - `effort_logs.csv` - All effort entries
   - `activity_types.csv` - Activity type definitions

### Importing Effort Records

Import effort records from CSV:

1. Click **Download template** to get the format
2. Fill in your data following the template
3. Click **Select CSV file**
4. Review the import preview
5. Click **Import**

#### Import CSV Format

```csv
workItemId,date,hours,activityType,notes,areaPath,userId,userDisplayName
123,2025-01-15,4:30,Development,Implemented feature,Project\\Area,a1b2c3d4-...,John Doe
124,2025-01-15,1:30,Testing,Wrote unit tests,Project\\Area,b2c3d4e5-...,Jane Smith
```

| Column | Required | Description |
|--------|----------|-------------|
| workItemId | Yes | The work item ID |
| date | Yes | Date in YYYY-MM-DD format |
| hours | Yes | Hours in H:MM format (e.g., 1:30 for 1h 30m) |
| activityType | Yes | Must match existing type name |
| notes | No | Optional notes (max 255 characters) |
| areaPath | Yes | Work item area path |
| userId | Yes | Azure DevOps user GUID |
| userDisplayName | Yes | User's display name |

> **Note:** All time values use H:MM format (e.g., "1:30" for 1 hour 30 minutes). This applies to both CSV import and export.

### Importing Activity types

1. Click **Download template** for activity types
2. Fill in your types
3. Click **Select CSV file** under Activity types
4. Review and import

#### Activity Type CSV Format

```csv
name,displayOrder,isActive
Development,1,true
Testing,2,true
Documentation,3,true
```

---

## Options Tab

The Options tab contains project-level settings that control how Effort Tracker behaves for users in this project.

![Project Settings: Options](images/project-settings-options.webp)

### Data visibility

By default, everyone sees all the effort records in a project. You can restrict this so that non-admin users see only their own.

**To enable data visibility restriction:**

1. Go to the **Options** tab
2. Check **"Restrict data visibility to own records for non-admin users"**
3. The setting saves automatically

**When enabled:**
- Non-admin users see only their own effort records: on work items, in Effort Reports, on the sprint's Effort tab and in dashboard widgets
- Project Administrators and Organization Administrators can always see all data
- Export and query results are also filtered for non-admin users

**When disabled (default):**
- Everyone sees all the effort records in the project

> **Note**: This setting is per-project. Each project can have different visibility rules.

### Billable

In the **Billable** card, check **"Enable the 'Billable' field on effort records"** to add a Billable box where people add effort.
Once enabled, Billable also appears as a filter in the Reports hub and in Purge data, and as a column
in exports.

Turning it off hides the field everywhere but keeps the stored values, so re-enabling it restores the
information. A CSV that contains a `billable` column can still be imported into a project with the
feature off — the value is ignored rather than rejected.

**Billable by default** (Yes / No, default Yes), indented under it, sets what the Billable box starts as
when someone adds effort — on the work item form, in Quick Add, and when starting a timer.

It applies to new effort only. Editing a record always shows the value saved with it, and changing this
setting never alters records already saved.

Two places deliberately ignore it and keep treating a missing value as **No**: the REST API and CSV
import. A caller that omits `billable` is not the same as a person looking at a pre-ticked box, and
moving those would silently change what existing integrations and import files mean. To import
billable effort records, include a `billable` column.

### Performance

**Reuse settings and activity types for** (minutes) — default 10, maximum 1440. These project
settings and this project's activity types are read whenever someone opens a work item that has the
Effort Tracker control on its form, but they only change when an administrator edits them here — so
the extension reuses them for this long before asking again. Set **0** to re-fetch every time. Your
own changes take effect immediately for you; other people pick them up within this window.

### Additional project administrators

Nominate one Azure DevOps **permission group** whose members gain Effort Tracker administrator rights
for this project: seeing all records, editing others' entries, and bypassing Tracking control.

1. Go to the **Options** tab
2. Pick a group under **Admin permission group**
3. The setting saves immediately, and takes effect on the next request

The list mirrors what you see under **Project Settings > Permissions**: the project's permission
groups, any Entra ID groups added to the project, and its **teams** — a team is a group in Azure
DevOps, so teams are selectable here exactly as before.

Each entry shows its qualified name, such as `[MyProject]\Release Leads`, because groups in
different scopes can share a display name and picking the wrong one grants rights that look right
and are not.

Things to know:

- **Membership is followed through nested groups.** An Entra ID group inside the group you pick
  counts, so pointing at an existing access group generally does what you expect.
- **Choose deliberately.** Broad groups are offered too. Selecting Contributors, for example, makes
  every contributor an Effort Tracker administrator, and Project Valid Users is everyone with any
  access at all.
- **Add people through the Azure DevOps people picker.** An address typed by hand that Azure DevOps
  cannot match to an existing account stays a pending invitation, and a pending invitation is **not**
  a member — those people will not be treated as administrators even though the group lists them.
- **Azure DevOps decides who can open Project Settings.** Someone who is an administrator only
  through this group is not a real Project Administrator, so they will not see the Project Settings
  hub. Their Effort Tracker rights still apply everywhere else.

> **Projects configured before permission groups were supported** no longer use the team they had.
> The picker shows **None** for them and that is now the truth — nobody gains administrator rights
> through the old setting. Pick a permission group to restore it. The team itself still appears in
> the list, so choosing it puts things back exactly as they were.

Changing which team is configured takes effect immediately. Changing *who is in* that team happens
inside Azure DevOps, which does not notify us — see
[Org Admin Guide - Settings](Org-Admin-Guide#settings) for the cache window and its reset.

### Tracking control

Limit when effort can be logged.

| Setting | Effect |
|---------|--------|
| Lock effort older than N days | Blocks new or changed effort dated before the window. `0` locks everything before today |
| Prevent effort on future dates | Blocks any date after today |
| Lock effort on closed work items after N hours | Stops logging once a work item has been closed for that long. `0` blocks as soon as it closes |
| Auto-close running timers after N hours (in **Live time tracking**) | A forgotten timer is stopped automatically and its entry annotated `Auto-closed by system` |

**Administrators bypass all three locks**, including administrators granted through the additional
team. Enforcement is server-side only: a non-admin sees the refusal after pressing **Add**, not
before, so the date field will still offer dates the project will reject.

---

### Approval of Effort

**Approval of effort** is *Off* by default. Set it to *Weekly* or *Monthly* and members submit their effort for approval
from My Effort Records; approved effort is locked. **Approvers group** chooses who approves (groups nested in it count
too); with none, the project's administrators approve. **Who approves a submission** is anyone in that group (the
default) or a specific approver each member picks when submitting; administrators among the approvers then see
whom, filter by it and reassign (only approvers open Approvals). **Approvers may approve their own effort**, off by default,
lets approvers decide on their own weeks or months too, for a project where one person approves alone. See
[Approvals](Approvals).

## Purge data

Delete effort records from your project. **Use with caution!**

![Project Settings: Purge data](images/project-settings-purge-data.webp)

### Purge with Filters

Delete specific records matching criteria:

1. Go to **Purge data** tab
2. Select filter criteria:
   - From and To — the first and last day purged, both included; set one alone for everything up to or from a day.
     Approvals of weeks or months wholly inside the dates go with their records when no other filter is set
   - Users — picked by identity, so two people who share a display name are listed separately
   - User type (all / active / inactive)
   - Area Paths
   - Activity types
   - Work Item IDs
   - Billable (only when the project enables the field)
3. Click **Purge filtered records**
4. Review the matching count and confirm the deletion

### Purge All Data

Delete ALL effort data from the project, its submitted and approved weeks or months included:

1. Click **Purge all data**
2. Confirm the first warning, which says how many records will be deleted
3. Confirm the second, last-chance warning

> **Warning**: This action is irreversible. Export your data first!

---

## Users

View users who have logged effort in your project:

![Project Settings: Users](images/project-settings-users.webp)


| Column | Description |
|--------|-------------|
| User ID | Azure DevOps user identifier |
| User name | Display name |
| Status | Active or Inactive |
| Logs | Number of effort entries |
| Action | Deactivate or Reactivate |

More than 25 people are shown 25 to a page.

### Deactivating a User

Deactivation frees the person's licensed seat and makes their account read-only: they can no longer
create or edit entries, and imports that would add rows for them are refused. Their history is kept
and still appears in reports.

Reactivation needs a free seat. At the seat limit the button reports that the organization is at
capacity — deactivate someone else or add seats first. Stopping a running timer is deliberately still
allowed for a deactivated user, so nobody loses time they had already started tracking.

---

## Best Practices

### Activity Type Naming

- Use clear, consistent names
- Keep them concise (1-3 words)
- Use title case (e.g., "Code Review" not "code review")

### Before Major Changes

1. **Export first**: Always export data before purging
2. **Communicate**: Inform team of activity type changes
3. **Test imports**: Try with a small dataset first

### Regular Maintenance

- Review inactive activity types quarterly
- Archive old data via export before purging
- Check for unused or duplicate types

## Next Steps

- [Org Admin Guide](Org-Admin-Guide) - Organization-wide settings
- [Licensing](Licensing) - Manage subscriptions
