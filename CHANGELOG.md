# Changelog

## [1.4.2](https://github.com/roadrunner-php/version-checker/compare/v1.4.1...v1.4.2) (2026-12-16)


### Documentation

* add the Codecov badge and describe the default required version ([#39](https://github.com/roadrunner-php/version-checker/issues/39)) ([db7af96](https://github.com/roadrunner-php/version-checker/commit/db7af9601a211086124267a5bd5231eb88018d0c))


### Code Refactoring

* move Psalm to vendor-bin and upgrade to Psalm 7 ([#35](https://github.com/roadrunner-php/version-checker/issues/35)) ([e1850ba](https://github.com/roadrunner-php/version-checker/commit/e1850bad48c0d2acf47cdde26d26e033dee1d1b0))

## [1.4.1](https://github.com/roadrunner-php/version-checker/compare/v1.4.0...v1.4.1) (2026-10-19)


### Bug Fixes

* detect the RoadRunner version from roadrunner/roadrunner ([db8a121](https://github.com/roadrunner-php/version-checker/commit/db8a121133d5e378e418a38770ca67fdcb4c08c4))

## [1.4.0](https://github.com/roadrunner-php/version-checker/compare/v1.3.0...v1.4.0) (2026-10-10)


### Features

* rename the package to roadrunner/version-checker ([#29](https://github.com/roadrunner-php/version-checker/issues/29)) ([07e19c9](https://github.com/roadrunner-php/version-checker/commit/07e19c9cf8a59bd5fc0f7b05b2d0aee616efef20))


### Documentation

* refresh README header, badges and examples ([#25](https://github.com/roadrunner-php/version-checker/issues/25)) ([e354cfb](https://github.com/roadrunner-php/version-checker/commit/e354cfb6937ae01538a2fb389712aa0008dabeb6))

## [1.3.0](https://github.com/roadrunner-php/version-checker/compare/v1.2.0...v1.3.0) (2026-10-09)


### Features

* require PHP 8.2 ([fed9fef](https://github.com/roadrunner-php/version-checker/commit/fed9fefb26951c29bba42fc9a4c3b261c88c616d))


### Bug Fixes

* normalize versions in `Comparator::compare()` ([870920b](https://github.com/roadrunner-php/version-checker/commit/870920b32360143016ed73fdc7d8de323433e6b0))
* take the minimum of `||` constraints in RoadRunner release order ([cfe7a0f](https://github.com/roadrunner-php/version-checker/commit/cfe7a0fdb880bb3dc1a77af46cf557bf497d0a00))


### Code Refactoring

* fix psalm 6 issues ([a805e3f](https://github.com/roadrunner-php/version-checker/commit/a805e3f04075630fcb8465f7c45b7a34d9779f34))

## [1.2.0](https://github.com/roadrunner-php/version-checker/compare/v1.1.0...v1.2.0) (2026-10-09)


### Features

* support RoadRunner v3 ([#16](https://github.com/roadrunner-php/version-checker/issues/16)) ([99fc4f5](https://github.com/roadrunner-php/version-checker/commit/99fc4f514292e2c429412ce62d0ce30ca0a408ac))
