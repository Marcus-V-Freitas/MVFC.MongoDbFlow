# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [4.0.3] - 2026-12-27

### Changed

- Updated NuGet package dependencies in `Directory.Packages.props`:
  - `MVFC.Pack.Analyzers` to `5.0.1`
  - `mongodb.driver` to `3.14.2`
  - `coverlet.collector` to `10.1.1`
  - `xunit.runner.visualstudio` to `4.0.2`
  - `xunit.v3` to `4.0.4`
  - `Microsoft.NET.Test.Sdk` to `18.13.0`
  - `Testcontainers.MongoDb` to `4.17.0`
  - `MinVer` to `8.0.0` (from `8.1.0-alpha.1`)
  - `Microsoft.Extensions.DependencyInjection` to `11.0.1` (.NET 11), `[10.0.16]` (.NET 10), and `[9.0.23]` (.NET 9)

## [4.0.2] - 2026-11-13

### Changed

- Updated MongoDB test container Docker image to `mongo:8.0.38`.

## [4.0.1] - 2026-11-13

### Changed

- Updated MongoDB test container Docker image to `mongodb/mongodb-community-server:8.0.38-ubuntu2204-slim`.

## [4.0.0] - 2026-11-13

### Added

- Added support for .NET 11 (`net11.0`) across library and test suite.
- Configured local .NET tools manifest (`.config/dotnet-tools.json`) with `dotnet-coverage` (18.12.0) and `dotnet-reportgenerator-globaltool` (5.3.11).
- Configured `global.json` with SDK roll-forward policy (`latestMajor`) and pre-release support.

### Changed

- Updated target framework of test project (`MVFC.MongoDbFlow.Tests`) to .NET 11.
- Updated NuGet package dependencies in `Directory.Packages.props`:
  - `mongodb.driver` to `3.14.0`
  - `MVFC.Pack.Analyzers` to `4.0.2`
  - `xunit.v3` to `4.0.3`
  - `Microsoft.NET.Test.Sdk` to `18.12.0`
  - Added conditional reference for `Microsoft.Extensions.DependencyInjection` `11.0.0` for .NET 11, pinned `[10.0.14]` for .NET 10, and `[9.0.13]` for .NET 9.
- Updated `build.cake` to execute local tools via `dotnet tool run` instead of ad-hoc installation.
- Overhauled GitHub Actions CI/CD workflow (`ci.yml`):
  - Added multi-SDK setup (.NET 9, 10, and 11).
  - Enforced tag verification to ensure release tags originate from `main`.
  - Added sticky pull request comments for test coverage summaries.
  - Added automated GitHub Release creation.
- Conditioned `MVFC.Pack.Analyzers` on `$(IsTestProject) != 'true'` in `Directory.Build.targets`.
- Updated documentation and badges across READMEs for .NET 9, 10, and 11 support.

## [3.3.6] - 2026-10-31

### Changed

- Updated CI workflow runner to `ubuntu-22.04` in `.github/workflows/ci.yml`.

## [3.3.5] - 2026-10-31

### Changed

- Updated MongoDB test container Docker image to `mongodb/mongodb-community-server:8.0-ubuntu2204`.

## [3.3.4] - 2026-10-31

### Changed

- Updated test execution arguments in `build.cake` to remove redundant trx logger parameter.

## [3.3.3] - 2026-10-31

### Added

- Added `global.json` to configure test runner to use `Microsoft.Testing.Platform`.

### Changed

- Minor formatting adjustments in `Directory.Build.props`.

## [3.3.2] - 2026-10-31

### Added

- Added `MVFC.Pack.Analyzers` package for centralized static code analysis.

### Changed

- Updated NuGet dependencies in `Directory.Packages.props`:
  - `mongodb.driver` to `3.13.0`
  - `coverlet.collector` to `10.1.0`
  - `xunit.runner.visualstudio` to `4.0.1`
  - `xunit.v3` to `4.0.2`
  - `Microsoft.NET.Test.Sdk` to `18.11.0`
  - `Testcontainers.MongoDb` to `4.16.0`
  - `MinVer` to `8.1.0-alpha.1`
  - `Microsoft.Extensions.DependencyInjection` to `10.0.14` (.NET 10) and pinned version `[9.0.13]` (.NET 9)
- Replaced direct `SonarAnalyzer.CSharp` reference with `MVFC.Pack.Analyzers` in `Directory.Build.targets`.
- Configured `.editorconfig` to suppress `CA2007` and `MA0004` diagnostic rules for C# files.
- Configured package metadata (`PrivateAssets` and `IncludeAssets`) for test runner dependencies (`coverlet.collector`, `xunit.runner.visualstudio`) in `MVFC.MongoDbFlow.Tests.csproj`.

## [3.3.1] - 2026-06-26

### Changed

- Updated NuGet package dependencies.

## [3.3.0] - 2026-04-03

### Added

