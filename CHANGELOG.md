# Changelog

All notable changes to Chronicle are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/). While the major version is 0, a minor version can contain breaking changes.

## [Unreleased]

### Changed

- Depends on `Abderrelmsd.Bedrock` 0.6.0, `Abderrelmsd.Cipher` 0.4.0; the package version is 0.4.1.
- Requires .NET 11 (was .NET 10), with the newest stable libraries; the package version is 0.4.0.
- Now includes the work from the feature branches (`feature/microsecond-time`, `feature/outbox`); the package version is 0.3.0. Earlier history lives on those branches.
- NuGet package ID is now `Abderrelmsd.Chronicle` (the `Abderrelmsd.` prefix avoids clashes on nuget.org). Namespaces and assembly names are unchanged. Packages come from nuget.org, so the GitHub Packages feed and its sign-in are gone from `nuget.config` and CI.
- Internal package references aligned to the versions now in this set: Bedrock 0.1.0 to 0.4.1, Cipher 0.1.0 to 0.2.0.

### Added

- GitHub Actions workflow that restores, builds, tests and packs on every push and pull request.
- `SECURITY.md` and this changelog.
- Package license (MIT) and tags in the NuGet package metadata.

### Removed

- Names of unreleased packages from the feed mapping in `nuget.config`.

### Security

- `Microsoft.Bcl.Cryptography` 11.0.1, because the version other libraries bring has a known vulnerability (GHSA-jhxf-6qff-p2jg).

## [0.1.0]

The version current when this repository was made public. Earlier history was not kept in this file.
