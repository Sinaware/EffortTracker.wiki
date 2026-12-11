# Organization Admin Guide

This guide covers organization-level administration for Effort Tracker: license management and users, organization-wide
import, export and purging, the Settings tab's caches, and the Power BI feed.

## Accessing Organization Settings

Navigate to **Organization Settings** > **Effort Tracker** (under Extensions section).

## Org Admin Interface Overview

The organization admin interface has six tabs:

1. **Import / export** - Organization-wide data operations
2. **Purge data** - Delete records across projects
3. **License management** - Subscription and user management
4. **Settings** - Cache windows for administrator checks and Azure DevOps identifiers
5. **Power BI** - The OData feed for Power BI, Excel and Fabric
6. **About** - Version and support links

---

## License management

The License management tab shows your subscription status and organization users.

![Organization Settings: License management](images/org-settings-license-management.webp)

### Subscription status

The status panel shows three cards:

| Card | Description |
|------|-------------|
| Plan | Current tier (Free, Paid, Paused, Past Due) |
| Users | Current users / seat limit |
| Actions | Seat management and subscription controls |

#### Free Tier Actions

- **Seats**: Enter number of seats to purchase
- **Buy seats**: Opens Paddle checkout to purchase a subscription

#### Paid Tier Actions

- **Manage subscription**: Opens Paddle billing portal
- **Total seats**: Update your current seat count
- **Update seats**: Apply the new seat count

#### Paused Actions

When a subscription is paused:

- Seat management is disabled
- Contact Sinaware support at support@sinaware.com to resume your subscription

#### Past Due Actions

When a subscription has overdue payment:

- Nobody who already logs effort is locked out; new people over the free tier's 5 are refused until the payment goes
  through
- **Manage subscription**: Opens Paddle portal to update payment method
- Seat management is disabled until payment is resolved

#### Status Types

| Status | Description |
|--------|-------------|
| **Free** | Using free tier (up to 5 users) |
| **Paid** | Active paid subscription |
| **Paused** | Subscription paused - contact support@sinaware.com to resume |
| **Past Due** | Payment failed - update payment method |

