# Changelog

## 2.1.2

### Patch Changes

- 49a65d2: build(deps-dev): bump lint-staged from 17.6.0 to 17.6.1
- 929517c: build(deps-dev): bump lint-staged from 17.6.1 to 17.6.2
- 4a5ccde: build(deps-dev): bump cross-spawn from 7.0.6 to 7.1.2
- af0ff68: build(deps-dev): bump @changesets/cli from 3.0.3 to 3.1.0
- 29a26f5: build(deps-dev): bump lint-staged from 17.6.2 to 17.7.0

## 2.1.1

### Patch Changes

- f69d309: build(deps): bump dateformat from 5.0.4 to 5.0.5

## 2.1.0

### Minor Changes

- a6e7f95: Remove the `pump` dependency in favor of `stream.pipeline`, and use `import.meta.dirname` to locate `package.json` in the CLI.

## 2.0.0

### Major Changes

- a8f8593: Drop Node.js 20 from the tested versions and add Node.js 26. Tested versions are now 22, 24 and 26.

## 1.1.7

### Patch Changes

- 2892265: build(deps): bump sonic-boom from 5.0.1 to 5.0.2
- 80428b9: build(deps-dev): bump pino from 10.3.1 to 10.4.0
- a9e13d2: build(deps): bump dateformat from 5.0.3 to 5.0.4
- e8b2137: build(deps-dev): bump launch-editor from 2.14.1 to 2.14.2

## 1.1.6

### Patch Changes

- f12a205: build(deps-dev): bump brace-expansion from 1.1.12 to 1.1.18
- 2cb1dba: build(deps-dev): bump lint-staged from 17.2.0 to 17.3.0
- 210161d: build(deps-dev): bump @changesets/cli from 3.0.0 to 3.0.1
- ef5ab3b: build(deps-dev): bump lint-staged from 17.3.0 to 17.4.1
- c3677a6: build(deps): bump sonic-boom from 5.0.0 to 5.0.1
- e9301d3: build(deps-dev): bump js-yaml from 4.3.1 to 4.3.2
- 092b35d: build(deps-dev): bump lint-staged from 17.4.1 to 17.5.1
- 7cbefe6: build(deps): bump case-anything from 3.1.2 to 3.1.3
- 5a3ea01: build(deps-dev): bump @changesets/cli from 3.0.1 to 3.0.3
- 1478709: build(deps-dev): bump lint-staged from 17.5.1 to 17.6.0
- 40cf602: build(deps): bump case-anything from 3.1.3 to 3.1.7
- 2064682: build(deps-dev): bump shell-quote from 1.10.0 to 1.12.0
- 8b8f7e0: build(deps-dev): bump brace-expansion from 1.1.18 to 1.1.21

## 1.1.5

### Patch Changes

- 0e4c791: build(deps-dev): bump typescript from 6.0.2 to 6.0.3
- 56b3a2b: build(deps-dev): bump @changesets/cli from 2.30.0 to 2.31.0
- 77f3ebd: build(deps-dev): bump lint-staged from 16.4.0 to 17.0.4
- c3da8ea: build(deps-dev): bump lint-staged from 17.0.4 to 17.0.5
- 75b794c: build(deps-dev): bump lint-staged from 17.0.5 to 17.0.7
- 21036fc: build(deps-dev): bump lint-staged from 17.0.7 to 17.0.8
- 885520b: build(deps-dev): bump typescript from 6.0.3 to 7.0.2
- 0184b1e: build(deps-dev): bump lint-staged from 17.0.8 to 17.1.0
- 57bd571: build(deps-dev): bump @changesets/cli from 2.31.0 to 2.31.1
- 6829015: build(deps-dev): bump lint-staged from 17.1.0 to 17.2.0
- 0275640: build(deps): bump js-yaml and @changesets/cli

## 1.1.4

### Patch Changes

- 3756c00: build(deps-dev): bump @changesets/cli from 2.29.8 to 2.30.0
- d03c8e7: build(deps-dev): bump lint-staged from 16.3.1 to 16.3.2
- 0c0c291: build(deps-dev): bump lint-staged from 16.3.2 to 16.4.0
- 00b5b1a: build(deps-dev): bump flatted from 3.3.3 to 3.4.2
- 2dfb31a: build(deps-dev): bump typescript from 5.9.3 to 6.0.2
- 7c6d12d: build(deps): bump picomatch from 2.3.1 to 2.3.2
- 291d2c6: build(deps): bump sonic-boom from 4.2.1 to 5.0.0

