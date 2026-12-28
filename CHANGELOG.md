# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.4.0] - 2026-12-28

### Added

- Add Renovate pull requests for GitHub skill-source updates, preserving caret version constraints and keeping updates subject to review. The current Changelog skill constraint remains `^0.7.1`. ([#23](https://github.com/php-fast-forward/http-factory/pull/23))

## [1.3.4] - 2026-12-28

### Changed

- Update the Fast Forward Changelog contributor skill to `^0.7.1` for current fragment validation and release guidance. ([#21](https://github.com/php-fast-forward/http-factory/pull/21))

## [1.3.3] - 2026-11-30

### Changed

- GitHub Actions(deps): Bump php-fast-forward/dev-tools/.github/workflows/wiki-direct.yml from 84e154046e07cafa6ac09a9e12434b1ff5dcb5e0 to 1d623bbe24c50b31ee808f84e0c701778ec225ac

  Update dependencies: `php-fast-forward/dev-tools/.github/workflows/wiki-direct.yml`.

  ([#15](https://github.com/php-fast-forward/http-factory/pull/15), @dependabot[bot])

- Group Dependabot dependency updates by ecosystem and dependency type. ([#16](https://github.com/php-fast-forward/http-factory/pull/16))
- Pin the reusable DevTools Wiki workflow to the stable v1.26.0 release so unrelated upstream commits no longer trigger SHA-only dependency updates. ([#19](https://github.com/php-fast-forward/http-factory/pull/19))

## [1.3.2] - 2026-10-25

### Changed

- GitHub Actions(deps): Bump php-fast-forward/dev-tools/.github/workflows/wiki-direct.yml from c637e7f9d8ae6059b8655996e56f6d17f874792c to 84e154046e07cafa6ac09a9e12434b1ff5dcb5e0

  Update dependencies: `php-fast-forward/dev-tools/.github/workflows/wiki-direct.yml`.

  ([#13](https://github.com/php-fast-forward/http-factory/pull/13), @dependabot[bot])

## [1.3.1] - 2026-10-25

### Changed

- Synchronize the bundled local skill automatically and trust Fast Forward Composer
  skill donors through `fast-forward/*`.
  Resolve Changelog contributor skills from stable `0.4.x` releases without a
  redundant skill allowlist.
  Load the project autoloader for PHPDoc checks when DevTools is installed as a
  dependency.

  ([#12](https://github.com/php-fast-forward/http-factory/pull/12))

### Fixed

- Inject the configured PSR-17 server-request factory into ServerRequestCreator independently of the request factory. ([#10](https://github.com/php-fast-forward/http-factory/pull/10))

## [1.3.0] - 2026-10-21

### Added

- Bundle the fast-forward-http-factory consumer skill with executable examples, optional installation guidance and Composer discovery metadata. ([#7](https://github.com/php-fast-forward/http-factory/pull/7))
- Restores the Fast Forward Container consumer skill through the existing development-only Composer skill manager, alongside the configured contributor skills, without changing runtime dependencies. ([#6](https://github.com/php-fast-forward/http-factory/pull/6))

### Changed

- Automate changelog checks, version pull requests and approved releases with Fast Forward Changelog, with the project skill available to contributors. ([#6](https://github.com/php-fast-forward/http-factory/pull/6))
- Synchronize the Config and Container consumer skills from the installed Composer dependencies through an explicit trusted-package list instead of independent GitHub sources. ([#6](https://github.com/php-fast-forward/http-factory/pull/6))
- Require fast-forward/container ^1.10 so installed Composer dependencies supply the supported Container consumer skill alongside the runtime library. ([#6](https://github.com/php-fast-forward/http-factory/pull/6))
- Restore the Changelog skill from its GitHub source during Composer installation instead of committing a generated copy and separate installation receipt. ([#6](https://github.com/php-fast-forward/http-factory/pull/6))

## [1.2.0] - 2026-03-29

**Full Changelog**: https://github.com/php-fast-forward/http-factory/compare/v1.1.1...v1.2.0

## [1.1.1] - 2025-08-01

Release notes are unavailable for this version.

## [1.1.0] - 2025-07-01

Release notes are unavailable for this version.

## [1.0.0] - 2025-05-06

Release notes are unavailable for this version.

[1.4.0]: https://github.com/php-fast-forward/http-factory/compare/v1.3.4...v1.4.0
[1.3.4]: https://github.com/php-fast-forward/http-factory/compare/v1.3.3...v1.3.4
[1.3.3]: https://github.com/php-fast-forward/http-factory/compare/v1.3.2...v1.3.3
[1.3.2]: https://github.com/php-fast-forward/http-factory/compare/v1.3.1...v1.3.2
[1.3.1]: https://github.com/php-fast-forward/http-factory/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/php-fast-forward/http-factory/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/php-fast-forward/http-factory/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/php-fast-forward/http-factory/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/php-fast-forward/http-factory/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/php-fast-forward/http-factory/releases/tag/v1.0.0
