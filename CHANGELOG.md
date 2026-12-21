# Changelog

## [1.0.0] - 2026-12-21

### Added
- `Dispatch`, `DeviceAuth`, `Ad`, `Unit` moved here from the alarm and admin apps (alarm versions, which had the newer fixes).
- `DeviceAuth::getVerificationUrl()` uses `ADMIN_URL`, or `ABSOLUTE_URL` when it is not set.
- Tests from both apps.
