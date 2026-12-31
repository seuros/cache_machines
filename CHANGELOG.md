# Changelog

## [0.4.2](https://github.com/seuros/cache_machines/compare/cache_machines/v0.4.1...cache_machines/v0.4.2) (2026-12-31)


### Bug Fixes

* **deps:** require magnus 0.10 and matryona-machines 0.8 ([36d3530](https://github.com/seuros/cache_machines/commit/36d3530a9a6e3765eab14267408e13f2508d41ec))

## [0.4.1](https://github.com/seuros/cache_machines/compare/cache_machines/v0.4.0...cache_machines/v0.4.1) (2026-11-16)


### Bug Fixes

* fix wrapped classes at load so building a value runs no Ruby ([7d9ee47](https://github.com/seuros/cache_machines/commit/7d9ee47c4a37b5cc3081df9c4971f21c8211e217))

## [0.4.0](https://github.com/seuros/cache_machines/compare/cache_machines/v0.3.2...cache_machines/v0.4.0) (2026-11-16)


### ⚠ BREAKING CHANGES

* seal CacheMachines::Lru and drop the Default bound on Lru keys

### Features

* seal CacheMachines::Lru and drop the Default bound on Lru keys ([078344c](https://github.com/seuros/cache_machines/commit/078344cbf653eb4891322caa936e9cbe3834f49b))

## [0.3.2](https://github.com/seuros/cache_machines/compare/cache_machines/v0.3.1...cache_machines/v0.3.2) (2026-11-14)


### Bug Fixes

* **deps:** require matryona-machines &gt;= 0.4 ([9ca18ea](https://github.com/seuros/cache_machines/commit/9ca18eacb4125b68fc3acbbd55630146fbb8ddef))

## [0.3.1](https://github.com/seuros/cache_machines/compare/cache_machines/v0.3.0...cache_machines/v0.3.1) (2026-11-14)


### Bug Fixes

* **deps:** require matryona-machines &gt;= 0.3 ([8457b36](https://github.com/seuros/cache_machines/commit/8457b3615d15c5c9cb4cbda2b5036a276d4628aa))

## [0.3.0](https://github.com/seuros/cache_machines/compare/cache_machines/v0.2.0...cache_machines/v0.3.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* adopt matryona-machines 0.2 (symbols! tables, frozen-first)

### Features

* adopt matryona-machines 0.2 (symbols! tables, frozen-first) ([7556afb](https://github.com/seuros/cache_machines/commit/7556afb823a70c16417c22390ceb5b955990ebfd))

## [0.2.0](https://github.com/seuros/cache_machines/compare/cache_machines/v0.1.4...cache_machines/v0.2.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* answer Refusal/Access/Removal, admit never loses an eviction, Evicted validated, sealed and resolved at load

### Features

* answer Refusal/Access/Removal, admit never loses an eviction, Evicted validated, sealed and resolved at load ([adac5a9](https://github.com/seuros/cache_machines/commit/adac5a9939b9e2468e7a9a99aed1db283fe96f94))

## [0.1.4](https://github.com/seuros/cache_machines/compare/cache_machines/v0.1.3...cache_machines/v0.1.4) (2026-11-06)


### Bug Fixes

* crates.io keywords and categories for the core ([03e3752](https://github.com/seuros/cache_machines/commit/03e375232563df5cf56b4bbe8435540048b3f2c7))

## [0.1.3](https://github.com/seuros/cache_machines/compare/cache_machines/v0.1.2...cache_machines/v0.1.3) (2026-11-06)


### Bug Fixes

* keep test sources out of the packaged gem and crate ([28635a4](https://github.com/seuros/cache_machines/commit/28635a4df2b2313914957f8cf8b068934bb35f7d))

## [0.1.2](https://github.com/seuros/cache_machines/compare/cache_machines/v0.1.1...cache_machines/v0.1.2) (2026-11-06)


### Bug Fixes

* cross builds no longer compile for the host ([33bc4f3](https://github.com/seuros/cache_machines/commit/33bc4f3fd1ba7bc19bda7930b9d998254d70f923))

## [0.1.1](https://github.com/seuros/cache_machines/compare/cache_machines-v0.1.0...cache_machines/v0.1.1) (2026-11-06)


### Features

* initial extraction ([3569bc6](https://github.com/seuros/cache_machines/commit/3569bc6ccda4ec7c7bc345ab7be84f92e8edcedd))
