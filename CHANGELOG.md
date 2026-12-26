# Changelog

## [0.19.0](https://github.com/TrogonStack/trogon-proto/compare/trogon-proto@v0.18.0...trogon-proto@v0.19.0) (2026-12-26)


### Features

* **nats:** Support subject layouts and explicit RPC remapping ([#75](https://github.com/TrogonStack/trogon-proto/issues/75)) ([d6135e5](https://github.com/TrogonStack/trogon-proto/commit/d6135e5a7c7f6d01ea9c6a9a7091fbf048c0a443))

## [0.18.0](https://github.com/TrogonStack/trogon-proto/compare/v0.17.0...v0.18.0) (2026-12-03)


### Features

* **consistency:** Add minimize_latency and fully_consistent modes ([#63](https://github.com/TrogonStack/trogon-proto/issues/63)) ([0768ec5](https://github.com/TrogonStack/trogon-proto/commit/0768ec5038540a5f503b6f898ec70120fde81766))


### Bug Fixes

* **ci:** Give the Releaser key step its project ([#66](https://github.com/TrogonStack/trogon-proto/issues/66)) ([f5ff7a0](https://github.com/TrogonStack/trogon-proto/commit/f5ff7a090d822ae92399b4785d1139916083bc74))

## [0.17.0](https://github.com/TrogonStack/trogon-proto/compare/v0.16.0...v0.17.0) (2026-09-11)


### Features

* **env:** Derive environment values from an ordered pipeline ([#61](https://github.com/TrogonStack/trogon-proto/issues/61)) ([4b141cd](https://github.com/TrogonStack/trogon-proto/commit/4b141cd62c9c4e5da64f29676e8f1dc28c2a1ed5))

## [0.16.0](https://github.com/TrogonStack/trogon-proto/compare/v0.15.0...v0.16.0) (2026-08-17)


### Features

* **hierarchy:** Introduce node identifier for tenant hierarchies ([#56](https://github.com/TrogonStack/trogon-proto/issues/56)) ([859daae](https://github.com/TrogonStack/trogon-proto/commit/859daae86f86241621b47e975ee30bb83c60b38e))


### Bug Fixes

* **ci:** Align release sign-off identity with the release bot account ([#59](https://github.com/TrogonStack/trogon-proto/issues/59)) ([b288e78](https://github.com/TrogonStack/trogon-proto/commit/b288e781ea917dc13e242152cbbcea16fec2ddd4))

## [0.15.0](https://github.com/TrogonStack/trogon-proto/compare/v0.14.0...v0.15.0) (2026-05-28)


### Features

* **content:** Introduce typed content envelope ([#54](https://github.com/TrogonStack/trogon-proto/issues/54)) ([9b413b5](https://github.com/TrogonStack/trogon-proto/commit/9b413b57646d64f5f894f71d498e694132c3ffaa))

## [0.14.0](https://github.com/TrogonStack/trogon-proto/compare/v0.13.1...v0.14.0) (2026-05-25)


### Features

* **actor:** Preserve event causality ([#52](https://github.com/TrogonStack/trogon-proto/issues/52)) ([b5d060f](https://github.com/TrogonStack/trogon-proto/commit/b5d060f2da2003a94b6a47dd62a09ccbf43a41a6))
* **nats:** Define micro proto contract ([#50](https://github.com/TrogonStack/trogon-proto/issues/50)) ([1a55494](https://github.com/TrogonStack/trogon-proto/commit/1a55494709717775f89efc143a0b4c6a6e445be0))

## [0.13.1](https://github.com/TrogonStack/trogon-proto/compare/v0.13.0...v0.13.1) (2026-05-06)


### Bug Fixes

* **error:** Align templates with Error Specification ADR ([#48](https://github.com/TrogonStack/trogon-proto/issues/48)) ([53ac7ec](https://github.com/TrogonStack/trogon-proto/commit/53ac7ec9cdb65c26ce62336830942731967d55cf))

## [0.13.0](https://github.com/TrogonStack/trogon-proto/compare/v0.12.0...v0.13.0) (2026-05-05)


### Features

* **error:** Allow templates to declare static metadata ([#45](https://github.com/TrogonStack/trogon-proto/issues/45)) ([b63c179](https://github.com/TrogonStack/trogon-proto/commit/b63c17908f0af270cd1932f374102aef03a689af))

## [0.12.0](https://github.com/TrogonStack/trogon-proto/compare/v0.11.0...v0.12.0) (2026-05-02)


### Features

* **error:** Add oneof value_policy to FieldOptions ([#43](https://github.com/TrogonStack/trogon-proto/issues/43)) ([975dfa3](https://github.com/TrogonStack/trogon-proto/commit/975dfa3772f7c84055026df7c0dce2bf8a5cd2c0))

## [0.11.0](https://github.com/TrogonStack/trogon-proto/compare/v0.10.0...v0.11.0) (2026-05-02)


### Features

* **error:** Add visibility, metadata, and help_links to template ([#41](https://github.com/TrogonStack/trogon-proto/issues/41)) ([92fa640](https://github.com/TrogonStack/trogon-proto/commit/92fa640784c17cd62a8868b509321e2ec27f665a))

## [0.10.0](https://github.com/TrogonStack/trogon-proto/compare/v0.9.0...v0.10.0) (2026-05-01)


### Features

* **error:** Add field-level visibility option for error metadata ([#39](https://github.com/TrogonStack/trogon-proto/issues/39)) ([ce48712](https://github.com/TrogonStack/trogon-proto/commit/ce48712d1e52045c0d7d109f73f6d936f6ba4363))

## [0.9.0](https://github.com/TrogonStack/trogon-proto/compare/v0.8.0...v0.9.0) (2026-04-29)


### Features

* **error:** Align runtime integrations on a shared contract ([#37](https://github.com/TrogonStack/trogon-proto/issues/37)) ([200fb3e](https://github.com/TrogonStack/trogon-proto/commit/200fb3ee81968d4d594a90ea409be129cf72168b))

## [0.8.0](https://github.com/TrogonStack/trogon-proto/compare/v0.7.0...v0.8.0) (2026-03-14)


### Features

* Add v1alpha1 Consistency pattern for read-after-write ([#34](https://github.com/TrogonStack/trogon-proto/issues/34)) ([6b860a9](https://github.com/TrogonStack/trogon-proto/commit/6b860a9202dec405ad86c2245361e01d529dabeb))

## [0.7.0](https://github.com/TrogonStack/trogon-proto/compare/v0.6.0...v0.7.0) (2026-02-12)


### Features

* Add stream prefix options.proto ([#32](https://github.com/TrogonStack/trogon-proto/issues/32)) ([49483b9](https://github.com/TrogonStack/trogon-proto/commit/49483b9a97326a2b09fcf16c0f277825497df1b9))

## [0.6.0](https://github.com/TrogonStack/trogon-proto/compare/v0.5.0...v0.6.0) (2026-02-11)


### Features

* Add object ID options.proto ([#30](https://github.com/TrogonStack/trogon-proto/issues/30)) ([2d4ee42](https://github.com/TrogonStack/trogon-proto/commit/2d4ee42aecfaeeb74beddb85cc62eada2702c7ba))

## [0.5.0](https://github.com/TrogonStack/trogon-proto/compare/v0.4.2...v0.5.0) (2026-02-09)


### Features

* Add cursor pagination messages for Relay GraphQL ([#27](https://github.com/TrogonStack/trogon-proto/issues/27)) ([bde7757](https://github.com/TrogonStack/trogon-proto/commit/bde7757f552931c5c457b7e4e407b349fe943fe2))

## [0.4.2](https://github.com/TrogonStack/trogon-proto/compare/v0.4.1...v0.4.2) (2026-01-31)


### Bug Fixes

* Add optional to default_value ([#25](https://github.com/TrogonStack/trogon-proto/issues/25)) ([c90925d](https://github.com/TrogonStack/trogon-proto/commit/c90925d123fb65917b88e84412a7b2fbe4cbb262))

## [0.4.1](https://github.com/TrogonStack/trogon-proto/compare/v0.4.0...v0.4.1) (2026-01-31)


### Bug Fixes

* Proto oneof name of Trim ([#23](https://github.com/TrogonStack/trogon-proto/issues/23)) ([0c954ec](https://github.com/TrogonStack/trogon-proto/commit/0c954ecc660891256574cb4aed2fb419fa8bdfd0))

## [0.4.0](https://github.com/TrogonStack/trogon-proto/compare/v0.3.0...v0.4.0) (2026-01-28)


### Features

* Add support for repeated field types in EnvVarOption ([#21](https://github.com/TrogonStack/trogon-proto/issues/21)) ([374222c](https://github.com/TrogonStack/trogon-proto/commit/374222c89eb4527fa8f1673a9597d9d4d6eda260))

## [0.3.0](https://github.com/TrogonStack/trogon-proto/compare/v0.2.0...v0.3.0) (2026-01-27)


### Features

* Add env protos ([#19](https://github.com/TrogonStack/trogon-proto/issues/19)) ([b525438](https://github.com/TrogonStack/trogon-proto/commit/b525438c5d6e7abf43b1813a76b9bd035dde60c6))

## [0.2.0](https://github.com/TrogonStack/trogon-proto/compare/v0.1.0...v0.2.0) (2026-01-14)


### Features

* Add Elixir module prefix to proto files ([1ec1d83](https://github.com/TrogonStack/trogon-proto/commit/1ec1d838b8290a93d4cf6dbcd4d7dda8c9afdfac))
* Add uuid proto ([#1](https://github.com/TrogonStack/trogon-proto/issues/1)) ([0c06e60](https://github.com/TrogonStack/trogon-proto/commit/0c06e600b2b4e8f5da417dd04cd2f67ac5fd820f))


### Bug Fixes

* Rename UUID-related options for clarity in options.proto ([#9](https://github.com/TrogonStack/trogon-proto/issues/9)) ([a7a0814](https://github.com/TrogonStack/trogon-proto/commit/a7a08147a51c3da305a53f7cffc51ffd6c12872b))

## [0.1.0](https://github.com/TrogonStack/trogon-proto/compare/v0.1.0...v0.1.0) (2026-01-11)


### Features

* Add uuid proto ([#1](https://github.com/TrogonStack/trogon-proto/issues/1)) ([0c06e60](https://github.com/TrogonStack/trogon-proto/commit/0c06e600b2b4e8f5da417dd04cd2f67ac5fd820f))


### Bug Fixes

* Rename UUID-related options for clarity in options.proto ([#9](https://github.com/TrogonStack/trogon-proto/issues/9)) ([a7a0814](https://github.com/TrogonStack/trogon-proto/commit/a7a08147a51c3da305a53f7cffc51ffd6c12872b))
