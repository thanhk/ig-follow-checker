# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.3.0] - 2026-12-23

### Added
- Clickable names with profile photos
- "Unfollowed" tab showing who has left since your earlier checks in this browser
- Search, a Hide button for each person, and an option to hide verified accounts
- Progress totals, and a warning when Instagram returns an incomplete list
- Automatic wait and retry when rate limited
- Version number and "Check for updates" link

### Changed
- Faster: both lists load at the same time, in larger pages where Instagram allows it
- Checks your own account by default when you're not on a profile page
- Offers to open Instagram when clicked on another site

### Fixed
- Closing the popup now stops loading
- Clicking the bookmark twice no longer opens two popups

## [1.2.2] - 2026-12-23

### Fixed
- "Not valid JSON" error when loading lists: replaced the old GraphQL `query_hash` requests with Instagram's friendships API

### Changed
- Wait 400ms between requests instead of 150ms
- Clearer error when Instagram returns a web page instead of data

## [1.2.1] - 2026-12-23

### Fixed
- HTTP 404 when looking up a user: Instagram removed the `topsearch` endpoint, so the user ID is now read from the profile page

## [1.2.0] - 2025-12-17

### Added
- Comprehensive inline code comments for transparency
- Security notes explaining data privacy
- LocalStorage caching for last-used username

### Changed
- Improved error messages with more context
- Better rate limiting with 150ms delays between requests

## [1.1.0] - 2025-12-01

### Added
- Modal UI overlay (no more DevTools required)
- Tabbed interface for different views
- Export options: JSON, @usernames, CSV download
- "Run again" and "Change user" buttons

### Changed
- Migrated from console-only output to full UI

## [1.0.0] - 2025-11-15

### Added
- Initial release
- Fetch followers and following via Instagram GraphQL API
- Calculate who doesn't follow back
- Console output with results