A canceled subscription shows as **Free** again: if more than 5 people were active, the ones over 5 who logged effort least
recently are deactivated automatically (see [Licensing](Licensing#canceled)).

### Organization statistics

View aggregate statistics across all projects:

- **Total records**: Total effort entries in the organization
- **Projects**: Number of projects with effort data
- **Total hours**: Sum of all logged hours

Effort Tracker keeps these numbers, and the counts behind the users list and the filters, up to date as effort records
change, so the page stays quick however many records the organization holds. The line under them says when they were
last counted. After an import or purge, and before the first count, they're read from every effort record instead, and
a count runs on its own within minutes. **Count again** asks for a new count; until it's done, the numbers are read from
the records.

### Organization users

View all users who have logged effort across your organization:

| Column | Description |
|--------|-------------|
| User ID | Azure DevOps user identifier |
| User name | Display name (if available) |
| Status | Active or Inactive |
| Logs | Total effort entries by this user |
| Action | Deactivate or Reactivate |

> **Note**: Users without a display name will show an empty name column but still count toward licensing.

Deactivating a user frees their seat and makes their account read-only; their history stays intact.
Reactivating needs a free seat — at the limit the button reports that the organization is at capacity,
and the user count above updates as soon as a seat is freed or taken. More than 25 people are shown 25 to a page.

### Refreshing License Status

Click the refresh button to:
- Sync subscription status from Paddle
- Update user counts
- Refresh statistics

---

## Import / export

![Organization Settings: Import / export](images/org-settings-import-export.webp)

### Exporting All Organization Data

Export all effort data across all projects:

1. Go to **Import / export** tab
2. Click **Download all organization data**
3. A ZIP file downloads containing all projects' data

### Importing Organization Data

Import effort records with project assignment:

1. Click **Download template**
2. Fill in data including `projectName` and `userId` columns
3. Click **Select CSV file**
4. Review and import

#### Organization Import CSV Format

```csv
workItemId,date,hours,activityType,notes,projectName,userId,userDisplayName
123,2025-01-15,4:30,Development,Implemented feature,ProjectA,user-guid-here,John Doe
456,2025-01-15,2:00,Testing,Wrote tests,ProjectB,user-guid-here,Jane Smith
```

| Column | Required | Description |
|--------|----------|-------------|
| workItemId | Yes | The work item ID |
| date | Yes | Date in YYYY-MM-DD format |
| hours | Yes | Hours in H:MM format (e.g., 1:30) |
| activityType | Yes | Must match existing type |
| notes | No | Optional notes (max 255 characters) |
| projectName | Yes | Target project name |
| userId | Yes | Azure DevOps user ID |
| userDisplayName | No | User's display name |

> **Important**: Importing new users counts toward your license limit. If the import would exceed your limit, it will be rejected.

---

## Purge data

Delete effort records across your entire organization. **Use with extreme caution!**

![Organization Settings: Purge data](images/org-settings-purge-data.webp)

### Purge with Filters

Delete specific records matching criteria:

1. Go to **Purge data** tab
2. Select filter criteria:
   - From and To — the first and last day purged, both included; set one alone for everything up to or from a day.
     Approvals of weeks or months wholly inside the dates go with their records when no other filter is set
   - Projects
   - Users — picked by identity, so two people who share a display name are listed separately
   - User type (all / active / inactive)
   - Areas
   - Activity types
   - Work Item IDs
   - Billable
3. Click **Purge filtered records**
4. Confirm the deletion

### Purge All Organization Data

Delete ALL effort data from the organization, every submitted and approved week or month included:

1. Click **Purge all data**
2. Confirm the first warning, which says how many records across all projects will be deleted
3. Confirm the second, last-chance warning

> **Warning**: This deletes ALL effort data across ALL projects. This action is irreversible!

---

## Settings

Effort Tracker asks Azure DevOps two kinds of question on every request — *is this person an
administrator?* and *what is the internal identifier for this user, project, group or team?* — and
caches both answers so they stay off the critical path. The Settings tab tunes how long each answer
is reused.

![Organization Settings: Settings](images/org-settings-settings.webp)

| | Admin status | Names from Azure DevOps |
|---|---|---|
| Holds | whether someone is an administrator | Azure DevOps identifiers for users, projects, groups, teams |
| Default | 1 minute | 60 minutes |
| Range | 1–1440 minutes | 1–1440 minutes |
| Goes stale when | group or team membership changes | something is deleted and recreated under the same name |

Azure DevOps does not tell us when a membership changes, so a change can take up to the authorization
window to appear. These names are not permissions, which is why they can safely be kept
much longer.

Each duration saves as soon as you change it, as the project options do: there is no Save button.

### Applying a change immediately

**Reset now** on either card discards that cache across every server instance at once, without
waiting for the window to expire. The two resets are independent — clearing one leaves the other in
place — and **saving a duration is not a reset**.

- Changed who is an administrator? Reset **Admin status**.
- Deleted and recreated a project under the same name? Reset **Names from Azure DevOps**.

A shorter authorization window means fresher answers at the cost of more calls to Azure DevOps on
every request; one minute is a good default, and the reset button covers the cases where even that is
too slow.

> **Not seeing an administrator change even after a reset?** Check that the person is a resolved
> member of the team rather than a pending invitation — see
> [Admin Guide - Additional project administrators](Admin-Guide#additional-project-administrators).

---

### Adding the Quick Timer to work item forms

The Quick Timer is an optional **custom control**. It is not on any work item form until an
administrator puts it there, which is why an organization that does not want it pays nothing for it
— no panel, no empty header, and no requests.

1. **Organization Settings > Process**
2. Pick an **inherited** process. Azure DevOps locks the built-in Agile, Scrum, Basic and CMMI
   processes, so if the project uses one of those, create an inherited copy first and switch the
   project to it
3. Choose a work item type — Task, Bug, User Story, whatever your teams log time against
4. **Layout > Add custom control**, choose **Effort Tracker**, and place it in the column you want
5. Repeat for each work item type that should have it

Removing it is the same path in reverse, and it takes effect for every project using that process.

> The **Effort Tracker tab** on the work item needs none of this — it is always available, and time
> can be logged, started and stopped there whether or not the control is placed.

## Power BI

The **Power BI** tab shows the organization's OData feed address, how to sign in and the Power BI steps: see
[Power BI, Excel and Fabric](Power-BI).

## License Enforcement

### Free Tier Limits

The free tier includes:
- Up to **5 users** per organization
- All features included
- No time limit

When you exceed 5 users:
- New users cannot log effort
- Existing users can continue
- Upgrade to add more users

### License Exceeded

When license limits are exceeded:

1. A warning message appears in the extension
2. New users cannot create entries
3. Existing users can still edit their entries
4. Imports that would add new users are blocked

### Adding Seats

**For Free Tier (new subscription):**
1. Go to License management tab
2. Enter the number of seats in the **Seats** field
3. Click **Buy seats**
4. Pay in Paddle's checkout, which opens in a new browser tab
5. The subscription is active as soon as Paddle confirms the payment: click the refresh button if it does not show yet

**For Paid Tier (existing subscription):**
1. Go to License management tab
2. Update the **Total seats** field
3. Click **Update seats**
4. Prorated charges apply automatically

> **Minimum seats**: the field will not go below 6 — the free tier already covers 5 users — nor below
> the number of active users you have. To drop below your current user count, deactivate users first
> or cancel the subscription.

---

## Subscription Management

### Viewing Your Subscription

Active subscriptions show:
- Current seat count
- Manage button to access billing portal

### Managing Your Subscription

Click **Manage subscription** to access the Paddle portal where you can:
- Update payment method
- View invoices
- Cancel subscription
- Download receipts

To update seats, use the **Total seats** field and **Update seats** button directly in the extension.


---

## Best Practices

### Before Organization Changes

1. **Export data**: Always export before major operations
2. **Communicate**: Inform project admins of changes
3. **Plan downtime**: Major purges may briefly affect performance

### License management

- Monitor user growth monthly
- Add seats proactively before hitting limits
- Deactivate people who stopped logging effort: it frees their seat and keeps their history

### Data Governance

- Establish retention policies
- Archive old data before purging
- Document who has org admin access

## Next Steps

- [Licensing](Licensing) - Detailed licensing information
- [Troubleshooting](Troubleshooting) - Common issues
