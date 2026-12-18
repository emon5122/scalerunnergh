# Changelog

## [1.5.2](https://github.com/emon5122/scalerunnergh/compare/v1.5.1...v1.5.2) (2026-12-18)


### Bug Fixes

* **runner:** upgrade Ubuntu packages during image build ([#16](https://github.com/emon5122/scalerunnergh/issues/16)) ([0810d19](https://github.com/emon5122/scalerunnergh/commit/0810d1967c781dc7d71e6fbe78cfdbda9dbac265))

## [1.5.1](https://github.com/emon5122/scalerunnergh/compare/v1.5.0...v1.5.1) (2026-11-24)


### Bug Fixes

* restart-spike alert, quarantine follow-ups, runner image CVEs (cards [#1250](https://github.com/emon5122/scalerunnergh/issues/1250) [#1264](https://github.com/emon5122/scalerunnergh/issues/1264) [#1146](https://github.com/emon5122/scalerunnergh/issues/1146)) ([#13](https://github.com/emon5122/scalerunnergh/issues/13)) ([8427e75](https://github.com/emon5122/scalerunnergh/commit/8427e759ae37a4ff8beaa0392d64fdcfb7491305))

## [1.5.0](https://github.com/emon5122/scalerunnergh/compare/v1.4.0...v1.5.0) (2026-11-22)


### Features

* **docker:** registry_auth for private image pulls (token file, temp docker config) ([#9](https://github.com/emon5122/scalerunnergh/issues/9)) ([13601c9](https://github.com/emon5122/scalerunnergh/commit/13601c94b43368df94ef801d2b2b2d2c6393f5c3))
* self-cleanup gc (images, build cache, native job dirs, disk pressure) + BuildKit GC daemon.json ([#11](https://github.com/emon5122/scalerunnergh/issues/11)) ([5daa3b7](https://github.com/emon5122/scalerunnergh/commit/5daa3b78f7c8ae682cb373e79ab03047f8aef52e))


### Bug Fixes

* **native:** survive read-only cleanup trees, quarantine stuck dirs (card [#1250](https://github.com/emon5122/scalerunnergh/issues/1250)) ([#12](https://github.com/emon5122/scalerunnergh/issues/12)) ([0fdeb43](https://github.com/emon5122/scalerunnergh/commit/0fdeb43fe9de2ca07f632e1ff5bb90abb820a7f1))

## [1.4.0](https://github.com/emon5122/scalerunnergh/compare/v1.3.0...v1.4.0) (2026-11-17)


### Features

* **config:** per-scale-set extra_args for the docker backend ([#6](https://github.com/emon5122/scalerunnergh/issues/6)) ([e856603](https://github.com/emon5122/scalerunnergh/commit/e85660358c0d981e0c8f4f8b77a442eae759781c))
* **docker:** per-scale-set image pull policy ([#8](https://github.com/emon5122/scalerunnergh/issues/8)) ([f8b55dd](https://github.com/emon5122/scalerunnergh/commit/f8b55dd4a9cb89f3893457d66098d09afa5d840b))

## [1.3.0](https://github.com/emon5122/scalerunnergh/compare/v1.2.0...v1.3.0) (2026-11-12)


### Features

* **images:** rust flavor ships CI release tools and a no-root sudo shim ([35fa775](https://github.com/emon5122/scalerunnergh/commit/35fa7759132095e9cebde49502a004a8b5f1bd22))
* **native:** native.run_as runs Windows jobs as NETWORK SERVICE with a restricted token ([aaf1e02](https://github.com/emon5122/scalerunnergh/commit/aaf1e025d174f244162ea662b8f12cc5088acf35))


### Bug Fixes

* normalise native.root before the run_as system-dir guard; sudo shim ignores -g ([b390f0e](https://github.com/emon5122/scalerunnergh/commit/b390f0e87eb9d945cbd7e437f62249cde4e31eae))
* review findings on run_as and the sudo shim ([7ce30a8](https://github.com/emon5122/scalerunnergh/commit/7ce30a8b350a99b568151c3c542abeb4142486f1))

## [1.2.0](https://github.com/emon5122/scalerunnergh/compare/v1.1.0...v1.2.0) (2026-11-12)


### Features

* **native:** native.env sets extra runner environment (toolchain paths, runner hooks) ([291ba70](https://github.com/emon5122/scalerunnergh/commit/291ba70fa9cce2a770fc72e18aeb55d7e54b05bf))


### Bug Fixes

* **scaler:** next job of a workflow waited ~5 min for a runner ([8b4765b](https://github.com/emon5122/scalerunnergh/commit/8b4765b65403affe3854345b2f99ad09963933c3))

## [1.1.0](https://github.com/emon5122/scalerunnergh/compare/v1.0.0...v1.1.0) (2026-11-12)


### Features

* GitHub App manifests and key conversion script for org and user installs ([4feb4d4](https://github.com/emon5122/scalerunnergh/commit/4feb4d42c71aab6b213895a649e200603c996bc9))
* **images:** rust runner flavor (rustup, clang/lld 21, cmake, glib, sqlite3, shellcheck) ([fe7e3f4](https://github.com/emon5122/scalerunnergh/commit/fe7e3f4066903f0c3146e984abc2510271101c93))

## 1.0.0 (2026-11-12)


### ⚠ BREAKING CHANGES

* new config format (host, scale_sets); env-only mode and the polling orchestrator are removed.

### Features

* add CI workflow, E2E tests, README, and .gitignore ([fc6f3fc](https://github.com/emon5122/scalerunnergh/commit/fc6f3fc89c6c7897a59939d2fd0ea4f477487faa))
* initial implementation of autoscaling ephemeral GitHub Actions runner ([09b0f1c](https://github.com/emon5122/scalerunnergh/commit/09b0f1c8ea0b72bd27393f711142f59ab69a3ea6))
* rebuild on runner scale sets with docker and native backends ([0b844af](https://github.com/emon5122/scalerunnergh/commit/0b844af017e2032d7dc7ecbac0c2e366d73a4ffb))
* runner images, drain on shutdown, deploy files and release pipeline ([b340a82](https://github.com/emon5122/scalerunnergh/commit/b340a825edde5607fe3acdf1fe379567adbdf828))


### Bug Fixes

* fifth review round (running jobs survive an API outage) ([a025b0b](https://github.com/emon5122/scalerunnergh/commit/a025b0b44d405b7bd6976f4a5fd119f86fc5f67b))
* findings from the live spike against GitHub ([a2fc92f](https://github.com/emon5122/scalerunnergh/commit/a2fc92ffe314e4f823f7396bf78ca78125be7448))
* fourth review round (never drop a job unchecked) ([8b1144c](https://github.com/emon5122/scalerunnergh/commit/8b1144c01605b816cc461dbe5a6176dcb872bdc0))
* review findings in the scale set rewrite ([0cdf00f](https://github.com/emon5122/scalerunnergh/commit/0cdf00f01d0376d1c7ca5607b6745ede91016b0e))
* second review round (error handling and backoff) ([7eff730](https://github.com/emon5122/scalerunnergh/commit/7eff73018e2098b0387bebec2a4abf21ad786450))
* third review round (runner tarball layout, redelivery, bounds) ([46d66ba](https://github.com/emon5122/scalerunnergh/commit/46d66ba1c7dec0317e92f43b2dbaa9691d7bcae7))
