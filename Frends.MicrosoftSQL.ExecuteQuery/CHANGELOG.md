# Changelog

## [4.1.0] - 2026-12-14

### Important

- This package adds migration file (migration.json) for automatic migration. At the time of writing, this Frends feature is not available and will be added in a future Frends release.

## [4.0.0] - 2026-11-04 (UNLISTED, use 4.1.0)

> This version has been unlisted from the official NuGet feed and is no longer available for new installations or upgrades.
> Please use 4.1.0 instead; Processes already using 4.0.0 need no action.

### Changed

- Require Windows-authenticated connection strings and disable pooling when remote credentials are enabled.
- **[Breaking Change]** If no `ErrorMessageOnFailure` is set, exceptions are now rethrown instead of wrapping in general Exception.
- **[Breaking Change]** Moved `ConnectionString` from `Input` to new `Connection` tab.
- Rollback now uses a non-cancelled token so cancellation of a Process does not prevent transaction rollback.

### Added

- Added new `Connection` properties `UseGivenUserCredentialsForRemoteConnections`, `Username` and `Password` to support Windows Authentication for remote connections.

## [3.0.0] - 2026-11-04

### Changed

- Updated the task to .NET 8 and added structured error details to failed results.
- [Breaking] Removed `Result.ErrorMessage`; read failed result messages from `Result.Error.Message` instead.

## [2.3.0] - 2026-01-22

### Changed

- Improve execution of async methods.

## [2.2.0] - 2024-11-26

### Added

- Added method to form JToken from the SqlDataReader so that SqlGeography and SqlGeometry typed objects can be handled.
- Fixed how Scalar handles the data so that SqlGeography and SqlGeometry typed objects can be handled.
- Added Microsoft.SqlServer.Types version 160.1000.6 as dependency.

## [2.1.0] - 2024-09-10

### Fixed

- Fixed how null values are handled by setting them as DBNull.Value.
- Fixed how JValue parameters are handled by adding a check for those values and assigning ToString() method on the
  values.

## [2.0.0] - 2024-08-01

### Changed

- [Breaking] The task now uses Microsoft.Data.SqlClient instead of System.Data.SqlClient.

## [1.2.1] - 2024-03-01

### Changed

- Removed finally block from the Task so that the SQLConnection pool is not touched after every call to the ExecuteQuery
  method.

### Updated

- Newtonsoft.Json to version 13.0.3
- System.Data.SqlClient to version 4.8.6

## [1.2.0] - 2023-11-30

### Changed

- [Breaking] QueryParameter.Value type to object so that binary data can be used.

## [1.1.0] - 2023-01-27

### Changed

- Naming: Result.QueryResult to Result.Data.

## [1.0.0] - 2023-01-18

### Added

- Initial implementation
