# Changelog

## [0.6.1](https://github.com/xseman/decorator-toolkit/compare/v0.6.0...v0.6.1) (2026-12-19)


### Build System

* move to Bun 1.5 and TypeScript 7.1.2 ([#15](https://github.com/xseman/decorator-toolkit/issues/15)) ([e9b142c](https://github.com/xseman/decorator-toolkit/commit/e9b142cf01386381716a8f22c5ad7c14844fc033))


### Maintenance

* bump xseman/coverage to v0.4.1 ([#17](https://github.com/xseman/decorator-toolkit/issues/17)) ([8f5967a](https://github.com/xseman/decorator-toolkit/commit/8f5967ac20009466ae7d1443b697c6bf41667d1e))

## [0.6.0](https://github.com/xseman/decorator-toolkit/compare/v0.5.0...v0.6.0) (2026-11-23)


### ⚠ BREAKING CHANGES

* multiDispatch, delay and readonly are removed. delegate is renamed to singleflight and ExactTimeReportData to ExecTimeReportData, whose `result` is now optional. dispose runs disposers in reverse declaration order.

### Features

* tighten decorator semantics, add batch, deprecated and clearCache ([#14](https://github.com/xseman/decorator-toolkit/issues/14)) ([841225f](https://github.com/xseman/decorator-toolkit/commit/841225f3facfdf3ab3d98581db4a3913647d99b4))


### Documentation

* make CLAUDE.md the source file and AGENTS.md a symlink ([7b3a4b0](https://github.com/xseman/decorator-toolkit/commit/7b3a4b048ee8b4504189bb8fecc9dd887a12f139))
* rename CLAUDE.md to AGENTS.md ([0204cbe](https://github.com/xseman/decorator-toolkit/commit/0204cbe5dfe145742e773fda0df5d2b26b5ab945))


### Maintenance

* publish to npm with a trusted publisher ([7841bbd](https://github.com/xseman/decorator-toolkit/commit/7841bbd6c468ab8eae47eaf9a29de0a5d6270193))

## [0.5.0](https://github.com/xseman/decorator-toolkit/compare/v0.4.0...v0.5.0) (2026-09-09)


### ⚠ BREAKING CHANGES

* simplify the decorator surface, add circuitBreaker, accept both call forms ([#11](https://github.com/xseman/decorator-toolkit/issues/11))

### Features

* simplify the decorator surface, add circuitBreaker, accept both call forms ([#11](https://github.com/xseman/decorator-toolkit/issues/11)) ([f4cd757](https://github.com/xseman/decorator-toolkit/commit/f4cd75729f5cbe5bba51aefd568e101d57deff08))


### Maintenance

* skip the coverage comment on release pull requests ([503af3a](https://github.com/xseman/decorator-toolkit/commit/503af3a4d3cee8cf0bb913eedb6c4ca9ba43b9cf))

## [0.4.0](https://github.com/xseman/decorator-toolkit/compare/v0.3.0...v0.4.0) (2026-04-08)


### ⚠ BREAKING CHANGES

* resolve types from src and stop emitting declarations

### Features

* **dispose:** add dispose and lazy decorators ([#10](https://github.com/xseman/decorator-toolkit/issues/10)) ([b4d33c6](https://github.com/xseman/decorator-toolkit/commit/b4d33c663cc369632ed9e204d199003d98afa4c7))


### Documentation

* clarify legacy barrel and suffix import usage ([6ee8cd4](https://github.com/xseman/decorator-toolkit/commit/6ee8cd4306a6ecc1855adc7defc56c73cf336ab8))
* update installation ([db40f0e](https://github.com/xseman/decorator-toolkit/commit/db40f0ee6e717552c5bdf6ed44b44a2f78492a19))


### Build System

* resolve types from src and stop emitting declarations ([4c62dce](https://github.com/xseman/decorator-toolkit/commit/4c62dceb350a31ce502d54a59bad39511428b91f))

## [0.3.0](https://github.com/xseman/decorator-toolkit/compare/v0.2.0...v0.3.0) (2026-04-05)


### ⚠ BREAKING CHANGES

* legacy decorators with tc39 and switch legacy exports to subpath /legacy ([#7](https://github.com/xseman/decorator-toolkit/issues/7))

### Features

* legacy decorators with tc39 and switch legacy exports to subpath /legacy ([#7](https://github.com/xseman/decorator-toolkit/issues/7)) ([0585e1b](https://github.com/xseman/decorator-toolkit/commit/0585e1b32f9aa013bfbf1cda27847a0dded2550a))

## [0.2.0](https://github.com/xseman/decorator-toolkit/compare/v0.1.3...v0.2.0) (2026-04-02)


### ⚠ BREAKING CHANGES

* **cache:** replace memoize APIs with cache decorators ([#5](https://github.com/xseman/decorator-toolkit/issues/5))

### Features

* **cache:** replace memoize APIs with cache decorators ([#5](https://github.com/xseman/decorator-toolkit/issues/5)) ([403044e](https://github.com/xseman/decorator-toolkit/commit/403044e085d6b4c71d3962414663bcccf96666bd))


### Bug Fixes

* harden dual-call decorator dispatch ([daaf552](https://github.com/xseman/decorator-toolkit/commit/daaf552c4db6805e7b0ad8205987d26c04b42d37))


### Dependency Updates

* update versions ([315245f](https://github.com/xseman/decorator-toolkit/commit/315245f684ad8f19bfc0f8930e5d4c7f8a77b628))


### Maintenance

* add coverage reporting ([8e03479](https://github.com/xseman/decorator-toolkit/commit/8e03479dff15d9e1b7c7ef382ae3d8322735c12f))
* update release-please pr title ([e08f212](https://github.com/xseman/decorator-toolkit/commit/e08f2120631f8aef530ab821f077d6bb25615ac7))

## [0.1.3](https://github.com/xseman/decorator-toolkit/compare/v0.1.2...v0.1.3) (2026-04-01)


### Features

* support bare syntax for default-behavior decorators ([e00c7f9](https://github.com/xseman/decorator-toolkit/commit/e00c7f97d199ea39af46113b247bf82c68a60eac))


### Testing

* **bind:** add test for private method usage ([7967605](https://github.com/xseman/decorator-toolkit/commit/7967605416e870bd86c85a2de44f268937d57c0a))

## [0.1.2](https://github.com/xseman/decorator-toolkit/compare/v0.1.1...v0.1.2) (2026-03-31)


### Features

* add bind and bindAll decorators ([12444e4](https://github.com/xseman/decorator-toolkit/commit/12444e446ee00859cc4e60c876258a7756f64fe3))


### Maintenance

* **package:** fix license and dependencies versions ([c34c2b0](https://github.com/xseman/decorator-toolkit/commit/c34c2b0cc6b4f00f4b974e956aa10fc127b0dc93))

## [0.1.1](https://github.com/xseman/decorator-toolkit/compare/v0.1.0...v0.1.1) (2026-03-30)


### Maintenance

* add repository field to package.json ([4fefb95](https://github.com/xseman/decorator-toolkit/commit/4fefb950bede16da38962accf63c29506fd343b9))

## 0.1.0 (2026-03-30)


### Features

* initial release ([13bd89b](https://github.com/xseman/decorator-toolkit/commit/13bd89b59883aa26a99590a7844437669ae4fc7f))


### Documentation

* add examples ([1b7ae75](https://github.com/xseman/decorator-toolkit/commit/1b7ae75cf58dc33f0758164fea80234207795be2))


### Maintenance

* update bootstrap-sha in release config ([4e7678c](https://github.com/xseman/decorator-toolkit/commit/4e7678c3dba14b9b53f8dde24f7eea5e72013ee8))
* update bump settings for releases ([91c9eb2](https://github.com/xseman/decorator-toolkit/commit/91c9eb24159cea2061a82723b466f6cfd4a2db24))
* update bump settings for releases ([91c9eb2](https://github.com/xseman/decorator-toolkit/commit/91c9eb24159cea2061a82723b466f6cfd4a2db24))
