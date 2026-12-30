# Changelog

## [1.1.5](https://github.com/JorisJonkers-dev/hindsight/compare/v1.1.4...v1.1.5) (2026-12-30)


### Bug Fixes

* **ci:** cancel superseded runs and skip label events ([#45](https://github.com/JorisJonkers-dev/hindsight/issues/45)) ([ac318cd](https://github.com/JorisJonkers-dev/hindsight/commit/ac318cdbfeafa731d3b094c7d9872b0ef76be6e9))
* **deps:** update minor and patch dependencies to v0.10.3 ([#51](https://github.com/JorisJonkers-dev/hindsight/issues/51)) ([b8c9f64](https://github.com/JorisJonkers-dev/hindsight/commit/b8c9f64a4c0db70c959107a74595291165368512))

## [1.1.4](https://github.com/JorisJonkers-dev/hindsight/compare/v1.1.3...v1.1.4) (2026-11-12)


### Bug Fixes

* **hygiene:** never cancel a run of the required hygiene checks ([#42](https://github.com/JorisJonkers-dev/hindsight/issues/42)) ([892958c](https://github.com/JorisJonkers-dev/hindsight/commit/892958cdf211a66e3e5f4da4b8cb0f42ae492d11))

## [1.1.3](https://github.com/JorisJonkers-dev/hindsight/compare/v1.1.2...v1.1.3) (2026-11-02)


### Bug Fixes

* **deploy:** reserve what hindsight-worker uses ([#32](https://github.com/JorisJonkers-dev/hindsight/issues/32)) ([488114e](https://github.com/JorisJonkers-dev/hindsight/commit/488114e83ba39df61cd06333a66ff5b0b41a7755))

## [1.1.2](https://github.com/JorisJonkers-dev/hindsight/compare/v1.1.1...v1.1.2) (2026-10-30)


### Bug Fixes

* **deploy:** right-size hindsight-api's and tei-embedding's memory requests to their use ([#29](https://github.com/JorisJonkers-dev/hindsight/issues/29)) ([f64af6f](https://github.com/JorisJonkers-dev/hindsight/commit/f64af6fefb600f31afb769dba47ad5192447fadb))

## [1.1.1](https://github.com/JorisJonkers-dev/hindsight/compare/v1.1.0...v1.1.1) (2026-10-21)


### Miscellaneous Chores

* Renovate alone updates dependencies, so Dependabot's fallback goes ([#22](https://github.com/JorisJonkers-dev/hindsight/issues/22)) ([43b9f7a](https://github.com/JorisJonkers-dev/hindsight/commit/43b9f7a9069b31beb7d24af318af316b34b44c72))

## [1.1.0](https://github.com/JorisJonkers-dev/hindsight/compare/v1.0.4...v1.1.0) (2026-10-21)


### Features

* the images lock records each image's upstream version, and an upstream bump releases ([#15](https://github.com/JorisJonkers-dev/hindsight/issues/15)) ([c5f704f](https://github.com/JorisJonkers-dev/hindsight/commit/c5f704f29c403fe8776202fc79a81140e19d5554))

## [1.0.4](https://github.com/JorisJonkers-dev/hindsight/compare/v1.0.3...v1.0.4) (2026-10-21)


### Bug Fixes

* give the control plane time for a cold start on a Pi ([#13](https://github.com/JorisJonkers-dev/hindsight/issues/13)) ([3def2a4](https://github.com/JorisJonkers-dev/hindsight/commit/3def2a4a58ea44af6a4a699831182b1be4082bb3))

## [1.0.3](https://github.com/JorisJonkers-dev/hindsight/compare/v1.0.2...v1.0.3) (2026-10-19)


### Bug Fixes

* keep the api and the worker off the nodes that boot from an SD card ([#9](https://github.com/JorisJonkers-dev/hindsight/issues/9)) ([7836531](https://github.com/JorisJonkers-dev/hindsight/commit/78365315a796ec4f2e91c9f271e29ac55237c1ff))

## [1.0.2](https://github.com/JorisJonkers-dev/hindsight/compare/v1.0.1...v1.0.2) (2026-10-18)


### Bug Fixes

* wait for both TEI servers before starting the api or the worker ([#6](https://github.com/JorisJonkers-dev/hindsight/issues/6)) ([cd90ffd](https://github.com/JorisJonkers-dev/hindsight/commit/cd90ffd60ea76a941734fbc0ede178214213fd92))

## [1.0.1](https://github.com/JorisJonkers-dev/hindsight/compare/v1.0.0...v1.0.1) (2026-10-17)


### Bug Fixes

* bound TEI's tokenizers and warmup batch, and give the reranker 2Gi ([#4](https://github.com/JorisJonkers-dev/hindsight/issues/4)) ([5480b76](https://github.com/JorisJonkers-dev/hindsight/commit/5480b764e811bd2d817c9557c5d31a3505fe71cf))

## 1.0.0 (2026-10-17)


### Features

* hindsight's api, worker, control plane and TEI images under the restricted posture, and its Project Intent ([e14e2a2](https://github.com/JorisJonkers-dev/hindsight/commit/e14e2a277d3882f8d07155e93a4ab432084ee15f))
