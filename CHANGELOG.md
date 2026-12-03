# Changelog

## [0.33.2](https://github.com/openlayer-ai/openlayer-ts/compare/v0.33.1...v0.33.2) (2026-12-03)


### Chores

* **security:** bump uuid and patch vulnerable lockfile deps for dependabot alerts ([#237](https://github.com/openlayer-ai/openlayer-ts/issues/237)) ([d990c66](https://github.com/openlayer-ai/openlayer-ts/commit/d990c66bf98e5ea39376109b995ce6913e123162))

## [0.33.1](https://github.com/openlayer-ai/openlayer-ts/compare/v0.33.0...v0.33.1) (2026-11-03)


### Bug Fixes

* **deps:** bump zod, body-parser and follow-redirects ([#236](https://github.com/openlayer-ai/openlayer-ts/issues/236)) ([6a2776c](https://github.com/openlayer-ai/openlayer-ts/commit/6a2776cc9788f19b8586d4bca1a5e9c8fdfb319b))


### Chores

* **deps:** bump vulnerable transitive dev dependencies ([#235](https://github.com/openlayer-ai/openlayer-ts/issues/235)) ([11b50e4](https://github.com/openlayer-ai/openlayer-ts/commit/11b50e49cb36da97f8fa99857920095f7213f668))
* **deps:** patch vulnerable dependencies in examples and dev lockfile ([73a80b5](https://github.com/openlayer-ai/openlayer-ts/commit/73a80b5bad300252743e9e0b2afd280ad62a1b7e))
* **deps:** patch vulnerable dependencies in examples and dev lockfile ([ede0b15](https://github.com/openlayer-ai/openlayer-ts/commit/ede0b1593bde1bda955d7f40a562bae9c598718b))

## [0.33.0](https://github.com/openlayer-ai/openlayer-ts/compare/v0.32.0...v0.33.0) (2026-09-29)


### Features

* **api:** add API key CRUD, expiry, and rotation ([52f5ed1](https://github.com/openlayer-ai/openlayer-ts/commit/52f5ed173313298b3e9ed240970f1a7554bf0027))
* **api:** add API key CRUD, expiry, and rotation ([28f4680](https://github.com/openlayer-ai/openlayer-ts/commit/28f4680f3122755445d364a9e894278756edb08b))


### Chores

* **stlc:** seal custom-code tracking files ([52ee00e](https://github.com/openlayer-ai/openlayer-ts/commit/52ee00eca224e15bfc0aadc79a0edabe960a3113))
* **stlc:** seal custom-code tracking files ([a2b1eb8](https://github.com/openlayer-ai/openlayer-ts/commit/a2b1eb838f9c0a975624fbe005f3313ba34515da))

## [0.32.0](https://github.com/openlayer-ai/openlayer-ts/compare/v0.31.0...v0.32.0) (2026-09-24)


### Features

* **OPEN-11883:** add attachments/multimodal subsystem (parity with Python) ([033d210](https://github.com/openlayer-ai/openlayer-ts/commit/033d21029dcc7beb28aa14802695d1b6ad6cd239))
* **OPEN-12792:** add Azure AI Speech tracer ([6b195db](https://github.com/openlayer-ai/openlayer-ts/commit/6b195db77502af48e99a93c73a64033a7c9753b7))
* **OPEN-12792:** attach Speech audio in the TypeScript tracer ([b4a6022](https://github.com/openlayer-ai/openlayer-ts/commit/b4a6022ea3a189de3ce88582df3305f79b5314df))


### Bug Fixes

* **OPEN-11883:** snapshot attachment bytes and walk all plain-object values ([90c248f](https://github.com/openlayer-ai/openlayer-ts/commit/90c248febc996ffc44e8c6c06d190e75058d113a))
* **OPEN-12792:** redact credentials from Speech errors; label audio by its real encoding ([2dca55f](https://github.com/openlayer-ai/openlayer-ts/commit/2dca55f26a13af10017023131686e857d63c1df9))
* **OPEN-12792:** trace a Speech call once when the caller's callback throws ([3c7085e](https://github.com/openlayer-ai/openlayer-ts/commit/3c7085e370f79a4d1e5440f246ffc1294cb6e0e2))


### Documentation

* **OPEN-11883:** add an attachments tracing example ([75c7e55](https://github.com/openlayer-ai/openlayer-ts/commit/75c7e552418e65461bbd286a3bcc7f3a6fd0a7cd))

## [0.31.0](https://github.com/openlayer-ai/openlayer-ts/compare/v0.30.1...v0.31.0) (2026-09-21)


### Features

* **governance:** add the governance write endpoints and generate governance SDK methods ([f1e2f80](https://github.com/openlayer-ai/openlayer-ts/commit/f1e2f8084653f2d394d640415682fbe7008c5098))
* **stlc:** add stlc workspace and CI automation ([f173f09](https://github.com/openlayer-ai/openlayer-ts/commit/f173f096b49bca1540b056f23979b71efa25666b))


### Chores

* **ci:** point stlc workflows at openlayer-ai ([592a666](https://github.com/openlayer-ai/openlayer-ts/commit/592a66637ca7dd29e3e8d8ab62139560650ea192))


### Documentation

* **closes OPEN-9410:** expose the governance framework endpoints ([43b38ab](https://github.com/openlayer-ai/openlayer-ts/commit/43b38ab472dc6cd9268b67dc176643f5dd3dbbb6))

## 0.30.1 (2026-07-11)

Full Changelog: [v0.30.0...v0.30.1](https://github.com/openlayer-ai/openlayer-ts/compare/v0.30.0...v0.30.1)

### Chores

* **internal:** codegen related update ([ea4caab](https://github.com/openlayer-ai/openlayer-ts/commit/ea4caabf02e3ef72b6eb571865643773482d25c9))

## 0.30.0 (2026-07-01)

Full Changelog: [v0.29.1...v0.30.0](https://github.com/openlayer-ai/openlayer-ts/compare/v0.29.1...v0.30.0)

### Features

* **api:** manual updates ([b962e62](https://github.com/openlayer-ai/openlayer-ts/commit/b962e62df8139ad9eb58eb19613e2a3d9fc0db0d))

## 0.29.1 (2026-06-17)

Full Changelog: [v0.29.0...v0.29.1](https://github.com/openlayer-ai/openlayer-ts/compare/v0.29.0...v0.29.1)

### Bug Fixes

* **client:** send content-type header for requests with an omitted optional body ([71fadef](https://github.com/openlayer-ai/openlayer-ts/commit/71fadefad05a5dd8e71ffc4b1347f917050ec718))
* **closes OPEN-11316:** support @langchain/core v1 + LangGraph metadata mapping ([dda6be0](https://github.com/openlayer-ai/openlayer-ts/commit/dda6be0347534d36713cb854142854c3c9251f12))

## 0.29.0 (2026-06-16)

Full Changelog: [v0.28.0...v0.29.0](https://github.com/openlayer-ai/openlayer-ts/compare/v0.28.0...v0.29.0)

### Features

* **tracing:** promote session_id/user_id to first-class stream columns ([a7a2a19](https://github.com/openlayer-ai/openlayer-ts/commit/a7a2a19651fbcba62b32d4f274b4e1ea4ee2f2a7))

## 0.28.0 (2026-06-16)

Full Changelog: [v0.27.4...v0.28.0](https://github.com/openlayer-ai/openlayer-ts/compare/v0.27.4...v0.28.0)

### Features

* **tracing:** offline buffering & failure-resilient tracing ([de5365f](https://github.com/openlayer-ai/openlayer-ts/commit/de5365fe1331b61651014e4385d55c4cf04bc300))

## 0.27.4 (2026-06-11)

Full Changelog: [v0.27.3...v0.27.4](https://github.com/openlayer-ai/openlayer-ts/compare/v0.27.3...v0.27.4)

### Bug Fixes

* **langchain:** align LangChain/LangGraph tracing with the Python SDK ([11d1039](https://github.com/openlayer-ai/openlayer-ts/commit/11d103986778f567c54227dc1721513668142083))

## 0.27.3 (2026-05-28)

Full Changelog: [v0.27.2...v0.27.3](https://github.com/openlayer-ai/openlayer-ts/compare/v0.27.2...v0.27.3)

### Bug Fixes

* **typescript:** upgrade tsc-multi so that it works with Node 26 ([aa572a7](https://github.com/openlayer-ai/openlayer-ts/commit/aa572a703b443fafda279943de557e7deeef0925))


### Chores

* **internal:** codegen related update ([d15780c](https://github.com/openlayer-ai/openlayer-ts/commit/d15780c00234732af4138b8167bf0a4869904a5c))
* redact api-key headers in debug logs ([ebba045](https://github.com/openlayer-ai/openlayer-ts/commit/ebba045dd921afc4b72e43e0bfb876ceb5a1b3eb))
* **tests:** remove redundant File import ([e44e6e8](https://github.com/openlayer-ai/openlayer-ts/commit/e44e6e809634df5cc744dd60d4f216dcba806fad))

## 0.27.2 (2026-05-07)

Full Changelog: [v0.27.1...v0.27.2](https://github.com/openlayer-ai/openlayer-ts/compare/v0.27.1...v0.27.2)

### Chores

* **closes OPEN-9575:** pin fast-xml-parser, protobufjs, yaml to fix CVEs ([67d9b00](https://github.com/openlayer-ai/openlayer-ts/commit/67d9b00968c1a3df95daaf0f8d7c308dbc87e42e))
* **format:** apply prettier to MIGRATION.md ([0c3ce26](https://github.com/openlayer-ai/openlayer-ts/commit/0c3ce26a846ffa190b4d41e4d178e6466cbbcd1f))
* **format:** run eslint and prettier separately ([679cec5](https://github.com/openlayer-ai/openlayer-ts/commit/679cec5e24f47f8c9734ffb926e4c748be978de1))
* **internal:** codegen related update ([141810c](https://github.com/openlayer-ai/openlayer-ts/commit/141810c4fe21c6558cca07aca74384405c853057))
* **internal:** version bump ([3d807a7](https://github.com/openlayer-ai/openlayer-ts/commit/3d807a7b2babc548a4f05e84181b8e6974b2dac3))

## 0.27.1 (2026-05-06)

Full Changelog: [v0.27.0...v0.27.1](https://github.com/openlayer-ai/openlayer-ts/compare/v0.27.0...v0.27.1)

### Chores

* **closes OPEN-9575:** typescript client high vulnerabilities ([138af1b](https://github.com/openlayer-ai/openlayer-ts/commit/138af1b2338a1678daa8fae4e1afc3fbac6cb8b0))

## 0.27.0 (2026-04-30)

Full Changelog: [v0.26.2...v0.27.0](https://github.com/openlayer-ai/openlayer-ts/compare/v0.26.2...v0.27.0)

### Features

* support setting headers via env ([e064eb3](https://github.com/openlayer-ai/openlayer-ts/commit/e064eb369f8122dc0b6bbf060732fd8f109d16a7))


### Chores

* **internal:** codegen related update ([bda06c7](https://github.com/openlayer-ai/openlayer-ts/commit/bda06c74efa5155532b0838700731dfbc90ebda1))
* **security:** remove package-lock.json to resolve CVE alerts ([3147ffd](https://github.com/openlayer-ai/openlayer-ts/commit/3147ffd8a236894cf819d73b736a83d89c299f41))

## 0.26.2 (2026-04-23)

Full Changelog: [v0.26.1...v0.26.2](https://github.com/openlayer-ai/openlayer-ts/compare/v0.26.1...v0.26.2)

### Chores

* **internal:** codegen related update ([f797121](https://github.com/openlayer-ai/openlayer-ts/commit/f797121f638c6657f54c2a0902f010129499cdad))
* **internal:** more robust bootstrap script ([61c63c5](https://github.com/openlayer-ai/openlayer-ts/commit/61c63c56f651c421b1b66fe7ecb0f2d6c0330969))
* **tests:** bump steady to v0.22.1 ([01b42af](https://github.com/openlayer-ai/openlayer-ts/commit/01b42af4a9d207aace6e23c1435106d6f2d789bd))

## 0.26.1 (2026-04-10)

Full Changelog: [v0.26.0...v0.26.1](https://github.com/openlayer-ai/openlayer-ts/compare/v0.26.0...v0.26.1)

### Chores

* **internal:** codegen related update ([414ebb8](https://github.com/openlayer-ai/openlayer-ts/commit/414ebb846f0ef8519c558b01d524820dca2798d1))


### Documentation

* **closes OPEN-9953:** expose endpoints to get and delete a row ([eda7a8d](https://github.com/openlayer-ai/openlayer-ts/commit/eda7a8d1dd0a2f3a8ef31f9af96bc7fdf3792de3))

## 0.26.0 (2026-04-01)

Full Changelog: [v0.25.1...v0.26.0](https://github.com/openlayer-ai/openlayer-ts/compare/v0.25.1...v0.26.0)

### Features

* Cid/fetching endpoints ([c342796](https://github.com/openlayer-ai/openlayer-ts/commit/c34279653495c39b10937deccb4e12e73d597e37))

## 0.25.1 (2026-04-01)

Full Changelog: [v0.25.0...v0.25.1](https://github.com/openlayer-ai/openlayer-ts/compare/v0.25.0...v0.25.1)

### Chores

* **ci:** skip lint on metadata-only changes ([bf22ece](https://github.com/openlayer-ai/openlayer-ts/commit/bf22ece21bc8e17b00a9da87cd8c9eb984bdf2a9))
* **internal:** codegen related update ([de14f62](https://github.com/openlayer-ai/openlayer-ts/commit/de14f6278e45f5873d8f6869bf10f59bf768f217))
* **internal:** update gitignore ([4ad8476](https://github.com/openlayer-ai/openlayer-ts/commit/4ad8476c3b9439328145b7ee161430f4bf96dbea))
* **internal:** update multipart form array serialization ([ff5b7c5](https://github.com/openlayer-ai/openlayer-ts/commit/ff5b7c5bac7a792838100130d0088ccd9c8c4034))
* **tests:** bump steady to v0.19.6 ([95fdecb](https://github.com/openlayer-ai/openlayer-ts/commit/95fdecb569d262dc6ee06b64839cfb352ef6d04d))
* **tests:** bump steady to v0.19.7 ([cda96bc](https://github.com/openlayer-ai/openlayer-ts/commit/cda96bce52be048bff1b56018fc8dc1bd329c926))
* **tests:** bump steady to v0.20.1 ([2f69c67](https://github.com/openlayer-ai/openlayer-ts/commit/2f69c67ae99ddfb5cc985182de453623adb4ed88))
* **tests:** bump steady to v0.20.2 ([44d1aee](https://github.com/openlayer-ai/openlayer-ts/commit/44d1aeeee764de84c51f9cda5b532527c37dd886))

## 0.25.0 (2026-03-23)

Full Changelog: [v0.24.3...v0.25.0](https://github.com/openlayer-ai/openlayer-ts/compare/v0.24.3...v0.25.0)

### Features

* **closes OPEN-5988:** openlayer-ts should accept csv datasets ([5399658](https://github.com/openlayer-ai/openlayer-ts/commit/5399658a40a29593943b225030becbbcbe0dde91))


### Chores

* **tests:** bump steady to v0.19.4 ([140fde6](https://github.com/openlayer-ai/openlayer-ts/commit/140fde6da9cc92b76401d261ecc2c63461c23857))
* **tests:** bump steady to v0.19.5 ([c0b13a9](https://github.com/openlayer-ai/openlayer-ts/commit/c0b13a972442028cc6b73f6c56cee0b97e85df02))

## 0.24.3 (2026-03-20)

Full Changelog: [v0.24.2...v0.24.3](https://github.com/openlayer-ai/openlayer-ts/compare/v0.24.2...v0.24.3)

### Chores

* **internal:** tweak CI branches ([70b9ea6](https://github.com/openlayer-ai/openlayer-ts/commit/70b9ea646bc03ce2b905639b871acce913a70cbc))


### Refactors

* **tests:** switch from prism to steady ([d0f274b](https://github.com/openlayer-ai/openlayer-ts/commit/d0f274b10bbae1d7a0732d2f3594e00dc75685e4))

## 0.24.2 (2026-03-10)

Full Changelog: [v0.24.1...v0.24.2](https://github.com/openlayer-ai/openlayer-ts/compare/v0.24.1...v0.24.2)

### Chores

* **internal:** update dependencies to address dependabot vulnerabilities ([1fbea9b](https://github.com/openlayer-ai/openlayer-ts/commit/1fbea9bfbbb9c5a0a80a7122d9df4b49c0a97920))

## 0.24.1 (2026-03-08)

Full Changelog: [v0.24.0...v0.24.1](https://github.com/openlayer-ai/openlayer-ts/compare/v0.24.0...v0.24.1)

### Bug Fixes

* **client:** preserve URL params already embedded in path ([2bd51c5](https://github.com/openlayer-ai/openlayer-ts/commit/2bd51c577efeb4ba5ff1f1abe2cf044bf4b93d7d))


### Chores

* **ci:** skip uploading artifacts on stainless-internal branches ([4ce2deb](https://github.com/openlayer-ai/openlayer-ts/commit/4ce2deb1a4657540d4234afee071d0fad53950e9))

## 0.24.0 (2026-03-06)

Full Changelog: [v0.23.3...v0.24.0](https://github.com/openlayer-ai/openlayer-ts/compare/v0.23.3...v0.24.0)

### Features

* **api:** update POST /rows to use list method name ([2b2dae8](https://github.com/openlayer-ai/openlayer-ts/commit/2b2dae84c570db5d33e9ad074556e4398d12be8c))
* **closes OPEN-9425:** document /rows endpoint in API reference and … ([1de68b4](https://github.com/openlayer-ai/openlayer-ts/commit/1de68b413eab1dd0b35bb286d6b7ab95bddb1e35))


### Chores

* **internal:** codegen related update ([4c9d687](https://github.com/openlayer-ai/openlayer-ts/commit/4c9d687f10cac67ddb467f95575b44fc27d75988))
* **test:** do not count install time for mock server timeout ([72c2e00](https://github.com/openlayer-ai/openlayer-ts/commit/72c2e0057d230624025e865517062e2910c5b0c1))

## 0.23.3 (2026-02-27)

Full Changelog: [v0.23.2...v0.23.3](https://github.com/openlayer-ai/openlayer-ts/compare/v0.23.2...v0.23.3)

### Chores

* **internal:** move stringifyQuery implementation to internal function ([f10ee40](https://github.com/openlayer-ai/openlayer-ts/commit/f10ee40e10a733c61efd6d42395c50a035c41c74))

## 0.23.2 (2026-02-24)

Full Changelog: [v0.23.1...v0.23.2](https://github.com/openlayer-ai/openlayer-ts/compare/v0.23.1...v0.23.2)

### Bug Fixes

* **docs/contributing:** correct pnpm link command ([0101be2](https://github.com/openlayer-ai/openlayer-ts/commit/0101be2f3fb286447df6ffc415a2e9b664653596))

## 0.23.1 (2026-02-20)

Full Changelog: [v0.23.0...v0.23.1](https://github.com/openlayer-ai/openlayer-ts/compare/v0.23.0...v0.23.1)

### Chores

* update mock server docs ([7c5374b](https://github.com/openlayer-ai/openlayer-ts/commit/7c5374b44dd9cc9d34373d20fb49f23e813d5afe))

## 0.23.0 (2026-02-18)

Full Changelog: [v0.22.2...v0.23.0](https://github.com/openlayer-ai/openlayer-ts/compare/v0.22.2...v0.23.0)

### Features

* **closes OPEN-7560:** update openAI tracer for Responses API ([f317c69](https://github.com/openlayer-ai/openlayer-ts/commit/f317c69547d991c15a56b6d946815333c3c834d4))


### Bug Fixes

* **client:** avoid memory leak with abort signals ([ac632d1](https://github.com/openlayer-ai/openlayer-ts/commit/ac632d1bf6003f7ef4f0d4da8047b86b158c5be4))
* **client:** avoid removing abort listener too early ([7a1e23a](https://github.com/openlayer-ai/openlayer-ts/commit/7a1e23a9cc1b852050fe0b602c968fdd024d0f90))
* linting issues ([85c2b91](https://github.com/openlayer-ai/openlayer-ts/commit/85c2b912b6f1f3eb0a866499169a5162b32ba32f))


### Chores

* **ci:** upgrade `actions/github-script` ([e0ef477](https://github.com/openlayer-ai/openlayer-ts/commit/e0ef477dc7f5042f11bd3aea4fae2901b81ba22d))
* **client:** do not parse responses with empty content-length ([9020c0d](https://github.com/openlayer-ai/openlayer-ts/commit/9020c0d48e5c2f30073c0df187c579c90432c07c))
* **client:** restructure abort controller binding ([fa81c52](https://github.com/openlayer-ai/openlayer-ts/commit/fa81c522c2c310c8cf5339268d91cec4e80c43ff))
* **closes OPEN-8647:** add endpoint to retrieve aggregated user data for inference pipelines ([be1da42](https://github.com/openlayer-ai/openlayer-ts/commit/be1da42e273981c4bfcfe0c52333882defe6daa9))
* **internal/client:** fix form-urlencoded requests ([15bbb24](https://github.com/openlayer-ai/openlayer-ts/commit/15bbb247edb716f0a498895557238539bc45846d))
* **internal:** avoid type checking errors with ts-reset ([7eb0085](https://github.com/openlayer-ai/openlayer-ts/commit/7eb00857d6676731765c884d7ea5a2a027d74a92))
* **internal:** update `actions/checkout` version ([cd1e79b](https://github.com/openlayer-ai/openlayer-ts/commit/cd1e79b30f0fa232613679a25ad835252beb299e))
* **internal:** upgrade babel, qs, js-yaml ([edec21f](https://github.com/openlayer-ai/openlayer-ts/commit/edec21f59343c9e9b2c893100f3a6e12d8591690))

## 0.22.2 (2026-01-14)

Full Changelog: [v0.22.1...v0.22.2](https://github.com/openlayer-ai/openlayer-ts/compare/v0.22.1...v0.22.2)

### Chores

* fix typo in descriptions ([f269804](https://github.com/openlayer-ai/openlayer-ts/commit/f2698047de4d1e6432c4e62e2609ca2d40b0de93))

## 0.22.1 (2026-01-12)

Full Changelog: [v0.22.0...v0.22.1](https://github.com/openlayer-ai/openlayer-ts/compare/v0.22.0...v0.22.1)

### Chores

* **closes OPEN-8576:** expose delete project endpoint ([5dce84b](https://github.com/openlayer-ai/openlayer-ts/commit/5dce84beecffbb707d22ac9035bb5f0e8e145400))

## 0.22.0 (2026-01-09)

Full Changelog: [v0.21.1...v0.22.0](https://github.com/openlayer-ai/openlayer-ts/compare/v0.21.1...v0.22.0)

### Features

* **closes OPEN-8532:** expose 'tests/{id}/results' endpoint ([d53a122](https://github.com/openlayer-ai/openlayer-ts/commit/d53a1227d3cc39d096e75796e769dc944cbfb60d))

## 0.21.1 (2026-01-08)

Full Changelog: [v0.21.0...v0.21.1](https://github.com/openlayer-ai/openlayer-ts/compare/v0.21.0...v0.21.1)

### Chores

* **closes OPEN-8644:** address warnings on Stainless studio ([fbe2684](https://github.com/openlayer-ai/openlayer-ts/commit/fbe26845f9426f77efb7326c75a3983692c937a3))
* remove _meta ([a90ea03](https://github.com/openlayer-ai/openlayer-ts/commit/a90ea031090830b2e1612c130161f988313cca8f))

## 0.21.0 (2026-01-08)

Full Changelog: [v0.20.2...v0.21.0](https://github.com/openlayer-ai/openlayer-ts/compare/v0.20.2...v0.21.0)

### Features

* **api:** add missing endpoints ([a2575a5](https://github.com/openlayer-ai/openlayer-ts/commit/a2575a55be04df4eff4401d5fbe90f888dd3d044))

## 0.20.2 (2026-01-07)

Full Changelog: [v0.20.1...v0.20.2](https://github.com/openlayer-ai/openlayer-ts/compare/v0.20.1...v0.20.2)

### Chores

* break long lines in snippets into multiline ([4c24061](https://github.com/openlayer-ai/openlayer-ts/commit/4c240611be2fe2745735b9724c879491da7c785c))

## 0.20.1 (2026-01-06)

Full Changelog: [v0.20.0...v0.20.1](https://github.com/openlayer-ai/openlayer-ts/compare/v0.20.0...v0.20.1)

### Chores

* **closes OPEN-8613:** https://github.com/openlayer-ai/openlayer-ts/security/dependabot/31 ([7d92610](https://github.com/openlayer-ai/openlayer-ts/commit/7d92610c4aa163a5567fa48c20a66e5a00dc42f3))
* **internal:** codegen related update ([7c3c9f9](https://github.com/openlayer-ai/openlayer-ts/commit/7c3c9f9f6ff1eb8f87d2ec3a450fef53522a735e))

## 0.20.0 (2025-12-17)

Full Changelog: [v0.19.0...v0.20.0](https://github.com/openlayer-ai/openlayer-ts/compare/v0.19.0...v0.20.0)

### Features

* **api:** add test evaluation method ([0de80ed](https://github.com/openlayer-ai/openlayer-ts/commit/0de80ed7f4373ac25cedb6216be143ea54a37845))
* **api:** api update ([a68f1ff](https://github.com/openlayer-ai/openlayer-ts/commit/a68f1ffe52342d421c9ce976ddb138d6fabc5819))


### Bug Fixes

* **mcp:** correct code tool API endpoint ([4526c6d](https://github.com/openlayer-ai/openlayer-ts/commit/4526c6d310cd8c00c58f45000da627aac87471c4))
* **mcp:** return correct lines on typescript errors ([ca8957b](https://github.com/openlayer-ai/openlayer-ts/commit/ca8957b57beabbd8877aff07a0fd56030960cd0c))


### Chores

* **client:** fix logger property type ([393ea60](https://github.com/openlayer-ai/openlayer-ts/commit/393ea6033378bce745d0bc32d2798e45df3dc584))
* **internal:** codegen related update ([db610ae](https://github.com/openlayer-ai/openlayer-ts/commit/db610aee6fa6b72f21f5474fc561a92d0fe1859d))
* **internal:** codegen related update ([ee2b679](https://github.com/openlayer-ai/openlayer-ts/commit/ee2b679da0f1136a640c261786d7c59b43f01685))
* **internal:** upgrade eslint ([ba4b81f](https://github.com/openlayer-ai/openlayer-ts/commit/ba4b81f6819bec7107a162829b13f637576cd2e1))

## 0.19.0 (2025-10-22)

Full Changelog: [v0.18.0...v0.19.0](https://github.com/openlayer-ai/openlayer-ts/compare/v0.18.0...v0.19.0)

### Features

* **api:** api update ([c5a26e6](https://github.com/openlayer-ai/openlayer-ts/commit/c5a26e6d0485aeaa3089f227f795959417be4fa1))


### Chores

* **internal:** use npm pack for build uploads ([fca405f](https://github.com/openlayer-ai/openlayer-ts/commit/fca405ff655d33d21ea2eb9097f969574fed46da))
* **jsdoc:** fix [@link](https://github.com/link) annotations to refer only to parts of the package‘s public interface ([2acf567](https://github.com/openlayer-ai/openlayer-ts/commit/2acf5677a5ec1a312ea6dcdefd962f02510480de))

## 0.18.0 (2025-10-02)

Full Changelog: [v0.17.1...v0.18.0](https://github.com/openlayer-ai/openlayer-ts/compare/v0.17.1...v0.18.0)

### Features

* **api:** manual updates ([b9c60be](https://github.com/openlayer-ai/openlayer-ts/commit/b9c60bee4b6f12dd44afe77dce020789c0702229))
* **api:** manual updates ([bf8b436](https://github.com/openlayer-ai/openlayer-ts/commit/bf8b436d243cb66d88dc30e0e2b91825db707209))


### Bug Fixes

* remove conflicting and unnecessary dependencies ([d6b6e9e](https://github.com/openlayer-ai/openlayer-ts/commit/d6b6e9e0f296083a4387c15c876e936ae2a7e6db))
* remove outdated core.ts ([ab9035b](https://github.com/openlayer-ai/openlayer-ts/commit/ab9035b091b9847016bdcb11347103a72fc173fb))


### Chores

* formatting ([eb75878](https://github.com/openlayer-ai/openlayer-ts/commit/eb75878242811ad45c041d17f20aae3f8f67d45e))

## 0.17.1 (2025-09-30)

Full Changelog: [v0.17.0...v0.17.1](https://github.com/openlayer-ai/openlayer-ts/compare/v0.17.0...v0.17.1)

### Bug Fixes

* **backend:** more upgrades to examples ([ebd0a51](https://github.com/openlayer-ai/openlayer-ts/commit/ebd0a5131970b051407d402a1f1c55993bf463e7))
* yarn upgrade form-data for vulnerability ([cc222a0](https://github.com/openlayer-ai/openlayer-ts/commit/cc222a00ec5d5807b4621fa5a35cf452985535bf))


### Performance Improvements

* faster formatting ([d80c10c](https://github.com/openlayer-ai/openlayer-ts/commit/d80c10cfa73e859a18b76177c134891ac5b2fe84))


### Chores

* do not install brew dependencies in ./scripts/bootstrap by default ([55a402e](https://github.com/openlayer-ai/openlayer-ts/commit/55a402e77e8dd04ec442f739a893c72ad23b3af4))
* **internal:** codegen related update ([fa4eb8b](https://github.com/openlayer-ai/openlayer-ts/commit/fa4eb8bffc2007c2c6ca7ffe7e0f9a0a59c7d435))
* **internal:** fix incremental formatting in some cases ([6b294aa](https://github.com/openlayer-ai/openlayer-ts/commit/6b294aa76c5722ae7e442a7d9ad1a3c487c13e16))
* **internal:** ignore .eslintcache ([455578b](https://github.com/openlayer-ai/openlayer-ts/commit/455578b399f4b722fc28185d91e70c9d2ef76e97))
* **internal:** remove deprecated `compilerOptions.baseUrl` from tsconfig.json ([60a3a49](https://github.com/openlayer-ai/openlayer-ts/commit/60a3a49421700a05c11006de24de24f6b060878f))

## 0.17.0 (2025-09-09)

Full Changelog: [v0.16.3...v0.17.0](https://github.com/openlayer-ai/openlayer-ts/compare/v0.16.3...v0.17.0)

### Features

* **api:** api update ([0f199f5](https://github.com/openlayer-ai/openlayer-ts/commit/0f199f58a01448f9bf67ce49659e2b66cdce5ae8))


### Bug Fixes

* coerce nullable values to undefined ([ad82989](https://github.com/openlayer-ai/openlayer-ts/commit/ad82989db94aec8bd1e3e7d5e5129077d22e72d3))


### Chores

* ci build action ([f3022ae](https://github.com/openlayer-ai/openlayer-ts/commit/f3022ae1d2c5b5807956e855b5bda7179a8cbc90))

## 0.16.3 (2025-09-04)

Full Changelog: [v0.16.2...v0.16.3](https://github.com/openlayer-ai/openlayer-ts/compare/v0.16.2...v0.16.3)

### Bug Fixes

* update example for bedrock dev mode to incl openlayerignore ([dc37d37](https://github.com/openlayer-ai/openlayer-ts/commit/dc37d37f40e8a50c94f5ebe919aab809bf6cc1a0))


### Chores

* update CI script ([4243b7a](https://github.com/openlayer-ai/openlayer-ts/commit/4243b7a69565ac0cbaeea0d18b71e1d6cab15683))
* update package dependencies and improve tracing latency calculation ([d984e00](https://github.com/openlayer-ai/openlayer-ts/commit/d984e000f02fdce03b55120b4dfe8b0333ae3990))


### Refactors

* consolidate StepType enum and related functionality into steps.ts ([7ac626e](https://github.com/openlayer-ai/openlayer-ts/commit/7ac626e5093034ddbf26d490bd961bd1b8dd5236))
* improve code readability and formatting across multiple files ([0d3cfe0](https://github.com/openlayer-ai/openlayer-ts/commit/0d3cfe06592debc483603cafdbd100425ee61230))
* streamline timing handling in tracedTool and tracedAgent ([56ee199](https://github.com/openlayer-ai/openlayer-ts/commit/56ee19953682b91ac02bbb12df90d5e092423f63))

## 0.16.2 (2025-08-23)

Full Changelog: [v0.16.1...v0.16.2](https://github.com/openlayer-ai/openlayer-ts/compare/v0.16.1...v0.16.2)

### Bug Fixes

* commit metadata ([d133e74](https://github.com/openlayer-ai/openlayer-ts/commit/d133e744378eff5992a040ac82e454048c375ba2))

## 0.16.1 (2025-08-23)

Full Changelog: [v0.16.0...v0.16.1](https://github.com/openlayer-ai/openlayer-ts/compare/v0.16.0...v0.16.1)

### Bug Fixes

* rm rawOutput to improve dataset load size ([ed7828b](https://github.com/openlayer-ai/openlayer-ts/commit/ed7828bc81456db4c7565c8bda01c1ada1bee8a2))

## 0.16.0 (2025-08-23)

Full Changelog: [v0.15.2...v0.16.0](https://github.com/openlayer-ai/openlayer-ts/compare/v0.15.2...v0.16.0)

### Features

* update pricing for traced bedrock clients ([ac0c7e6](https://github.com/openlayer-ai/openlayer-ts/commit/ac0c7e66c4fc29f1f735436ec899c70ae56b5c29))

## 0.15.2 (2025-08-23)

Full Changelog: [v0.15.1...v0.15.2](https://github.com/openlayer-ai/openlayer-ts/compare/v0.15.1...v0.15.2)

### Bug Fixes

* update config ([b9e0b91](https://github.com/openlayer-ai/openlayer-ts/commit/b9e0b91c64f69d41aedfe0f6ddf0107b953d922a))

## 0.15.1 (2025-08-22)

Full Changelog: [v0.15.0...v0.15.1](https://github.com/openlayer-ai/openlayer-ts/compare/v0.15.0...v0.15.1)

### Chores

* update logs ([4166dd1](https://github.com/openlayer-ai/openlayer-ts/commit/4166dd11b552c7e9cecafd1d406b0fbf00cc25ae))

## 0.15.0 (2025-08-22)

Full Changelog: [v0.14.1...v0.15.0](https://github.com/openlayer-ai/openlayer-ts/compare/v0.14.1...v0.15.0)

### Features

* add traces to dev mode runs and update bedrock example ([acdb00f](https://github.com/openlayer-ai/openlayer-ts/commit/acdb00f4cd25c5464195faa40fb50ee756d12330))

## 0.14.1 (2025-08-22)

Full Changelog: [v0.14.0...v0.14.1](https://github.com/openlayer-ai/openlayer-ts/compare/v0.14.0...v0.14.1)

### Chores

* debug dev mode traces ([34b60af](https://github.com/openlayer-ai/openlayer-ts/commit/34b60afcdcd049522cd68d92ea26ea10703d5759))

## 0.14.0 (2025-08-22)

Full Changelog: [v0.13.13...v0.14.0](https://github.com/openlayer-ai/openlayer-ts/compare/v0.13.13...v0.14.0)

### Features

* enable tracing in development mode for TypeScript clients ([0da012d](https://github.com/openlayer-ai/openlayer-ts/commit/0da012dfaac7d979a44a64fe95dfb4a68e87f28c))

## 0.13.13 (2025-08-20)

Full Changelog: [v0.13.12...v0.13.13](https://github.com/openlayer-ai/openlayer-ts/compare/v0.13.12...v0.13.13)

### Chores

* remove redundant logs ([8882a70](https://github.com/openlayer-ai/openlayer-ts/commit/8882a70a5bb9e1cf88cb5b72b77dfe94ce4c97d3))

## 0.13.12 (2025-08-20)

Full Changelog: [v0.13.11...v0.13.12](https://github.com/openlayer-ai/openlayer-ts/compare/v0.13.11...v0.13.12)

### Bug Fixes

* support setting inference pipeline ID from runtime variables ([46fd370](https://github.com/openlayer-ai/openlayer-ts/commit/46fd3703e71dce5f35f9f58f5b582fb0942f7145))

## 0.13.11 (2025-08-20)

Full Changelog: [v0.13.10...v0.13.11](https://github.com/openlayer-ai/openlayer-ts/compare/v0.13.10...v0.13.11)

### Chores

* update logs ([2a4208e](https://github.com/openlayer-ai/openlayer-ts/commit/2a4208ed1ba92cb33574525f285ebd46e172579c))

## 0.13.10 (2025-08-20)

Full Changelog: [v0.13.9...v0.13.10](https://github.com/openlayer-ai/openlayer-ts/compare/v0.13.9...v0.13.10)

### Bug Fixes

* use node module for performance.now() ([b20581d](https://github.com/openlayer-ai/openlayer-ts/commit/b20581da0cb7e4e41262e70d163e0e798a13cba3))

## 0.13.9 (2025-08-20)

Full Changelog: [v0.13.8...v0.13.9](https://github.com/openlayer-ai/openlayer-ts/compare/v0.13.8...v0.13.9)

### Chores

* add logs to start and end time ([a13a0bc](https://github.com/openlayer-ai/openlayer-ts/commit/a13a0bc17e9284d423b771e65a54584f1a1c8eb4))

## 0.13.8 (2025-08-20)

Full Changelog: [v0.13.7...v0.13.8](https://github.com/openlayer-ai/openlayer-ts/compare/v0.13.7...v0.13.8)

### Chores

* add debug logs to bedrock tracer ([fbf4552](https://github.com/openlayer-ai/openlayer-ts/commit/fbf4552dfbb6b8f38e4282a832bc9756764b301c))

## 0.13.7 (2025-08-20)

Full Changelog: [v0.13.6...v0.13.7](https://github.com/openlayer-ai/openlayer-ts/compare/v0.13.6...v0.13.7)

### Bug Fixes

* bedrock traces do not have correct latency in TypeScript client ([70c273f](https://github.com/openlayer-ai/openlayer-ts/commit/70c273f03e9bc3ba5ba6cee94cc3d9f55cb5cdaa))

## 0.13.6 (2025-08-19)

Full Changelog: [v0.13.5...v0.13.6](https://github.com/openlayer-ai/openlayer-ts/compare/v0.13.5...v0.13.6)

### Bug Fixes

* bedrock traces do not have correct latency in TypeScript client ([4010669](https://github.com/openlayer-ai/openlayer-ts/commit/4010669f62a41b209ce464e0dd702c11a6dace71))

## 0.13.5 (2025-08-16)

Full Changelog: [v0.13.4...v0.13.5](https://github.com/openlayer-ai/openlayer-ts/compare/v0.13.4...v0.13.5)

### Chores

* **deps:** update dependency node-fetch to v2.6.13 ([bdd6b9d](https://github.com/openlayer-ai/openlayer-ts/commit/bdd6b9d9aea917d51a79b1f6208095d54693f0e3))
* **internal:** formatting change ([1799c58](https://github.com/openlayer-ai/openlayer-ts/commit/1799c583c87406b1334cfcc24b59652eafe2bde8))

## 0.13.4 (2025-08-15)

Full Changelog: [v0.13.3...v0.13.4](https://github.com/openlayer-ai/openlayer-ts/compare/v0.13.3...v0.13.4)

### Bug Fixes

* log AWS error in Bedrock tracer ([40ca31b](https://github.com/openlayer-ai/openlayer-ts/commit/40ca31bae81c848df7444bf61c82c1bbf7e943ec))

## 0.13.3 (2025-08-15)

Full Changelog: [v0.13.2...v0.13.3](https://github.com/openlayer-ai/openlayer-ts/compare/v0.13.2...v0.13.3)

### Chores

* add debug statements to trace upload ([103098b](https://github.com/openlayer-ai/openlayer-ts/commit/103098b25f8f89eb32d01d08b7b651b9ca306498))
* **internal:** update comment in script ([5aff731](https://github.com/openlayer-ai/openlayer-ts/commit/5aff731c4fc3e027a67348d0a042088cd7144b50))
* update @stainless-api/prism-cli to v5.15.0 ([b396a4c](https://github.com/openlayer-ai/openlayer-ts/commit/b396a4cb94a5ec0b303aff0944a243a8704e95ca))

## 0.13.2 (2025-08-07)

Full Changelog: [v0.13.1...v0.13.2](https://github.com/openlayer-ai/openlayer-ts/compare/v0.13.1...v0.13.2)

### Features

* add Bedrock agent tracer ([82cecbf](https://github.com/openlayer-ai/openlayer-ts/commit/82cecbf9d6445b3d728c2ab60d2d8416da867b07))


### Bug Fixes

* conditional Bedrock import ([a745e01](https://github.com/openlayer-ai/openlayer-ts/commit/a745e013920c88a30472e8f2eda0dc66699c04b5))


### Chores

* **internal:** move publish config ([67a5488](https://github.com/openlayer-ai/openlayer-ts/commit/67a5488bff6880aff2fd14840fbfd24212aa74bd))
* **internal:** remove redundant imports config ([52d519a](https://github.com/openlayer-ai/openlayer-ts/commit/52d519aca9b9cfe2bf254191a47932a4e62545d6))

## 0.13.1 (2025-07-10)

Full Changelog: [v0.13.0...v0.13.1](https://github.com/openlayer-ai/openlayer-ts/compare/v0.13.0...v0.13.1)

### Chores

* clean up whitespace in langgraph-openlayer.ts ([2f1590e](https://github.com/openlayer-ai/openlayer-ts/commit/2f1590e0b2ea37f5ab02731a715a0051c7a8da0a))
* **internal:** version bump ([64a8e5c](https://github.com/openlayer-ai/openlayer-ts/commit/64a8e5ce86d01f0b620cb5c423eb710c428da726))

## 0.13.0 (2025-07-09)

Full Changelog: [v0.12.0...v0.13.0](https://github.com/openlayer-ai/openlayer-ts/compare/v0.12.0...v0.13.0)

### Features

* **api:** add test creation endpoint ([b5ca558](https://github.com/openlayer-ai/openlayer-ts/commit/b5ca558bd715a2f2a2b4e463c71b8ee74f689fb7))
* **api:** api update ([c08bc30](https://github.com/openlayer-ai/openlayer-ts/commit/c08bc302d61a2d2dace0348c43fb2a2d9d5e3b43))
* **api:** api update ([21bf624](https://github.com/openlayer-ai/openlayer-ts/commit/21bf624b29037dec3a0daeda1c578f829da341a3))
* **api:** api update ([4a2f9f8](https://github.com/openlayer-ai/openlayer-ts/commit/4a2f9f8e180e63e258752de9835697df541c548b))
* **api:** api update ([631a79a](https://github.com/openlayer-ai/openlayer-ts/commit/631a79a91c55b7f8917e40f952faead29aae3d17))
* **api:** api update ([b94c7b1](https://github.com/openlayer-ai/openlayer-ts/commit/b94c7b1219ca99ffa26a725c5bca8ca1e11eed64))
* **api:** api update ([a133305](https://github.com/openlayer-ai/openlayer-ts/commit/a13330509527d784b7f7ca0b1cfc0e16be083ad8))
* **api:** expose test retrieval endpoint ([8fff7c0](https://github.com/openlayer-ai/openlayer-ts/commit/8fff7c08aef44c5d3a606a5c516b42e422b9bf4a))
* **api:** expose test retrieval endpoint ([44db29b](https://github.com/openlayer-ai/openlayer-ts/commit/44db29b20db663aa7751d5bd1b6b9db0ea71a0c5))
* **api:** expose test update endpoint ([7e129a6](https://github.com/openlayer-ai/openlayer-ts/commit/7e129a67b8a1377119928efee912b95cb2c1b1f6))
* **client:** add support for endpoint-specific base URLs ([2905588](https://github.com/openlayer-ai/openlayer-ts/commit/2905588b52a3a82b8a2cc6500bef798addd07ba3))
* **client:** send `X-Stainless-Timeout` header ([7019c85](https://github.com/openlayer-ai/openlayer-ts/commit/7019c85f937de8dae8a250d9d10f62fe426b6723))


### Bug Fixes

* **api:** improve type resolution when importing as a package ([#119](https://github.com/openlayer-ai/openlayer-ts/issues/119)) ([a758e18](https://github.com/openlayer-ai/openlayer-ts/commit/a758e18aa98963fdbaf606adccb47d8f13b93a7a))
* avoid type error in certain environments ([#115](https://github.com/openlayer-ai/openlayer-ts/issues/115)) ([f7448d9](https://github.com/openlayer-ai/openlayer-ts/commit/f7448d9f2a2280e2342ff94e7bff8ac6576d517d))
* **ci:** release-doctor — report correct token name ([e5e5f3b](https://github.com/openlayer-ai/openlayer-ts/commit/e5e5f3b29f0ec33fd4827a48871e3d1a2537c87e))
* **client:** don't send `Content-Type` for bodyless methods ([ffd0619](https://github.com/openlayer-ai/openlayer-ts/commit/ffd0619398f693322297d7b4e6eec1f864754133))
* **client:** fix export map for index exports ([3cef27b](https://github.com/openlayer-ai/openlayer-ts/commit/3cef27ba29799388aca98765a42d1b27217ce944))
* **client:** send `X-Stainless-Timeout` in seconds ([#117](https://github.com/openlayer-ai/openlayer-ts/issues/117)) ([8349fbc](https://github.com/openlayer-ai/openlayer-ts/commit/8349fbc8c942fbedf433ed6babea1ef4ce896ce7))
* **imports:** update import paths for OpenlayerHandler and traceOpenAI to reflect new module structure ([e57d2be](https://github.com/openlayer-ai/openlayer-ts/commit/e57d2be6b97d29f58baa6374af1cbbb7e85125dc))
* **internal:** work around https://github.com/vercel/next.js/issues/76881 ([#116](https://github.com/openlayer-ai/openlayer-ts/issues/116)) ([3d750a5](https://github.com/openlayer-ai/openlayer-ts/commit/3d750a52a5a2fc211a1936657b822ad0646e7e7f))
* **mcp:** remove unused tools.ts ([#120](https://github.com/openlayer-ai/openlayer-ts/issues/120)) ([d00061f](https://github.com/openlayer-ai/openlayer-ts/commit/d00061f9bdf4a7e82d12d79a7a43c9abe6f01bc9))
* publish script — handle NPM errors correctly ([33f3a0d](https://github.com/openlayer-ai/openlayer-ts/commit/33f3a0d85bbfdc6f3e6f30244722e56bdd4e316c))


### Chores

* **ci:** add timeout thresholds for CI jobs ([fcfa14a](https://github.com/openlayer-ai/openlayer-ts/commit/fcfa14a94bd05fc0e318179e5a6f98478a316a8a))
* **ci:** bump node version for release workflows ([82ed245](https://github.com/openlayer-ai/openlayer-ts/commit/82ed245e7f356748adda6d2c0c3ca86a31b29cf1))
* **ci:** enable for pull requests ([0f02451](https://github.com/openlayer-ai/openlayer-ts/commit/0f02451999a6249b05eb07f862f8da8564928379))
* **ci:** only run for pushes and fork pull requests ([60a3cd5](https://github.com/openlayer-ai/openlayer-ts/commit/60a3cd57bc3d1e3fb5fc4e0b76dd215b93df96a3))
* **ci:** only use depot for staging repos ([e1cb08a](https://github.com/openlayer-ai/openlayer-ts/commit/e1cb08a3900378b3a2d7e240b657e3a3ee862cee))
* **client:** minor internal fixes ([8d1e577](https://github.com/openlayer-ai/openlayer-ts/commit/8d1e577c7bd97da21d58a2cb5ee4ee9ac2457f04))
* **docs:** grammar improvements ([764521c](https://github.com/openlayer-ai/openlayer-ts/commit/764521c36e2b24319ba92d4d9e569ad8894f4ad3))
* **docs:** use top-level-await in example snippets ([9a627db](https://github.com/openlayer-ai/openlayer-ts/commit/9a627dbdaddb88a83f141c9c25327b977ae2056a))
* **exports:** cleaner resource index imports ([#113](https://github.com/openlayer-ai/openlayer-ts/issues/113)) ([1647ab7](https://github.com/openlayer-ai/openlayer-ts/commit/1647ab7d2bbb81d81f923f31c0c72a570e4014c8))
* **exports:** stop using path fallbacks ([#114](https://github.com/openlayer-ai/openlayer-ts/issues/114)) ([39719a5](https://github.com/openlayer-ai/openlayer-ts/commit/39719a5b29432c9a9bb6a168356064019b35250d))
* improve publish-npm script --latest tag logic ([0292843](https://github.com/openlayer-ai/openlayer-ts/commit/029284308d98b5f42460444906d60d8c10fda9eb))
* **internal:** add aliases for Record and Array ([#118](https://github.com/openlayer-ai/openlayer-ts/issues/118)) ([6fdf6fa](https://github.com/openlayer-ai/openlayer-ts/commit/6fdf6fa73e56d0be5a37533c2c416438c38d33fa))
* **internal:** codegen related update ([5d338c6](https://github.com/openlayer-ai/openlayer-ts/commit/5d338c6b15812037d2d18a3751cd3bc7ab41daf8))
* **internal:** codegen related update ([2b134e4](https://github.com/openlayer-ai/openlayer-ts/commit/2b134e4095619b18e60b5fcb1312698fdb2c7e88))
* **internal:** codegen related update ([628f5e0](https://github.com/openlayer-ai/openlayer-ts/commit/628f5e00e0c9efdd86cd7af639dfc5ede530fa20))
* **internal:** codegen related update ([90f7b7c](https://github.com/openlayer-ai/openlayer-ts/commit/90f7b7ca08e4beac2c56215dfe25a58c27d55619))
* **internal:** codegen related update ([f278cf3](https://github.com/openlayer-ai/openlayer-ts/commit/f278cf329287d9a95e1e95e38fa7dfd4a31c4476))
* **internal:** codegen related update ([9e02f0b](https://github.com/openlayer-ai/openlayer-ts/commit/9e02f0b737f9f81ef4f845b79f54190fa2d3470a))
* **internal:** fix devcontainers setup ([163b07d](https://github.com/openlayer-ai/openlayer-ts/commit/163b07d2bec534cd44326bffa028e6c1d627d3d7))
* **internal:** fix workflows ([3e53c94](https://github.com/openlayer-ai/openlayer-ts/commit/3e53c94cd883482a06ad0eb8268900c872c8d65f))
* **internal:** make base APIResource abstract ([667b403](https://github.com/openlayer-ai/openlayer-ts/commit/667b403659d18700e89bba1875e7fe58baa6f2a2))
* **internal:** reduce CI branch coverage ([0cb981b](https://github.com/openlayer-ai/openlayer-ts/commit/0cb981bf6ce8d6ea19dc92c435517acf0daa55b2))
* **internal:** upload builds and expand CI branch coverage ([9e492b1](https://github.com/openlayer-ai/openlayer-ts/commit/9e492b1ca40b5b7ca46e9f1b0b793572716af1aa))
* **internal:** version bump ([989e4c6](https://github.com/openlayer-ai/openlayer-ts/commit/989e4c6179d46b06159ed534663032d8fd29bb65))
* **internal:** version bump ([52cc09a](https://github.com/openlayer-ai/openlayer-ts/commit/52cc09a6663124e4c48353e7f1b651f2760e766a))
* mention unit type in timeout docs ([55fb773](https://github.com/openlayer-ai/openlayer-ts/commit/55fb7733bf0858555f628c2300f4ea71287f3de5))
* **tests:** improve enum examples ([#121](https://github.com/openlayer-ai/openlayer-ts/issues/121)) ([78996ac](https://github.com/openlayer-ai/openlayer-ts/commit/78996acba5907a6a2deccf334bc9089a96e8b978))


### Documentation

* add examples to tsdocs ([d3b8142](https://github.com/openlayer-ai/openlayer-ts/commit/d3b81423a7c10f51b6a213da42e596f8f8ff699c))
* **readme:** fix typo ([274cc42](https://github.com/openlayer-ai/openlayer-ts/commit/274cc42054d2eced24475304724ee191a72a06dd))
* update URLs from stainlessapi.com to stainless.com ([6c1c6f3](https://github.com/openlayer-ai/openlayer-ts/commit/6c1c6f3de4b9093725a31fa273c9de256ddc3db8))


### Refactors

* **types:** replace Record with mapped types ([8837a96](https://github.com/openlayer-ai/openlayer-ts/commit/8837a966afbc24a8f6455833e3bdb2553ed58ad1))

## 0.12.0 (2025-03-14)

Full Changelog: [v0.11.0...v0.12.0](https://github.com/openlayer-ai/openlayer-ts/compare/v0.11.0...v0.12.0)

### Features

* **client:** accept RFC6838 JSON content types ([#108](https://github.com/openlayer-ai/openlayer-ts/issues/108)) ([f7acf0d](https://github.com/openlayer-ai/openlayer-ts/commit/f7acf0d19bf08c2ea2286461b99511535ba49b3a))


### Bug Fixes

* **exports:** ensure resource imports don't require /index ([#110](https://github.com/openlayer-ai/openlayer-ts/issues/110)) ([2c80460](https://github.com/openlayer-ai/openlayer-ts/commit/2c804607bc5135c0b5170c6d98e4439b429a6e43))


### Chores

* **internal:** codegen related update ([#106](https://github.com/openlayer-ai/openlayer-ts/issues/106)) ([7089dd9](https://github.com/openlayer-ai/openlayer-ts/commit/7089dd97d1a74d6e2d67e360b7b2db2799aaf98f))
* **internal:** remove extra empty newlines ([#109](https://github.com/openlayer-ai/openlayer-ts/issues/109)) ([bd6512c](https://github.com/openlayer-ai/openlayer-ts/commit/bd6512c00ee8d1cf2c623ad1de26f56a6c158629))

## 0.11.0 (2025-03-13)

Full Changelog: [v0.10.3...v0.11.0](https://github.com/openlayer-ai/openlayer-ts/compare/v0.10.3...v0.11.0)

### Features

* **api:** add endpoint to retrieve commit by id ([#103](https://github.com/openlayer-ai/openlayer-ts/issues/103)) ([5247899](https://github.com/openlayer-ai/openlayer-ts/commit/52478996d3008109c42e9b4f0e11c206717474ac))

## 0.10.3 (2025-01-01)

Full Changelog: [v0.10.2...v0.10.3](https://github.com/openlayer-ai/openlayer-ts/compare/v0.10.2...v0.10.3)

### Chores

* **internal:** version bump ([#101](https://github.com/openlayer-ai/openlayer-ts/issues/101)) ([5d4e0ad](https://github.com/openlayer-ai/openlayer-ts/commit/5d4e0ad5a119b8c81b62b8dd918082bcd00dabc8))

## 0.10.2 (2024-12-21)

Full Changelog: [v0.10.1...v0.10.2](https://github.com/openlayer-ai/openlayer-ts/compare/v0.10.1...v0.10.2)

### Chores

* **internal:** codegen related update ([#97](https://github.com/openlayer-ai/openlayer-ts/issues/97)) ([6ff949f](https://github.com/openlayer-ai/openlayer-ts/commit/6ff949f3a13376f97f1449669e608594917bfeff))
* **internal:** codegen related update ([#99](https://github.com/openlayer-ai/openlayer-ts/issues/99)) ([12ce253](https://github.com/openlayer-ai/openlayer-ts/commit/12ce253819091fbba1ea860cca7b75ada7ae0711))


### Documentation

* minor formatting changes ([#100](https://github.com/openlayer-ai/openlayer-ts/issues/100)) ([44b41e7](https://github.com/openlayer-ai/openlayer-ts/commit/44b41e7f7e7bd292dacd7a35090c2d5b5c7119a1))

## 0.10.1 (2024-12-20)

Full Changelog: [v0.10.0...v0.10.1](https://github.com/openlayer-ai/openlayer-ts/compare/v0.10.0...v0.10.1)

### Chores

* **internal:** codegen related update ([#94](https://github.com/openlayer-ai/openlayer-ts/issues/94)) ([2b62732](https://github.com/openlayer-ai/openlayer-ts/commit/2b62732d4414f72715911e07d017b0297b1e896c))

## 0.10.0 (2024-12-18)

Full Changelog: [v0.9.4...v0.10.0](https://github.com/openlayer-ai/openlayer-ts/compare/v0.9.4...v0.10.0)

### Features

* **api:** api update ([#90](https://github.com/openlayer-ai/openlayer-ts/issues/90)) ([b7a05da](https://github.com/openlayer-ai/openlayer-ts/commit/b7a05daa95090c6ee9a286260d8b2d5c2871ae4d))


### Chores

* **internal:** fix some typos ([#92](https://github.com/openlayer-ai/openlayer-ts/issues/92)) ([03de89d](https://github.com/openlayer-ai/openlayer-ts/commit/03de89dfbd6eeb436eb6025eb5c433b523fa9aab))

## 0.9.4 (2024-12-12)

Full Changelog: [v0.9.3...v0.9.4](https://github.com/openlayer-ai/openlayer-ts/compare/v0.9.3...v0.9.4)

### Chores

* **internal:** update isAbsoluteURL ([#87](https://github.com/openlayer-ai/openlayer-ts/issues/87)) ([57c400a](https://github.com/openlayer-ai/openlayer-ts/commit/57c400a349286c545265ceb3c3b4961634895d5c))

## 0.9.3 (2024-12-11)

Full Changelog: [v0.9.2...v0.9.3](https://github.com/openlayer-ai/openlayer-ts/compare/v0.9.2...v0.9.3)

### Chores

* **types:** nicer error class types + jsdocs ([#84](https://github.com/openlayer-ai/openlayer-ts/issues/84)) ([f0b48a0](https://github.com/openlayer-ai/openlayer-ts/commit/f0b48a016657d7b8b1b2b0d70a5dba89b7673ed2))

## 0.9.2 (2024-12-10)

Full Changelog: [v0.9.1...v0.9.2](https://github.com/openlayer-ai/openlayer-ts/compare/v0.9.1...v0.9.2)

### Chores

* **internal:** bump cross-spawn to v7.0.6 ([#81](https://github.com/openlayer-ai/openlayer-ts/issues/81)) ([982fd51](https://github.com/openlayer-ai/openlayer-ts/commit/982fd51f6dcf50a5ee59b45cf59ccf5ed477802e))
* **internal:** remove unnecessary getRequestClient function ([#79](https://github.com/openlayer-ai/openlayer-ts/issues/79)) ([dd6b4b9](https://github.com/openlayer-ai/openlayer-ts/commit/dd6b4b9c2534f1e01ff76917648b5946a5b8b0ab))

## 0.9.1 (2024-12-05)

Full Changelog: [v0.9.0...v0.9.1](https://github.com/openlayer-ai/openlayer-ts/compare/v0.9.0...v0.9.1)

### Chores

* bump ([d43716a](https://github.com/openlayer-ai/openlayer-ts/commit/d43716a3324548fb71f031e17b221ebca9df55c9))

## 0.9.0 (2024-11-28)

Full Changelog: [v0.8.0...v0.9.0](https://github.com/openlayer-ai/openlayer-ts/compare/v0.8.0...v0.9.0)

### Features

* **internal:** make git install file structure match npm ([#74](https://github.com/openlayer-ai/openlayer-ts/issues/74)) ([654e649](https://github.com/openlayer-ai/openlayer-ts/commit/654e649c654eb97cf57ec8eb1f3a923f5547085c))


### Chores

* bump ([070fae4](https://github.com/openlayer-ai/openlayer-ts/commit/070fae440bdde8caeda25552c2f206821aab2b84))

## 0.8.0 (2024-11-21)

Full Changelog: [v0.7.0...v0.8.0](https://github.com/openlayer-ai/openlayer-ts/compare/v0.7.0...v0.8.0)

### Features

* **api:** manual updates ([#57](https://github.com/openlayer-ai/openlayer-ts/issues/57)) ([d6932b7](https://github.com/openlayer-ai/openlayer-ts/commit/d6932b7e78b38b774ba26b45060523ec40e5fae8))
* **api:** OpenAPI spec update via Stainless API ([#49](https://github.com/openlayer-ai/openlayer-ts/issues/49)) ([98ccfe0](https://github.com/openlayer-ai/openlayer-ts/commit/98ccfe09d2f797daf2d630ae179c82531fa2bc63))
* **api:** update via SDK Studio ([#45](https://github.com/openlayer-ai/openlayer-ts/issues/45)) ([fc02cc7](https://github.com/openlayer-ai/openlayer-ts/commit/fc02cc7f1cd4bcb0db72f32d8042524b30bd4db8))
* **api:** update via SDK Studio ([#47](https://github.com/openlayer-ai/openlayer-ts/issues/47)) ([5915bbb](https://github.com/openlayer-ai/openlayer-ts/commit/5915bbbc9011e02fc616e5fb849bb91e71dc1350))
* **api:** update via SDK Studio ([#54](https://github.com/openlayer-ai/openlayer-ts/issues/54)) ([839a44f](https://github.com/openlayer-ai/openlayer-ts/commit/839a44ff54aac9ef1fe060e0c5995944edebea05))
* **api:** update via SDK Studio ([#56](https://github.com/openlayer-ai/openlayer-ts/issues/56)) ([cc41f60](https://github.com/openlayer-ai/openlayer-ts/commit/cc41f60814764f8f2a344cb685c9ca0a2fe1a977))


### Bug Fixes

* **dependencies:** update braces in yarn.lock files ([114b9e5](https://github.com/openlayer-ai/openlayer-ts/commit/114b9e5a4e7bc65dab32e0ddae5e22848f4e9211))
* **example:** upgrade packages and lock files ([7e9b3f1](https://github.com/openlayer-ai/openlayer-ts/commit/7e9b3f1379e870b1f04f6cbb52516bd54466ee9e))
* remove openai/src import ([55dc02e](https://github.com/openlayer-ai/openlayer-ts/commit/55dc02e7ff17ec6945eca7dcff34396caca0ab64))
* remove package-lock.json ([027a604](https://github.com/openlayer-ai/openlayer-ts/commit/027a60418a215c9b74732d13437fa5f0124d27b8))


### Chores

* bump ([94becdb](https://github.com/openlayer-ai/openlayer-ts/commit/94becdbac782934b42ed59570fa3f10f77a43e82))
* **ci:** bump prism mock server version ([#43](https://github.com/openlayer-ai/openlayer-ts/issues/43)) ([3fc5656](https://github.com/openlayer-ai/openlayer-ts/commit/3fc5656d8794fb279dbe81b754c496591c405cc8))
* custom code changes ([#58](https://github.com/openlayer-ai/openlayer-ts/issues/58)) ([0e955e4](https://github.com/openlayer-ai/openlayer-ts/commit/0e955e4752b7c64795dc7e27200efe1d1c5ec24e))
* **deps:** bump braces from 3.0.2 to 3.0.3 ([587df74](https://github.com/openlayer-ai/openlayer-ts/commit/587df74a65f4a7ae0d2043250672d80522533a38))
* **examples:** minor formatting changes ([#44](https://github.com/openlayer-ai/openlayer-ts/issues/44)) ([ba2c05a](https://github.com/openlayer-ai/openlayer-ts/commit/ba2c05a1efe47963ef2bee9d23280d21c5f737f6))
* **internal:** codegen related update ([#41](https://github.com/openlayer-ai/openlayer-ts/issues/41)) ([af72fc9](https://github.com/openlayer-ai/openlayer-ts/commit/af72fc915944de479aa1ff30d2ebe5870e1cf01c))
* **internal:** minor fixes ([5e744b7](https://github.com/openlayer-ai/openlayer-ts/commit/5e744b743c64bc028eb21fe7ed13fef61af8600f))
* rebuild project due to codegen change ([#59](https://github.com/openlayer-ai/openlayer-ts/issues/59)) ([6d230c2](https://github.com/openlayer-ai/openlayer-ts/commit/6d230c21626c8cc251892d7b9ab7265a58a8c002))
* rebuild project due to codegen change ([#60](https://github.com/openlayer-ai/openlayer-ts/issues/60)) ([d9eb428](https://github.com/openlayer-ai/openlayer-ts/commit/d9eb428f1e9fb65c384df66e086a0975505b38a7))
* rebuild project due to codegen change ([#65](https://github.com/openlayer-ai/openlayer-ts/issues/65)) ([f11fe41](https://github.com/openlayer-ai/openlayer-ts/commit/f11fe414fd9b87e1c92905d2e0047f30030ace23))
* rebuild project due to codegen change ([#67](https://github.com/openlayer-ai/openlayer-ts/issues/67)) ([4f14919](https://github.com/openlayer-ai/openlayer-ts/commit/4f14919a4300642b41b904e71939a9c4678d1904))
* remove redundant word in comment ([#69](https://github.com/openlayer-ai/openlayer-ts/issues/69)) ([4157f4b](https://github.com/openlayer-ai/openlayer-ts/commit/4157f4b096a39f024cca2669c2ccf54177631c0f))
* update yarn lockfile ([82a6b22](https://github.com/openlayer-ai/openlayer-ts/commit/82a6b222f7f1603f2faa04afc66133ea181915ae))


### Documentation

* remove suggestion to use `npm` call out ([#68](https://github.com/openlayer-ai/openlayer-ts/issues/68)) ([949ab79](https://github.com/openlayer-ai/openlayer-ts/commit/949ab7922bdea71ae302c68021ef26ad569f7b80))

## 0.7.0 (2024-09-24)

Full Changelog: [v0.6.0...v0.7.0](https://github.com/openlayer-ai/openlayer-ts/compare/v0.6.0...v0.7.0)

### Features

* fix: add @langchain/core to dependencies ([1deded1](https://github.com/openlayer-ai/openlayer-ts/commit/1deded1f64c1ef5b0ab702a94fd1fb2809007bad))

## 0.6.0 (2024-09-24)

Full Changelog: [v0.5.0...v0.6.0](https://github.com/openlayer-ai/openlayer-ts/compare/v0.5.0...v0.6.0)

### Features

* feat: introduce the OpenlayerHandler, which implements the LangChain callback handler interface ([865978e](https://github.com/openlayer-ai/openlayer-ts/commit/865978e4f0d64c3106574ec3cf3ad13198d23e9e))

## 0.5.0 (2024-08-14)

Full Changelog: [v0.4.0...v0.5.0](https://github.com/openlayer-ai/openlayer-ts/compare/v0.4.0...v0.5.0)

### Features

* **api:** OpenAPI spec update via Stainless API ([#32](https://github.com/openlayer-ai/openlayer-ts/issues/32)) ([4093a32](https://github.com/openlayer-ai/openlayer-ts/commit/4093a322951a8aee5587e157de04a74b7fa742d8))
* **api:** update via SDK Studio ([#37](https://github.com/openlayer-ai/openlayer-ts/issues/37)) ([d4677ae](https://github.com/openlayer-ai/openlayer-ts/commit/d4677aec42685f76709adfe54ce338f929a6ab95))
* **api:** update via SDK Studio ([#38](https://github.com/openlayer-ai/openlayer-ts/issues/38)) ([0aca490](https://github.com/openlayer-ai/openlayer-ts/commit/0aca4901862aa8dba0baa7c19efca802b46ccc6c))
* **api:** update via SDK Studio ([#40](https://github.com/openlayer-ai/openlayer-ts/issues/40)) ([7aee058](https://github.com/openlayer-ai/openlayer-ts/commit/7aee058a11a665c40052265f90d81985cb012668))


### Chores

* **ci:** limit release doctor target branches ([#35](https://github.com/openlayer-ai/openlayer-ts/issues/35)) ([7c856f8](https://github.com/openlayer-ai/openlayer-ts/commit/7c856f834d10fa4d86498d2d29f9df728ce3d1c7))
* **docs:** use client instead of package name in Node examples ([#34](https://github.com/openlayer-ai/openlayer-ts/issues/34)) ([887d2e2](https://github.com/openlayer-ai/openlayer-ts/commit/887d2e264fd099de54922d97fb4d7be244baa0bc))
* **internal:** codegen related update ([#36](https://github.com/openlayer-ai/openlayer-ts/issues/36)) ([f5fed5c](https://github.com/openlayer-ai/openlayer-ts/commit/f5fed5ce250d99337481d5fb1310734e8fa22700))
* **tests:** update prism version ([#39](https://github.com/openlayer-ai/openlayer-ts/issues/39)) ([34694e3](https://github.com/openlayer-ai/openlayer-ts/commit/34694e33939e786cb5a3c086ce5a8e023472a023))

## 0.4.0 (2024-07-17)

Full Changelog: [v0.3.0...v0.4.0](https://github.com/openlayer-ai/openlayer-ts/compare/v0.3.0...v0.4.0)

### Features

* **api:** OpenAPI spec update via Stainless API ([#27](https://github.com/openlayer-ai/openlayer-ts/issues/27)) ([8e1b3c7](https://github.com/openlayer-ai/openlayer-ts/commit/8e1b3c7c31113596ef4ef2539f49b824f2b93cff))
* **api:** update via SDK Studio ([#29](https://github.com/openlayer-ai/openlayer-ts/issues/29)) ([1e7eed5](https://github.com/openlayer-ai/openlayer-ts/commit/1e7eed5acb7fe5ae931c5b0238eda0512fbd46b8))
* **api:** update via SDK Studio ([#30](https://github.com/openlayer-ai/openlayer-ts/issues/30)) ([742ef6a](https://github.com/openlayer-ai/openlayer-ts/commit/742ef6ae37fedae5640a829fa149b947c8d362b5))

## 0.3.0 (2024-07-08)

Full Changelog: [v0.2.2...v0.3.0](https://github.com/openlayer-ai/openlayer-ts/compare/v0.2.2...v0.3.0)

### Features

* **api:** OpenAPI spec update via Stainless API ([#23](https://github.com/openlayer-ai/openlayer-ts/issues/23)) ([5b4cd52](https://github.com/openlayer-ai/openlayer-ts/commit/5b4cd5246aed3ff1168fde683e56f53b4d4f5300))
* **api:** OpenAPI spec update via Stainless API ([#24](https://github.com/openlayer-ai/openlayer-ts/issues/24)) ([66aedcb](https://github.com/openlayer-ai/openlayer-ts/commit/66aedcbcfa5a7684602da7b68cf680d48c337a95))
* **api:** update via SDK Studio ([#20](https://github.com/openlayer-ai/openlayer-ts/issues/20)) ([2db48ab](https://github.com/openlayer-ai/openlayer-ts/commit/2db48ab38bead726c68039f679bd0fd601588ad9))
* **api:** update via SDK Studio ([#25](https://github.com/openlayer-ai/openlayer-ts/issues/25)) ([b673070](https://github.com/openlayer-ai/openlayer-ts/commit/b6730709975f7f965e47d9cbff2ad18e01afe768))


### Chores

* go live ([#26](https://github.com/openlayer-ai/openlayer-ts/issues/26)) ([c8f17b6](https://github.com/openlayer-ai/openlayer-ts/commit/c8f17b649a5f2d3d134390d81c357f5e80bda83e))

## 0.2.2 (2024-07-05)

Full Changelog: [v0.2.1...v0.2.2](https://github.com/openlayer-ai/openlayer-ts/compare/v0.2.1...v0.2.2)

### Features

* **api:** update via SDK Studio ([#16](https://github.com/openlayer-ai/openlayer-ts/issues/16)) ([699ba47](https://github.com/openlayer-ai/openlayer-ts/commit/699ba477252cac4546237afd55f5375171fff381))


### Chores

* go live ([#18](https://github.com/openlayer-ai/openlayer-ts/issues/18)) ([fadc413](https://github.com/openlayer-ai/openlayer-ts/commit/fadc41325e5427f4b0d43281407b5f57f72f7854))
* update SDK settings ([#19](https://github.com/openlayer-ai/openlayer-ts/issues/19)) ([862666d](https://github.com/openlayer-ai/openlayer-ts/commit/862666da0c19f2cdb373be7aa89660c1fab9df8f))

## 0.2.1 (2024-06-10)

Full Changelog: [v0.2.0...v0.2.1](https://github.com/openlayer-ai/openlayer-ts/compare/v0.2.0...v0.2.1)

### Chores

* **internal:** version bump ([#13](https://github.com/openlayer-ai/openlayer-ts/issues/13)) ([f0dbf8b](https://github.com/openlayer-ai/openlayer-ts/commit/f0dbf8b19ec08829b1a68053cff0e7ea6c139a75))

## 0.2.0 (2024-06-10)

Full Changelog: [v0.1.45...v0.2.0](https://github.com/openlayer-ai/openlayer-ts/compare/v0.1.45...v0.2.0)

### Features

* add cost estimate and ability to log arbitrary columns ([2137e80](https://github.com/openlayer-ai/openlayer-ts/commit/2137e80b6d1d01b617bf2c49cfe244344d6a16bf))
* add support for the assistants api ([abc667c](https://github.com/openlayer-ai/openlayer-ts/commit/abc667c2c74f4d19894ab90a4e4469e37f7fb782))
* enable using Openlayer in JS with alternative providers ([5a635a1](https://github.com/openlayer-ai/openlayer-ts/commit/5a635a118473427922e638a091e49d940992e512))
* move project and inference pipeline setup to startMonitoring method ([26db616](https://github.com/openlayer-ai/openlayer-ts/commit/26db616560b2c4b3d8d6dee809cbfff08e672d63))
* support for new development workflow ([c4034ce](https://github.com/openlayer-ai/openlayer-ts/commit/c4034ce6e1666732a6eed4e847428bab34fc914e))
* various codegen changes ([4ec0b86](https://github.com/openlayer-ai/openlayer-ts/commit/4ec0b861ee0fecd8b6cd42c2341b5959417a285e))


### Bug Fixes

* calculate tokens in streaming completions ([b7343ca](https://github.com/openlayer-ai/openlayer-ts/commit/b7343cae6d6d87fc32147df135efd942521c5839))
* entry point does not resolve with submodules ([184f877](https://github.com/openlayer-ai/openlayer-ts/commit/184f877cc9d01db8b98321185c96bcf4714bbe2c))
* extraneous warning logs when inference pipeline not located for monitoring assistant runs ([8b81e70](https://github.com/openlayer-ai/openlayer-ts/commit/8b81e70af0eee4037375343b814279d79567c507))
* incorrect symbol in LangChain example ([865abf8](https://github.com/openlayer-ai/openlayer-ts/commit/865abf88e8231645b2d92be8e8a48a6a08bb7462))
* ReferenceError when using fetch ([017df18](https://github.com/openlayer-ai/openlayer-ts/commit/017df189ab92ec71d96352a8970203dbc41f7ac7))
* rename token count column ([66a0b46](https://github.com/openlayer-ai/openlayer-ts/commit/66a0b46cc1fe0a849307ac54516b749bc6f60e63))
* rm version from data-stream queries ([8f418ec](https://github.com/openlayer-ai/openlayer-ts/commit/8f418ec9508a9291f513e6c714c8be57c2b9dc5f))
* round timestamp seconds to nearest int ([01d442e](https://github.com/openlayer-ai/openlayer-ts/commit/01d442e239f7df51f6f638cc009e9ad1273a4619))
* update config to adopt new prompt tracking schema ([5a813c3](https://github.com/openlayer-ai/openlayer-ts/commit/5a813c3bd774c10b43beb87498f74f8430d44ace))
* update examples to fix race condition issue when processing multiple requests back-to-back ([6e9f9f8](https://github.com/openlayer-ai/openlayer-ts/commit/6e9f9f81c1557199a9c43bec6d60a69f34c9ecbc))


### Chores

* add example module for using Openlayer with LangChain ([3860579](https://github.com/openlayer-ai/openlayer-ts/commit/3860579ce0edeb5daebf99cb96432235fb52ba9a))
* add new turbo model pricings ([f6ef841](https://github.com/openlayer-ai/openlayer-ts/commit/f6ef841ce8ee4ed9bb1a9001a815efeeaa53e8ac))
* add README ([cd94cee](https://github.com/openlayer-ai/openlayer-ts/commit/cd94cee3564d139a14594143e1698865366806b0))
* adopt new schema for managing prompts ([160b3a5](https://github.com/openlayer-ai/openlayer-ts/commit/160b3a5e6a177af1d5066def2dfe1c243c2ba9de))
* downgrade node-fetch ([b73f237](https://github.com/openlayer-ai/openlayer-ts/commit/b73f2379a97551b4bae4a488fd4865c37ef5f41d))
* increment npm version ([62d890d](https://github.com/openlayer-ai/openlayer-ts/commit/62d890d2a86dd14213ae439817a8fe573911ca13))
* link to docs in README for example usage ([4cff313](https://github.com/openlayer-ai/openlayer-ts/commit/4cff3135939c402c01d9846f25c8d54127e56edb))
* update doc comments for throwable methods ([db16328](https://github.com/openlayer-ai/openlayer-ts/commit/db16328c5542c054b54d136766ae67ac33101bc3))
* update logo image in README ([89873ec](https://github.com/openlayer-ai/openlayer-ts/commit/89873ec8f18615464913c4f9a12acea052b2a761))
* update package version ([7b8d549](https://github.com/openlayer-ai/openlayer-ts/commit/7b8d549422124674040d4aa3b4d685e02b6222a6))
* update package version ([c50091c](https://github.com/openlayer-ai/openlayer-ts/commit/c50091ce49c93b044aa68a08b7b104e9d9edff9d))
