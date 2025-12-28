# Changelog

All notable changes to Effort Tracker are documented here.

## [1.0.101] - 2025-12-27

### Fixed
- Subscription status now correctly shows "Paused", "Past Due", or falls back to "Free" when canceled
- Users without display names now appear in the Organization Users grid (previously hidden)
- User count in License Management now matches Organization Users grid count
- Fixed 500 error on `subscription.resumed` webhook when `customer_id` is not present

### Changed
- Improved subscription status handling for non-active states
- Organization Users grid shows User ID even when display name is not available

