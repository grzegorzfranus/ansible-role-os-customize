# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.6.1](https://github.com/grzegorzfranus/ansible-role-os-customize/compare/v2.6.0...v2.6.1) (2026-12-21)


### Dependencies

* **deps:** bump raven-actions/actionlint from 2.2.0 to 2.3.0 in the minor-and-patch group ([#60](https://github.com/grzegorzfranus/ansible-role-os-customize/issues/60)) ([e2c9149](https://github.com/grzegorzfranus/ansible-role-os-customize/commit/e2c9149e62822b9681fe77462a035d853c52117e))

## [2.6.0](https://github.com/grzegorzfranus/ansible-role-os-customize/compare/v2.5.0...v2.6.0) (2026-11-20)


### Features

* keep /tmp on disk with an age-based cleanup ([#58](https://github.com/grzegorzfranus/ansible-role-os-customize/issues/58)) ([13adf58](https://github.com/grzegorzfranus/ansible-role-os-customize/commit/13adf58fc300fe7fbfd7873c5c802bd0faa1574d))

## [2.5.0](https://github.com/grzegorzfranus/ansible-role-os-customize/compare/v2.4.0...v2.5.0) (2026-10-28)


### Features

* mark the netplan default route on-link ([#54](https://github.com/grzegorzfranus/ansible-role-os-customize/issues/54)) ([#55](https://github.com/grzegorzfranus/ansible-role-os-customize/issues/55)) ([a145e06](https://github.com/grzegorzfranus/ansible-role-os-customize/commit/a145e061fa52c7b4a0be7852703c26f2d154618c))

## [2.4.0](https://github.com/grzegorzfranus/ansible-role-os-customize/compare/v2.3.0...v2.4.0) (2026-10-28)


### Features

* keep IPv6 off on the uplink with a systemd-networkd drop-in ([#51](https://github.com/grzegorzfranus/ansible-role-os-customize/issues/51)) ([#52](https://github.com/grzegorzfranus/ansible-role-os-customize/issues/52)) ([dbab8d3](https://github.com/grzegorzfranus/ansible-role-os-customize/commit/dbab8d39d3c03a7348872eb69f0e7b16b91daee0))

## [2.3.0](https://github.com/grzegorzfranus/ansible-role-os-customize/compare/v2.2.2...v2.3.0) (2026-10-21)


### Features

* skip fwupd-refresh.service on virtual machines ([#47](https://github.com/grzegorzfranus/ansible-role-os-customize/issues/47)) ([#48](https://github.com/grzegorzfranus/ansible-role-os-customize/issues/48)) ([174be36](https://github.com/grzegorzfranus/ansible-role-os-customize/commit/174be369697a9e04eb306ffbea7ae62b3ecf02a0))

## [2.2.2](https://github.com/grzegorzfranus/ansible-role-os-customize/compare/v2.2.1...v2.2.2) (2026-10-21)


### Documentation

* **readme:** describe the current CI and release pipelines ([#45](https://github.com/grzegorzfranus/ansible-role-os-customize/issues/45)) ([#46](https://github.com/grzegorzfranus/ansible-role-os-customize/issues/46)) ([f2c82f6](https://github.com/grzegorzfranus/ansible-role-os-customize/commit/f2c82f65903f9a64e15dcd0206313a29f5194799))

## [2.2.1](https://github.com/grzegorzfranus/ansible-role-os-customize/compare/v2.2.0...v2.2.1) (2026-10-21)


### CI/CD

* **workflows:** align Dependabot, release and CI workflows with github-workflows ([#42](https://github.com/grzegorzfranus/ansible-role-os-customize/issues/42)) ([#43](https://github.com/grzegorzfranus/ansible-role-os-customize/issues/43)) ([028d8e8](https://github.com/grzegorzfranus/ansible-role-os-customize/commit/028d8e8d4af3635c63b4a9712df16a1ead926a17))

## [2.2.0](https://github.com/grzegorzfranus/ansible-role-os-customize/compare/v2.1.0...v2.2.0) (2026-10-19)


### Features

* manage third-party APT repositories as deb822 sources ([#38](https://github.com/grzegorzfranus/ansible-role-os-customize/issues/38)) ([#40](https://github.com/grzegorzfranus/ansible-role-os-customize/issues/40)) ([f5098b8](https://github.com/grzegorzfranus/ansible-role-os-customize/commit/f5098b8af01c5e9922a0e0e5c94df48ff1318d6c))

## [2.1.0](https://github.com/grzegorzfranus/ansible-role-os-customize/compare/v2.0.1...v2.1.0) (2026-09-04)


### Features

* add optional Node.js, npm and Corepack installation from NodeSource ([#35](https://github.com/grzegorzfranus/ansible-role-os-customize/issues/35)) ([#36](https://github.com/grzegorzfranus/ansible-role-os-customize/issues/36)) ([034962d](https://github.com/grzegorzfranus/ansible-role-os-customize/commit/034962d1db44b6d8c180789f9dc1c3a38c88b646))

## [2.0.1](https://github.com/grzegorzfranus/ansible-role-os-customize/compare/v2.0.0...v2.0.1) (2026-08-28)


### Bug Fixes

* close remaining Ansible standards compliance gaps ([#33](https://github.com/grzegorzfranus/ansible-role-os-customize/issues/33)) ([8a8d9bb](https://github.com/grzegorzfranus/ansible-role-os-customize/commit/8a8d9bb7a10223f1f8667c8114d1d09187fde0b5))

## [2.0.0](https://github.com/grzegorzfranus/ansible-role-os-customize/compare/v1.3.0...v2.0.0) (2026-08-28)


### ⚠ BREAKING CHANGES

* align repository standards and role compliance ([#30](https://github.com/grzegorzfranus/ansible-role-os-customize/issues/30))

### Features

* align repository standards and role compliance ([#30](https://github.com/grzegorzfranus/ansible-role-os-customize/issues/30)) ([5cbc66d](https://github.com/grzegorzfranus/ansible-role-os-customize/commit/5cbc66d13b76ec6d1723dde93735d897de7511f5))

## [1.3.0](https://github.com/grzegorzfranus/ansible-role-os-customize/compare/v1.2.7...v1.3.0) (2026-08-27)


### Features

* manage kernel parameters through a sysctl drop-in ([#27](https://github.com/grzegorzfranus/ansible-role-os-customize/issues/27)) ([ac57fd9](https://github.com/grzegorzfranus/ansible-role-os-customize/commit/ac57fd9b437d0aac8d3cc510bb7f16377fc4f3e4))

## [1.2.7](https://github.com/grzegorzfranus/ansible-role-os-customize/compare/v1.2.6...v1.2.7) (2026-07-23)


### Code Refactoring

* **os-customize:** align role with ansible skill standards ([#23](https://github.com/grzegorzfranus/ansible-role-os-customize/issues/23)) ([b9a4311](https://github.com/grzegorzfranus/ansible-role-os-customize/commit/b9a431109c4c67de8d21d1704b0b6ae409ae7f2e))

## [1.2.6](https://github.com/grzegorzfranus/ansible-role-os-customize/compare/v1.2.5...v1.2.6) (2026-07-23)


### Bug Fixes

* **os-customize:** remove ansible managed header and add apt periodic config ([#21](https://github.com/grzegorzfranus/ansible-role-os-customize/issues/21)) ([1fa1ce2](https://github.com/grzegorzfranus/ansible-role-os-customize/commit/1fa1ce2f6abbd249d616d6e5b1578b6757e1a17e))


### Miscellaneous

* **main:** release 1.2.5 ([#19](https://github.com/grzegorzfranus/ansible-role-os-customize/issues/19)) ([6ec2332](https://github.com/grzegorzfranus/ansible-role-os-customize/commit/6ec23329c07ab5bc0bb61b73a5950b6803e42516))

## [1.2.5](https://github.com/grzegorzfranus/ansible-role-os-customize/compare/v1.2.4...v1.2.5) (2026-07-21)


### Bug Fixes

* remove invalid meta/requirements.yml to fix galaxy role install ([8fb3285](https://github.com/grzegorzfranus/ansible-role-os-customize/commit/8fb3285542bb9b68540a8e5ae908fab5e6b9fe0e))

## [1.2.4](https://github.com/grzegorzfranus/ansible-role-os-customize/compare/v1.2.3...v1.2.4) (2026-07-21)


### Code Refactoring

* **compliance:** upgrade role to redhat cop standards and sync dependabot ([#17](https://github.com/grzegorzfranus/ansible-role-os-customize/issues/17)) ([4952988](https://github.com/grzegorzfranus/ansible-role-os-customize/commit/495298814fbc5dde58fd525a04e03da483a3a383))

## [1.2.3](https://github.com/grzegorzfranus/ansible-role-os-customize/compare/v1.2.2...v1.2.3) (2026-07-21)


### CI/CD

* **12:** upgrade github workflows to v3.0.1 and update documentation ([#13](https://github.com/grzegorzfranus/ansible-role-os-customize/issues/13)) ([b8f57ac](https://github.com/grzegorzfranus/ansible-role-os-customize/commit/b8f57ac8c01ecb153be7a755a3bc6d578d5b3a35))

## [1.2.2](https://github.com/grzegorzfranus/ansible-role-os-customize/compare/v1.2.1...v1.2.2) (2026-06-30)


### Miscellaneous

* migrate workflows to github-workflows and align configuration ([#9](https://github.com/grzegorzfranus/ansible-role-os-customize/issues/9)) ([025a862](https://github.com/grzegorzfranus/ansible-role-os-customize/commit/025a862bdefcc631c205d6fe568ebc8f20a73910))

## [1.2.1](https://github.com/grzegorzfranus/ansible-role-os-customize/compare/v1.2.0...v1.2.1) (2026-05-24)


### Documentation

* standardize README.md structure to match tailscale reference ([#6](https://github.com/grzegorzfranus/ansible-role-os-customize/issues/6)) ([4db4419](https://github.com/grzegorzfranus/ansible-role-os-customize/commit/4db441905b9599d3ed6a2d704e4d0369844484bb))

## [1.2.0](https://github.com/grzegorzfranus/ansible-role-os-customize/compare/v1.1.0...v1.2.0) (2026-05-22)


### Features

* **ci:** add pr-title-validation, concurrency, release metadata chec… ([#4](https://github.com/grzegorzfranus/ansible-role-os-customize/issues/4)) ([e7499ca](https://github.com/grzegorzfranus/ansible-role-os-customize/commit/e7499ca93ea7f0f35b1770e1be23c7db31991d9e))

## [1.1.0](https://github.com/grzegorzfranus/ansible-role-os-customize/compare/v1.0.3...v1.1.0) (2026-05-21)


### Features

* migrate to centralized CI, Release Please, Galaxy publish, and … ([#2](https://github.com/grzegorzfranus/ansible-role-os-customize/issues/2)) ([3097318](https://github.com/grzegorzfranus/ansible-role-os-customize/commit/3097318b15b83531cab7141dce3a6f86c2283d51))

## [1.0.3] - 2026-05-18

### Fixed
- Upgraded `actions/checkout` from v4 to v6 (Node.js 24 compatible)
- Upgraded `actions/setup-python` from v5 to v6 (Node.js 24 compatible)

### Changed
- Standardized workflow and job naming to enterprise convention (Numbered Title Case)

## [1.0.2] - 2025-11-29

### Fixed 🔧
- Fixed deprecated `ansible_os_family` and `ansible_service_mgr` variables in Molecule converge playbook.
- Added tzdata package installation in Molecule prepare step for timezone support.
- Changed test timezone to `UTC` for universal container compatibility.

## [1.0.1] - 2025-11-29

### Added ✅
- Molecule test scenario with comprehensive verification tests.
- GitHub Actions workflows for test/validation and Galaxy publishing.

### Fixed 🔧
- Updated deprecated `ansible_date_time` variable to `ansible_facts['date_time']` format in login templates.
- Ensured compatibility with Ansible 2.20+ `INJECT_FACTS_AS_VARS` deprecation.

### Changed 🔄
- Templates now use `ansible_facts['date_time']['date']` instead of `ansible_date_time.date`.
- Removed emojis from all task names for cleaner output.
- Simplified login banner by removing ASCII art logo.

## [1.0.0] - 2025-08-10
### Added ✅
- Initial role hardening to align with internal Ansible best practices.
- Role-level `.ansible-lint` and `.yamllint` configs.
- OS-specific variable loading via `first_found` pattern.
- Variable validation using dedicated `tasks/assert.yml`.
- Banner and login scripts for Debian and RedHat families.

### Fixed 🔧
- YAML lint issues (trailing spaces, newline at EOF).
- Typo in `meta/main.yml` galaxy tags (removed stray bracket).
- Replaced deprecated `with_items` with `loop`.

### Changed 🔄
- Consistent task naming with emojis per style guide.
- README: removed Molecule references; clarified requirements.

### Removed ❌
- Molecule/CI references for this role, per project policy.
