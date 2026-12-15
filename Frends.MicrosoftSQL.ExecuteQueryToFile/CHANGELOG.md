# Changelog

## [3.2.0] - 2026-12-14

### Important

- This package adds migration file (migration.json) for automatic migration. At the time of writing, this Frends feature is not available and will be added in a future Frends release.

### Changed
- update CsvHelper to 33.1.0 for compatibility with other tasks.

## [3.1.0] - 2026-11-09 (UNLISTED, use 3.2.0)

> This version has been unlisted from the official NuGet feed and is no longer available for new installations or upgrades.
> Please use 3.2.0 instead; Processes already using 3.x need no action.

### Changed

- Require Windows-authenticated connection strings and disable pooling when remote credentials are enabled.

### Added

- Added new `Connection` properties `UseGivenUserCredentialsForRemoteConnections`, `Username` and `Password` to support Windows Authentication for remote connections.

## [3.0.0] - 2026-11-02 (UNLISTED, use 3.2.0)

> This version has been unlisted from the official NuGet feed and is no longer available for new installations or upgrades.
> Please use 3.2.0 instead; Processes already using 3.x need no action.

### Changed
- **[Breaking Change]**Moved the `ConnectionString` from the Input tab to a new Connection tab.
- Added success and error fields to the task result and failure-related options.
- Added configurable exception handling and structured error details to the task result.
- Updated the task and tests to target .NET 8.

### Added
- New `ThrowErrorOnFailure` and `ErrorMessageOnFailure` properties in `Options` tab to control error handling behavior.

## [2.5.0] - 2026-10-16
### Fixed
- Fixed default JsonOptions.TimeFormat format to Text from Expression.

## [2.4.0] - 2026-09-07
### Added
- Added JSON output support to the ExecuteQueryToFile method, allowing SQL query results to be streamed directly to a JSON file.

## [2.3.0] - 2026-01-30
### Fixed
- Fixed an issue that was causing problems with Frends processes' cleanup and assembly unloading.

## [2.2.0] - 2026-01-22

### Changed

- Improve execution of async methods.

## [2.1.0] - 2024-12-16

### Added

- Added Microsoft.SqlServer.Types dependency so that SqlGeography and SqlGeometry typed objects can be handled.

## [2.0.0] - 2024-08-05

### Changed

- [Breaking] The task now uses Microsoft.Data.SqlClient instead of System.Data.SqlClient.

## [1.0.1] - 2024-02-12

### Fixed

- Fixed handling of null query parameters by changing the parameter value to DBNull.Value.

## [1.0.0] - 2024-02-07

### Changed

- Initial implementation