- Integrated MinVer for automated versioning based on Git tags.

### Changed

- Refined codebase after static analysis tool integration for improved code quality.
- Enhanced CI/CD pipeline for more robust building and testing processes.
- Adapted unit tests to comply with new static analysis rules.

## [3.2.1] - 2026-03-21

### Changed

- CI/CD workflow refinements for automated publishing and coverage reporting
- Minor adjustments to Codecov configuration for status checks precision

## [3.2.0] - 2026-03-18

### Changed

- Enhanced documentation with comprehensive usage examples for the entire API surface.
- Added full multi-language support (English and Portuguese-BR) for root and package README files.

## [3.1.0] - 2026-03-18

### Added

- Comprehensive unit test suite achieving 100% line and branch coverage across the entire project.
- New asynchronous methods in `IMongoRepository`:
  - `CountAsync` for document counting.
  - `ExistsAsync` for Existence checks.
  - `FindPagedAsync` for paginated queries with optional sorting.
  - `BulkWriteAsync` for high-performance batch operations.
- Specialized BSON serializers and registrations:
  - `DateOnlySerializerRegistration` for storing `DateOnly` as strings.
  - `GuidSerializerRegistration` (Standard) and `GuidAsStringSerializerRegistration`.
  - `UtcDateTimeSerializerRegistration` to ensure global date consistency.
- `MongoTransactionScope` and enhanced `MongoUnitOfWork` for easier transaction management.

### Changed

- Standardized all unit test projects:
  - Consolidated tests into specialized classes (`MongoRepositoryTests`, `UnitOfWorkTests`, `SerializerRegistrationTests`).
  - Standardized naming convention to PascalCase for all test methods.
  - Unified code style and indentation across the test suite.
- Optimized README files:
  - Standardized project badges (CI, CodeCov, License, Platform, NuGet).
  - Added multi-language support (English and Portuguese-BR).
- Refined code coverage collection in `coverage.runsettings`:
  - Excluded `Playground`, `AppHost`, and `Tests` assemblies to ensure accurate reporting.

### Fixed

- Resolved coverage gaps in session-based execution paths and `ReplaceAsync(entity, filter)` method.
- Fixed inconsistent indentation and coding styles in the test suite.

## [1.0.2] - 2026-01-04

### Changed

- Updated project metadata and README documentation.
- Optimized NuGet package assets (reduced icon size).

## [1.0.0] - 2025-12-23

### Added

- Initial release of the MVFC.MongoDbFlow library.
- Base repository pattern for MongoDB.
- Entity mapping and collection name resolution.
- Integration with Microsoft.Extensions.DependencyInjection.

[4.0.3]: https://github.com/Marcus-V-Freitas/MVFC.MongoDbFlow/compare/v4.0.2...v4.0.3
[4.0.2]: https://github.com/Marcus-V-Freitas/MVFC.MongoDbFlow/compare/v4.0.1...v4.0.2
[4.0.1]: https://github.com/Marcus-V-Freitas/MVFC.MongoDbFlow/compare/v4.0.0...v4.0.1
[4.0.0]: https://github.com/Marcus-V-Freitas/MVFC.MongoDbFlow/compare/v3.3.6...v4.0.0
[3.3.6]: https://github.com/Marcus-V-Freitas/MVFC.MongoDbFlow/compare/v3.3.5...v3.3.6
[3.3.5]: https://github.com/Marcus-V-Freitas/MVFC.MongoDbFlow/compare/v3.3.4...v3.3.5
[3.3.4]: https://github.com/Marcus-V-Freitas/MVFC.MongoDbFlow/compare/v3.3.3...v3.3.4
[3.3.3]: https://github.com/Marcus-V-Freitas/MVFC.MongoDbFlow/compare/v3.3.2...v3.3.3
[3.3.2]: https://github.com/Marcus-V-Freitas/MVFC.MongoDbFlow/compare/v3.3.1...v3.3.2
[3.3.1]: https://github.com/Marcus-V-Freitas/MVFC.MongoDbFlow/compare/v3.3.0...v3.3.1
[3.3.0]: https://github.com/Marcus-V-Freitas/MVFC.MongoDbFlow/compare/v3.2.1...v3.3.0
[3.2.1]: https://github.com/Marcus-V-Freitas/MVFC.MongoDbFlow/compare/v3.2.0...v3.2.1
[3.2.0]: https://github.com/Marcus-V-Freitas/MVFC.MongoDbFlow/compare/v3.1.0...v3.2.0
[3.1.0]: https://github.com/Marcus-V-Freitas/MVFC.MongoDbFlow/compare/v1.0.2...v3.1.0
[1.0.2]: https://github.com/Marcus-V-Freitas/MVFC.MongoDbFlow/compare/v1.0.0...v1.0.2
[1.0.0]: https://github.com/Marcus-V-Freitas/MVFC.MongoDbFlow/releases/tag/v1.0.0