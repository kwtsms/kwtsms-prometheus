# Changelog

## [1.1.0] - 2026-12-28

### Added

- Grafana Alerting: setup steps for a Webhook contact point, and alerts with different names in one notification are each named in the SMS.

### Changed

- Uses kwtsms-go 0.6.1: error codes ERR034 to ERR037, credits with decimals in the log.

### Fixed

- The page limit counts characters such as [ and ] as two, so a long SMS stays inside `MAX_PAGES`.

## [1.0.0] - 2026-11-06

### Added

- Alertmanager webhook receiver: one SMS per alert group, recipients per receiver.
- Docker image.
