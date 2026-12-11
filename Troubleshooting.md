# Troubleshooting

Common issues and solutions for Effort Tracker.

## Installation Issues

### Extension Not Visible

**Symptom**: After installation, the Effort Tracker tab doesn't appear on work items.

**Solutions**:

1. **Refresh the page**: Hard refresh with Ctrl+F5
2. **Check installation**: Go to Organization Settings > Extensions and verify Effort Tracker is installed
3. **Wait for propagation**: New installations may take a few minutes to propagate
4. **Clear browser cache**: Clear cache and cookies, then refresh

### Azure DevOps Server

Effort Tracker is for Azure DevOps Services (cloud) only. The Marketplace doesn't offer it for Azure DevOps Server, and
an older install on a server can't sign in.

### Quick Timer Not Visible on Work Items

**Symptom**: the Start / Stop / Add control is not on the work item form. Teams upgrading from 1.3.0
or earlier see it disappear, because it used to be added to every work item type automatically.

**Cause**: as of **1.4.0** the Quick Timer is an optional custom control. It is not on any form until
an administrator places it — that is what makes it free for organizations that do not want it. This
is expected behaviour, not a failed installation.

**Solutions**:

1. Have an Organization Administrator add it: **Organization Settings > Process** > an **inherited**
   process > work item type > **Layout > Add custom control** > **Effort Tracker**. Repeat per work
   item type. See [Org Admin Guide](Org-Admin-Guide#adding-the-quick-timer-to-work-item-forms)
2. **Using a built-in process?** Azure DevOps locks Agile, Scrum, Basic and CMMI, so the control
   cannot be added to them. Create an inherited copy of the process, switch the project to it, then
   add the control
3. **No time is lost in the meantime.** The **Effort Tracker** tab is unaffected and needs no setup —
   entries can be added and timers started and stopped there exactly as before

### Permission Denied

**Symptom**: "You don't have permission" error when accessing the extension.

**Solutions**:

1. Verify you have at least **Basic** access level in Azure DevOps
2. Check project permissions with your administrator
3. Ensure the extension is installed for your organization

### Administrator Rights Not Recognized

**Symptom**: someone who should be an administrator still sees only their own records, cannot edit
others' entries, or is blocked by Tracking control.

**Work through these in order**:

1. **Wait out the cache, or reset it.** Azure DevOps does not notify us when group or team membership
   changes, so a change takes up to the *authorization cache* window to appear (default 1 minute).
   **Organization Settings > Effort Tracker > Settings > Reset now** on the Admin status card
   applies it instantly.
2. **Confirm which group grants it.** Only three memberships make someone an administrator: the
   project's **Project Administrators** group, the configured **additional-admin group**, and the
   organization's **Project Collection Administrators** group. Nested groups inside those do count.
3. **Cannot open Project Settings at all?** Azure DevOps controls that hub, and someone who is an
   administrator only through the additional-admin group is not a real Project Administrator, so the
   hub stays hidden. Their rights still apply in the work item tab and the Reports hub.

> **Note**: if nobody is recognised as an administrator anywhere, Azure DevOps may be refusing the
> extension's permission check altogether — usually a pending extension update that an Organization
> Administrator has to approve under **Organization Settings > Extensions**.

### "Couldn't check your permissions"

**Symptom**: Project Settings or Organization Settings says *Couldn't check your permissions* instead of opening.

**Cause**: Azure DevOps didn't answer, twice, when Effort Tracker asked whether you are an administrator. It is not
Access denied, and nothing was changed or remembered.

**Solution**: wait a moment and press **Reload**.

---

## Login / Authentication Issues

### Unauthorized Error

**Symptom**: "Unauthorized" error when loading the Effort Tracker tab.

**Solutions**:

1. **Refresh the page**: Your token may have expired
2. **Sign out and back in**: From Azure DevOps, sign out completely and sign back in
3. **Check organization header**: Ensure you're accessing the correct organization

### Token Expired

**Symptom**: Errors after leaving the page open for a long time.

**Solution**: Refresh the page to get a new authentication token.

### API Returns "Invalid or expired token"

**Symptom**: `401 {"error":"Invalid or expired token, or no access to organization"}` from the public
API.

**Cause**: the Personal Access Token was rejected — expired, revoked, scoped wrongly, or issued for a
different organization than the one in `X-Organization`.

**Solutions**:

1. Confirm the PAT has not expired and covers the organization you are calling
2. Check the `X-Organization` value matches that organization exactly
3. Confirm the service itself is healthy with `GET /api/v1/health`, which needs no token

> A message about *not reaching Azure DevOps* means the opposite situation — the token was never
> checked because the call to Azure DevOps failed. Retry.

---

## Effort Logging Issues

### After renaming a project

A project renamed in Azure DevOps keeps its effort records, settings, activity types and saved views under its new
name, and a new project given the old name starts empty. Three things to know:

1. **Projects renamed before Effort Tracker's update of December 2026** keep their earlier records under the old name;
   Organization Settings' export has them.
2. **The public API and the Power BI feed** find a renamed project by its new name once someone has opened Effort
   Tracker in it, and by its old name until a new project takes that name.
3. **Records keep the area path they were saved with**, so older records' paths start with the old project name.

### Cannot Add Entry

**Symptom**: Error when trying to add an effort entry.

**Possible Causes**:

1. **Validation error**: Check that hours > 0 and ≤ 24, and notes are at most 255 characters
2. **License limit**: Your organization may have exceeded its user limit
3. **Activity type missing**: Ensure activity types are configured for the project
4. **Tracking control**: The date may be locked — see [Period Locked](#period-locked)
5. **Deactivated account**: A deactivated account is read-only — see
   [Account Deactivated](#account-deactivated)
6. **Submitted or approved week**: see [Week Submitted or Approved](#week-submitted-or-approved)
7. **"Could not reach Azure DevOps to validate the token. Please retry."**: Azure DevOps didn't answer the sign-in check
   in time, so nothing was saved. Try again

### Period Locked

**Symptom**: `PERIOD_LOCKED` — "this period is locked" when adding or editing an entry.

**Cause**: Your project's **Tracking control** settings block that date. One of:

- the entry is older than the *Lock effort older than N days* window,
- the date is in the future and *Prevent effort on future dates* is on,
- the work item has been closed longer than the *Lock effort on closed work items* window.

**Solutions**:

1. Log the time within the allowed window
2. Ask a Project Administrator to log it for you — administrators bypass all locks
3. Ask a Project Administrator to relax the setting in **Project Settings > Effort Tracker Settings > Options**

> The date field does not grey out locked dates: enforcement happens on the server, so you see the
> refusal after pressing **Add**.

### Week Submitted or Approved

**Symptom**: Adding or changing effort is refused because the week (or month) is submitted or approved.

**Solution**: A submitted period is locked while it waits: **Withdraw** it in My Effort Records to change it. An approved
period stays locked, for administrators too; an approver can **Reopen** it in Effort Approvals. See [Approvals](Approvals).

### Submitting or Deciding Is Refused

**Symptom**, with what to do:

- "Approval of effort is by week (or month) here now: the page reloads to show it." An administrator switched between
  weekly and monthly approval while the page was open. Let it reload, then submit the period it shows.
- "Nothing is logged in this week (or month): there's no effort to submit." Add effort to the period first.
- "Choose your approver from the list: that one doesn't approve your effort here." The person picked beside **Submit**
  no longer approves your effort (they left the approvers group, for example). Pick another from the list.
- "This was sent to {name}: they or an administrator decide it." Where submissions go to a chosen approver, only that
  approver or an administrator among the approvers can approve or send back the period, and the administrator can
  **Reassign** it.

See [Approvals](Approvals).

### Account Deactivated

**Symptom**: `USER_DEACTIVATED` — "your account has been deactivated in this organization".

**Cause**: An administrator deactivated the account to free a licensed seat. It becomes read-only:
existing entries remain and still appear in reports, but nothing new can be added or edited.

**Solution**: ask an administrator to reactivate you in **Project Settings > Effort Tracker Settings > Users**
or **Organization Settings > Effort Tracker > License management**. Reactivation needs a free seat.

> Stopping a running timer still works while deactivated, so time you had already started tracking is
> not lost.

### License Limit Reached

**Symptom**: "License limit reached" or "Free tier limit reached", a reactivation that reports the organization is at
capacity, or a stopped timer saying "The timer's 0:42 was not saved." with the same reason.

**Cause**: someone without effort records takes a seat with their first entry, and none was free. A timer they had
started is not saved then ([Licensing](Licensing#a-timer-takes-its-seat-when-it-stops)); add the time with **Add effort**
once a seat is free.

**Solutions**:

1. **Check user count**: Go to Organization Settings > Effort Tracker
2. **Free a seat**: Deactivate a user who no longer needs one — their history is kept
3. **Buy or update seats**: Use the seat controls in the License management tab (minimum 6 seats)
4. **Contact admin**: Ask your org admin about upgrading

### Work Item Search Finds Nothing

**Symptom**: in My Effort Records' add row or the Add effort dialog, typing words from a title shows a message instead of
work items.

- **"Azure DevOps took too long to answer: type again to retry."** The search waits 10 seconds for Azure DevOps; change
  the text to search again.
- **"Searching by title is not available here: type the work item ID instead."** Azure DevOps refused the title search;
  type the number.
- **"Not in *project*: open My Effort Records in that work item's project."** Effort is recorded in the work item's own
  project.

### Entry Not Appearing

**Symptom**: Added an entry but it doesn't show in the grid.

**Solutions**:

1. **Refresh the page**: The entry may need a refresh to display
2. **Check pagination**: The entry may be on a different page
3. **Check work item ID**: Ensure you're on the same work item

---

## Activity Type Issues

### No Activity types Available

**Symptom**: Activity type dropdown is empty.

**Solutions**:

1. **Create types**: Go to Project Settings > Effort Tracker Settings and add activity types manually
2. **Refresh the page**: Activity types are seeded automatically on first use
3. **Check project**: Ensure you're in the correct project

---

## Reports Issues

### Query Returns No Results

**Symptom**: Running a query returns empty results.

**Solutions**:

1. **Check filters**: Remove or adjust filters
2. **Check date range**: Ensure dates are correct
3. **Check project**: Ensure you're in the right project
4. **Try without filters**: Run with no filters to see all data

### Export Fails

**Symptom**: CSV export fails or downloads empty file.

**Solutions**:

1. **Run query first**: Ensure the query returns results before exporting
2. **Check browser**: Try a different browser
3. **Disable popup blocker**: Ensure downloads aren't being blocked

---

## Performance Issues

### Slow Loading

**Symptom**: Effort Tracker tab or Reports hub takes a long time to load.

**Solutions**:

1. **Reduce data**: Use filters to limit results
2. **Check network**: Ensure stable internet connection
3. **Reduce page size**: Use smaller page sizes for large datasets

### "Effort Tracker is moving this organization's data … try again in a minute"

**Symptom**: A page says "Effort Tracker is moving this organization's data to its new storage. Please try again in a
minute." At an organization's very first use it may instead say the service is temporarily unavailable and to wait 30
seconds.

**Cause**: Effort Tracker is setting up or moving your organization's data. This happens at its first use, and once
after the update that keeps each organization's data under its Azure DevOps id, while its records are copied. A large
organization's copy can take a minute or two.

**Solutions**:

1. **Wait a minute and try again.** What the page was saving when it said this wasn't saved: save it again.
2. **Contact support** if it lasts more than 5 minutes.

### "Effort Tracker didn't answer"

**Symptom**: "Effort Tracker didn't answer (POST /api/effortlogs). Please try again." after saving, or with another
request named.

**Solution**: The connection dropped before an answer came, so the save may have been made. Open **My Effort Records**
(or refresh the work item's Effort Log) and check before adding it again. Reading pages can simply be reloaded.

### Timeout Errors

**Symptom**: Requests time out on large operations.

**Solutions**:

1. **Break into smaller operations**: Export/purge in smaller batches
2. **Contact support**: For persistent issues

---

## Import Issues

### Import Fails

**Symptom**: CSV import fails with an error.

**Common Causes**:

1. **Invalid format**: Ensure CSV matches the template format
2. **Invalid date format**: Use YYYY-MM-DD (e.g., 2025-01-15)
3. **Missing columns**: All required columns must be present
4. **Unknown activity type**: the name must match one of the project's activity types
5. **Notes too long**: at most 255 characters
6. **Deactivated person**: rows for a deactivated user are refused; reactivate them first

**"The import stopped after N of M effort records"**: a big file goes in parts of 1,000, and one part failed. The
records before it are saved. Import the same file again: the saved ones are written again, not added twice, and the
rest are added.

**"An import takes at most 20,000 effort records a request"**: an older version of the extension sent the whole file
at once. Reload the page to get the current version, which sends it in parts, or split the file.

### Import License Error

**Symptom**: "Import would exceed license limit"

**Cause**: The import contains new users that would push you over your seat limit.

**Solutions**:

1. **Update seats**: Increase seat count using the Update seats button
2. **Import fewer users**: Split import into batches
3. **Free seats**: Deactivate people who no longer log effort; their history is kept

---

## Subscription Issues

### Subscription Not Showing

**Symptom**: Just subscribed but status still shows "Free".

**Solutions**:

1. **Click Refresh**: Use the refresh button in License management
2. **Wait a moment**: Paddle webhooks may take a minute
3. **Check email**: Confirm payment was successful

### Past Due Status

**Symptom**: Subscription shows "Past Due".

**Solutions**:

1. **Update payment**: Click Manage subscription and update payment method
2. **Check card**: Ensure card hasn't expired
3. **Check balance**: Ensure sufficient funds

### Canceled by Mistake

**Symptom**: Accidentally canceled subscription.

**Solution**: 
1. Go to **Organization Settings** > **Effort Tracker** > **License management**
2. Purchase a new subscription
3. Your data is preserved. If the cancellation deactivated anyone (more than 5 people were active), reactivate them in
   License management

---

## Browser Compatibility

### Supported Browsers

- Microsoft Edge (Chromium)
- Google Chrome
- Mozilla Firefox
- Safari (latest)

### Known Issues

- **Internet Explorer**: Not supported
- **Edge Legacy**: Not supported
- **Private/Incognito**: May have issues with authentication

---

## Getting Help

### Before Contacting Support

1. Note the exact error message
2. Screenshot the error
3. Note the steps to reproduce
4. Check this troubleshooting guide

### Contact Support

- **Documentation**: [GitHub Wiki](https://github.com/Sinaware/EffortTracker/wiki)
- **Email**: support@sinaware.com
- **GitHub Issues**: [Create an issue](https://github.com/Sinaware/EffortTracker/issues)

### Information to Include

- Azure DevOps organization name
- Project name
- Browser and version
- Steps to reproduce
- Screenshots
- Error messages