## 1.1.3

### Patch Changes

- 4cfa481: build(deps): bump pump from 3.0.3 to 3.0.4

## 1.1.2

### Patch Changes

- 4024880: Update dependencies

## 1.1.1

### Patch Changes

- 42a66f1: Pin dependencies to exact version

## 1.1.0

### Minor Changes

- cae5c9d: save exact dependencies to make the package more secure

## 1.0.1

### Patch Changes

- d5e13fd: Add v0 to v1 explainer in the readme

## 1.0.0

### Major Changes

- 55693be: Migrate from commander to node:util's parseArgs (drop supports for Node.js 14 and 16)
- 55693be: Drop support for Node.js 14, 16 and 18.
- 55693be: Migrate to node:test from mocha and chai (thus dropping support for Node.js 14, 16 and 18).

All notable changes to this project will be documented in this file. See [commit-and-tag-version](https://github.com/absolute-version/commit-and-tag-version) for commit guidelines.

## [0.1.1](https://github.com/botflux/pino-logfmt/compare/v0.0.4...v0.1.1) (2024-10-18)

## Docs

- update supported Node.js version list ([08e3a86](https://github.com/botflux/pino-logfmt/commit/08e3a86f8168dee995ee5877aebb2a27952aa8ca))

## CI

- test nodejs 23 ([570211b](570211b59a032a96344dddd42b3e0486dfcc46bf))

## [0.1.0](https://github.com/botflux/pino-logfmt/compare/v0.0.4...v0.1.0) (2024-10-13)

## CI

- stop testing nodejs 21 to test nodejs 22

## [0.0.4](https://github.com/botflux/pino-logfmt/compare/v0.0.3...v0.0.4) (2024-04-07)

### Features

- introduce new `escapeMutlilineStrings` option ([18111c0](https://github.com/botflux/pino-logfmt/commit/18111c0607f2ca25be41d9040066c6b2415bcfa1))

## [0.0.3](https://github.com/botflux/pino-logfmt/compare/v0.0.2...v0.0.3) (2024-03-20)

## [0.0.2](https://github.com/botflux/pino-logfmt/compare/v0.0.1...v0.0.2) (2024-03-20)

### Bug Fixes

- remove idea files ([994f8d1](https://github.com/botflux/pino-logfmt/commit/994f8d13f0fb3eee0b802724937a6fa7f3e00acf))

## [0.0.1](https://github.com/botflux/pino-logfmt/compare/v0.0.0...v0.0.1) (2024-03-20)

### Bug Fixes

- remove test logs from tarball ([ca53951](https://github.com/botflux/pino-logfmt/commit/ca5395119b70836d004b6a92ba6836e806d18154))

## 0.0.0 (2024-03-20)

### Features

- add --time-format ([ac68eb9](https://github.com/botflux/pino-logfmt/commit/ac68eb97c86b12a0adb67ca9a73f8c680b44de8e))
- add a binary to run the transport on stdin ([95a8f0c](https://github.com/botflux/pino-logfmt/commit/95a8f0c17580336c8f807b7d36dc44de57284c16))
- add an option to flatten nested metadata ([b24ed08](https://github.com/botflux/pino-logfmt/commit/b24ed08793917f9689cbbb2c52aa147696d4616f))
- add optional case conversion ([eab9c7c](https://github.com/botflux/pino-logfmt/commit/eab9c7c267232d52ab6b31e86bef8e06a6161cf8))
- allow to pass custom levels ([d234ab9](https://github.com/botflux/pino-logfmt/commit/d234ab96582508330e65070066380480d9127a2f))
- create a basic logfmt transport ([473ba27](https://github.com/botflux/pino-logfmt/commit/473ba27cf81e63e1dfd53520f8af1f8c5f6d6427))
- enable custom levels trough the CLI ([d4ff92a](https://github.com/botflux/pino-logfmt/commit/d4ff92a6971855cac3a09099c389dc2632211fc6))
- support custom date formats ([12dca4a](https://github.com/botflux/pino-logfmt/commit/12dca4aa5784399a03878d4e1a39d5d508484c97))

### Bug Fixes

- add shebang to be able to run the js binary ([635c55c](https://github.com/botflux/pino-logfmt/commit/635c55ccb6c6f40174a9287a0cefb6a4dc3619a3))
