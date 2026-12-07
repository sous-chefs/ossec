# Changelog

Standardise files with files in sous-chefs/repo-management
Standardise files with files in sous-chefs/repo-management

## Unreleased

* Convert the cookbook to a full custom-resource layout under `resources/`
* Remove legacy `recipes/` and `attributes/` content
* Modernize supported platforms and align Kitchen and CI with the current matrix
* Add `LIMITATIONS.md`, resource documentation, test cookbook recipes, and resource-focused ChefSpec/InSpec coverage

## [3.0.1](https://github.com/sous-chefs/ossec/compare/v3.0.0...v3.0.1) (2026-12-07)


### Bug Fixes

* **ci:** grant PR title validation access ([800c8c2](https://github.com/sous-chefs/ossec/commit/800c8c2a08fe3610ca8320aa4d0ba7763a1cf4bb))

## [3.0.0](https://github.com/sous-chefs/ossec/compare/v2.0.18...v3.0.0) (2026-04-20)


### ⚠ BREAKING CHANGES

* Migrate to Custom Resources and remove recipes ([#194](https://github.com/sous-chefs/ossec/issues/194))

### Features

* Migrate to Custom Resources and remove recipes ([#194](https://github.com/sous-chefs/ossec/issues/194)) ([d58551d](https://github.com/sous-chefs/ossec/commit/d58551d9c602744da8801050042bdfca0e75d739))


### Bug Fixes

* **ci:** Update workflows to use release pipeline ([#188](https://github.com/sous-chefs/ossec/issues/188)) ([1cc004a](https://github.com/sous-chefs/ossec/commit/1cc004ad272354130c96be8018ccd3d17c35ee06))
* repair release workflow validation ([#195](https://github.com/sous-chefs/ossec/issues/195)) ([fb09242](https://github.com/sous-chefs/ossec/commit/fb09242543b67aafe903b465486521b00d777860))

## [2.0.18](https://github.com/sous-chefs/ossec/compare/v2.0.17...v2.0.18) (2025-10-16)


### Bug Fixes

* **ci:** Update workflows to use release pipeline ([#188](https://github.com/sous-chefs/ossec/issues/188)) ([1cc004a](https://github.com/sous-chefs/ossec/commit/1cc004ad272354130c96be8018ccd3d17c35ee06))

## [2.0.17](https://github.com/sous-chefs/ossec/compare/2.0.16...v2.0.17) (2025-10-15)


### Bug Fixes

* **ci:** Update workflows to use release pipeline ([#188](https://github.com/sous-chefs/ossec/issues/188)) ([1cc004a](https://github.com/sous-chefs/ossec/commit/1cc004ad272354130c96be8018ccd3d17c35ee06))

## 2.0.16 - *2025-09-04*

Standardise files with files in sous-chefs/repo-management

## 2.0.14 - *2024-11-18*

Standardise files with files in sous-chefs/repo-management

Standardise files with files in sous-chefs/repo-management

## 2.0.13 - *2024-07-15*

Standardise files with files in sous-chefs/repo-management

Standardise files with files in sous-chefs/repo-management

Standardise files with files in sous-chefs/repo-management

## 2.0.8 - *2023-04-07*

Standardise files with files in sous-chefs/repo-management

## 2.0.5 - *2023-04-01*

Standardise files with files in sous-chefs/repo-management

## 2.0.4 - *2023-03-20*

Standardise files with files in sous-chefs/repo-management

## 2.0.3 - *2023-03-15*

Standardise files with files in sous-chefs/repo-management

## 2.0.2 - *2023-02-23*

Standardise files with files in sous-chefs/repo-management

## 2.0.1 - *2023-02-14*

Standardise files with files in sous-chefs/repo-management

## 2.0.0 - *2023-01-12*

* Standardise files with files in sous-chefs/repo-management
* Partially modernize cookbook
   * Refactor library helper
* Properly set repositories for various supported platforms
* Cleanup and Fix CI
* Add support to various platforms
* Fix idempotency issues

## 1.2.7 - *2022-02-08*

* Standardise files with files in sous-chefs/repo-management

## 1.2.6 - *2022-02-07*

* Remove delivery folder
* Standardise files with files in sous-chefs/repo-management

## 1.2.5 - *2021-09-08*

* resolved cookstyle error: recipes/authd.rb:25:4 refactor: `Chef/Modernize/UseChefLanguageSystemdHelper`

## 1.2.4 - *2021-08-30*

* Standardise files with files in sous-chefs/repo-management

## 1.2.3 - *2021-06-01*

* resolved cookstyle error: spec/unit/recipes/agent_spec.rb:5:31 convention: `Style/ExpandPathArguments`
* resolved cookstyle error: spec/unit/recipes/client_spec.rb:5:31 convention: `Style/ExpandPathArguments`
* resolved cookstyle error: spec/unit/recipes/server_spec.rb:5:31 convention: `Style/ExpandPathArguments`

## 1.2.2 - 2020-05-14

* resolved cookstyle error: recipes/common.rb:20:35 convention: `Layout/TrailingWhitespace`
* resolved cookstyle error: recipes/common.rb:20:36 refactor: `ChefModernize/FoodcriticComments`
* resolved cookstyle error: recipes/common.rb:90:24 convention: `Layout/TrailingWhitespace`
* resolved cookstyle error: recipes/common.rb:90:25 refactor: `ChefModernize/FoodcriticComments`

## 1.2.1 - 2020-05-05

### Added

* Migration to Github Actions

### Changed

* Various Cookstyle and foodcritic fixes
* resolved cookstyle error: libraries/helpers.rb:31:18 convention: `Style/HashEachMethods`

### Deprecated

### Removed

## [1.2.0] - 2019-05-13

### Added

* Add distro based authd service name

### Changed

### Deprecated

### Removed

## [1.1.0] - 2018-08-13

* README Updates:
   * Fix broken links
   * Add reference to Wazzuh
* General updates to cookbook
   * Remove EOL distros
   * Update for current supported Chef version (13)

## [1.0.5] - 2014-04-15

* Avoid node.save to prevent incomplete attribute collections
* `dist-ossec-keys.sh` should be sorted for idempotency
* Ability to disable ossec configuration template
* Support for encrypted databags
* Support for environment-scoped searches
* Support for multiple email_to addresses

## [1.0.4] - 2013-05-14

* [COOK-2740]: Use FQDN for a client name
* [COOK-2739]: Upgrade OSSEC to version 2.7

## [1.0.2] - 2012-07-01

* [COOK-1394] - update ossec to version 2.6

## 1.0.0

* Initial/current release
