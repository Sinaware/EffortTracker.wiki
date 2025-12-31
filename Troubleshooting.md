# Troubleshooting

Common issues and solutions for Effort Tracker.

## Installation Issues

### Extension Not Visible

**Symptom**: After installation, the Effort tab doesn't appear on work items.

**Solutions**:

1. **Refresh the page**: Hard refresh with Ctrl+F5
2. **Check installation**: Go to Organization Settings > Extensions and verify Effort Tracker is installed
3. **Wait for propagation**: New installations may take a few minutes to propagate
4. **Clear browser cache**: Clear cache and cookies, then refresh

### Permission Denied

**Symptom**: "You don't have permission" error when accessing the extension.

**Solutions**:

1. Verify you have at least **Basic** access level in Azure DevOps
2. Check project permissions with your administrator
3. Ensure the extension is installed for your organization

---

## Login / Authentication Issues

### Unauthorized Error

**Symptom**: "Unauthorized" error when loading the Effort tab.

**Solutions**:

1. **Refresh the page**: Your token may have expired
2. **Sign out and back in**: From Azure DevOps, sign out completely and sign back in
3. **Check organization header**: Ensure you're accessing the correct organization

### Token Expired

**Symptom**: Errors after leaving the page open for a long time.

**Solution**: Refresh the page to get a new authentication token.

---

## Effort Logging Issues

### Cannot Add Entry

**Symptom**: Error when trying to add an effort entry.

**Possible Causes**:

1. **Validation error**: Check that hours > 0 and ≤ 24
2. **License limit**: Your organization may have exceeded its user limit
3. **Activity type missing**: Ensure activity types are configured for the project

### License Limit Reached

**Symptom**: "License limit reached" error.

**Solutions**:

1. **Check user count**: Go to Organization Settings > Effort Tracker
2. **Buy or update seats**: Use the seat controls in the License Management tab
3. **Contact admin**: Ask your org admin about upgrading

### Entry Not Appearing

**Symptom**: Added an entry but it doesn't show in the grid.

**Solutions**:

1. **Refresh the page**: The entry may need a refresh to display
2. **Check pagination**: The entry may be on a different page
3. **Check work item ID**: Ensure you're on the same work item

---

## Activity Type Issues

### No Activity Types Available

**Symptom**: Activity type dropdown is empty.

**Solutions**:

1. **Seed defaults**: Go to Project Settings > Effort Tracker > Seed Defaults
2. **Create types**: Add activity types manually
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

**Symptom**: Effort tab or Reports hub takes a long time to load.

**Solutions**:

1. **Reduce data**: Use filters to limit results
2. **Check network**: Ensure stable internet connection
3. **Reduce page size**: Use smaller page sizes for large datasets

### Timeout Errors

**Symptom**: Requests time out on large operations.

**Solutions**:

1. **Break into smaller operations**: Export/purge in smaller batches
2. **Try during off-peak hours**: Less load on servers
3. **Contact support**: For persistent issues

---

## Import Issues

### Import Fails

**Symptom**: CSV import fails with an error.

**Common Causes**:

1. **Invalid format**: Ensure CSV matches the template format
2. **Invalid date format**: Use YYYY-MM-DD (e.g., 2025-01-15)
3. **Missing columns**: All required columns must be present

### Import License Error

**Symptom**: "Import would exceed license limit"

**Cause**: The import contains new users that would push you over your seat limit.

**Solutions**:

1. **Update seats**: Increase seat count using the Update Seats button
2. **Import fewer users**: Split import into batches
3. **Remove existing users**: Purge data from inactive users

---

## Subscription Issues

### Subscription Not Showing

**Symptom**: Just subscribed but status still shows "Free".

**Solutions**:

1. **Click Refresh**: Use the refresh button in License Management
2. **Wait a moment**: Paddle webhooks may take a minute
3. **Check email**: Confirm payment was successful

### Past Due Status

**Symptom**: Subscription shows "Past Due".

**Solutions**:

1. **Update payment**: Click Manage Subscription and update payment method
2. **Check card**: Ensure card hasn't expired
3. **Check balance**: Ensure sufficient funds

### Canceled by Mistake

**Symptom**: Accidentally canceled subscription.

**Solution**: 
1. Go to **Organization Settings** > **Effort Tracker** > **License Management**
2. Purchase a new subscription
3. Your data is preserved

---

## Service Unavailable (503) Error

### Azure Table Storage Cooldown Period

**Symptom**: "Service temporarily unavailable" or 503 error after purging data.

**Cause**: Azure Table Storage has a 30-second soft-delete cooldown period. When tables are deleted and recreated (during purge operations), Azure keeps them in a "soft-delete" state for approximately 30 seconds.

**Solutions**:

1. **Wait 30 seconds**: Simply wait 30 seconds and try again
2. **Refresh the page**: After waiting, refresh the page
3. **Retry the operation**: The error is temporary and will resolve itself

**Technical Details**:
- This occurs when organization tables are purged and recreated
- During this period, all API calls may return 503
- The extension handles this gracefully with a user-friendly message
- No data is lost - this is just a timing issue

**When This Happens**:
- After using the Purge feature in Admin hub
- After org-wide data purge in Org Admin hub
- During table migration/recreation operations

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


