# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.11.0] - 2026-12-22

### Changed

- **Breaking:** the std dependency moves to `^11.0.0`, so a project that also depends on std moves with it. Building needs mach 8.23.0 or later.
- `DocumentError.json` and `DocumentError.alloc` hold the error types of json 0.5 and std 11.
- `parse_document` releases the JSON tree before it returns, where it left it in the allocator it was given.
- json `^0.5.0` is required.

## [0.10.0] - 2026-12-12

### Changed
- **Breaking:** mach-json moves to `^0.2.0` (#63). `DocumentError.json` carries mach-json 0.2.0's `JsonError`, so a consumer with its own mach-json dependency must move to 0.2.0 too. The document reader passes each key's length to `value_find`.

## [0.9.1] - 2026-12-11

### Changed
- Requires mach 8 and builds against std 10.9.0 and json 0.1.3 (briar-systems/mach#5311). `[project].mach` moves from `^7` to `^8`, and the pins live in `mach.toml` as `pin`, where they were `dep/std` and `dep/json` gitlinks. `.gitmodules` is gone and `dep/` is ignored, so `mach dep pull .` realizes them. The API is unchanged.

## [0.9.0] - 2026-12-03

### Changed
- gltf builds with mach 7, and the library is exported.
- JSON parses through mach-json in place of `std.data.json`, which left std in std 10. mach-json is a new dependency, selected by release, `^0.1.0`, and pinned at 0.1.0.
- std is selected by release, `^10.5.0`, and pinned at std 10.5.0, so the release reproduces from its tag.
- CI and CD run on mach 7.7.0, the oldest compiler std 10.5.0 accepts.

### Fixed
- Library archives are no longer all named `-target`, each overwriting the last.

## [0.8.0] - 2026-09-26

### Changed
- **Breaking: builds against std 9.0.0 and requires mach 6** (#54). `[dep.std]` moves from `^8.0` to `^9.0`, realized to v9.0.0 by the committed `dep/std` gitlink, and `[project].mach` rises from `^5.12` to `^6`, which std 9 requires. Resolution is flat, so a consumer of mach-gltf must move to std 9 and mach 6 with it. No library source changed.
- test: tests are named with identifiers (`test subject__case`), as mach 6 requires, and pruned to the mach 6 test policy, from 38 to 27 (#54). The byte readers, element size tables, glb spec constants and `is_valid` checks are dropped, as are tests another covers: the `parse_glb` happy path and the packed vec3 read, both exercised by `load_glb__accessor_reads_over_bin`, and the non-object root check, now asserted in `load_glb__container_vs_document_failure`. Test-only helpers are `#[testing]`.
- ci: the lib job seeds mach v6.0.0 until the family pin moves (briar-systems/.github#103) (#54).
- docs: the README states the mach 6 and std 9 requirement (#54), and its dependency stanza names `version = "^0.8.0"`.

## [0.7.2] - 2026-09-25

### Changed
- The library surface moves from `src/gltf.mach` to `src/lib/gltf.mach`, following the family layout for artifact entries (#50). A bare `use gltf;` is unaffected, since it binds the default artifact's entry wherever that lives, and every other module path (`gltf.accessor`, `gltf.doc`, `gltf.glb`, `gltf.parse`, `gltf.bytes`) is unchanged. The entry module's own full path becomes `gltf.lib.gltf` in place of `gltf.gltf`. `src/lib/` is the artifact that builds a compiled library to ship, not the surface a direct dependency names, so a dependency imports the bare `use gltf;`. `mach test . --list` collects the same 38 tests as before.

## [0.7.1] - 2026-09-25

### Fixed
- The README adds the library with `mach dep add` and shows the stanza it writes, a `version = "^0.7.0"` release range rather than `ref = "branch/main"` (#42).

## [0.7.0] - 2026-09-25

### Changed
- **Breaking: builds against std 8.0.0 and requires mach 5.12** (#43). `[dep.std]` moves from `^6.0` to `^8.0`, realized to v8.0.0 by the committed `dep/std` gitlink, and `[project].mach` rises from `^5.9` to `^5.12`, which std 8 requires. Resolution is flat, so a consumer of gltf must move to std 8 and mach 5.12 with it, and must rebuild anything that links std rather than only recompiling against the new sources. No source change was needed: nothing here calls `io.runtime.make`, reads `data.toml.Value` or uses `buffers.SecretSource`, the surfaces std 7 and 8 changed, and the page allocator now honouring `align` is used only by tests, which pass unchanged. Every test module is reached from `gltf.mach`, so mach 5.12's closure-scoped `mach test .` (briar-systems/mach#3813) still collects all 38 tests on every target. The README's requirement line now names mach 5.12 and std 8.
- ci: the lib job seeds mach v5.12.0 until the family pin moves (briar-systems/.github#103) (#43).

## [0.6.0] - 2026-09-19

Builds against std 6.0.0. Requires mach 5.9 or later.

### Changed
- **Builds against std 6.0.0** (#38). `[dep.std]` moves from `^5.7.1` to `^6.0`, realized to v6.0.0 by the committed `dep/std` gitlink. Verified from a clean build: no source change was needed, since nothing here sorts, uses `Heap`, `Map`, `Set`, constant-time comparisons or `buffers` accounts, the surfaces std 6 reshaped. `[project].mach` rises from `^5.5.2` to `^5.9`, the family seed.

## [0.5.0] - 2026-09-19

Builds against std 5.7.1 and releases through the family CD workflow. Requires mach 5.5.2 or later.

### Changed
- **Builds against std 5.7.1** (#33). `[dep.std]` moves from `tag/v4.0.0` to the version range `^5.7.1`, realized to v5.7.1 by the committed `dep/std` gitlink, so this library resolves alongside a root project on any std 5.7+ minor instead of conflicting the day std tags the next one. Verified from a clean build: no source change was needed, since nothing here uses the clocks, cancellation scopes or `buffers.Source` that std 5 changed. `[project].mach` rises from `^5.3` to `^5.5.2`, which is what std 5.7.1 itself requires, and no higher.
- ci: the tag-triggered workflow file is `cd.yml`, the family-wide name (#31). Its content and `Release` name are unchanged.
- ci: release runs are serialized per tag with a `concurrency` group, as the shared release workflow now requires, so a duplicate tag-push delivery waits and then finds the release already published (#29).
- manifest: `[project]` declares the compiler range `mach = "^5.3"`, so mach 5.3 and later stop warning on every build (#27). mach 5.2.x rejects the key, so building now needs mach 5.3 or later.
- license: copyright is attributed to Briar Systems LLC (#25). The MIT terms are unchanged.
- ci: a pushed `v*` tag is released by the family's shared release workflow (`briar-systems/.github` `mach-release.yml`). It checks the tag against the manifest version and the changelog, runs every CI leg, then publishes the GitHub release with that version's changelog section as notes (#23). A manual dispatch rehearses the same path without a tag.

## [0.4.1] - 2026-09-16

Builds against std 4.0.0. Requires mach 5.2.0 or later.

### Changed
- **Builds against std 4.0.0, which requires mach 5.2.0 or later** (#19). `[dep.std]` moves from `tag/v3.2.0` to `tag/v4.0.0`. None of the names std 4.0.0 removed are used here, and no std type in this library's API changed, so no source changes were needed.

## [0.4.0] - 2026-09-16

Builds with Mach 5.0 and std 3.2.0, and every failure is a closed error tag. This is a breaking release: error results, optional references and glTF enumerations all change type.

### Added
- manifest: `linux-arm64` and `darwin-aarch64` targets, so the native aarch64 hosts build and test for themselves instead of falling back to linux-x86_64.

### Changed
- ci: CI runs the family pipeline (`briar-systems/.github` `mach-lib.yml`) on the pinned, checksum-verified mach seed: debug and release build and test, `mach fmt --check` and an all-targets release build on x86_64-linux for pull requests into dev, plus native aarch64-linux, windows and darwin legs for pull requests into main. A `gate` job is the one required check.
- **Builds against std 3.2.0** (#15). `[dep.std]` moves from `tag/v2.1.0` to `tag/v3.2.0`. No source changes were needed since this library does no io.
- **Builds with Mach 5.0.** The dependency is `[dep.std]`, pinned by the committed `dep/std` gitlink, and `mach.lock` is gone. Every profile states its full field set and the linux-x86_64 target, debug profile and library artifact are the defaults.
- **Failures are closed error tags, not strings.** `Result[T, str]` becomes `res[T, E]`: `read_header`, `chunk_iter` and `parse_glb` fail with `ContainerError`; `parse_document` with `DocumentError` (`json`, `alloc`, `version`, `missing: Site`, `invalid: Site`); `load_glb` with `LoadError` (`container`, `document`); `plan` with `PlanError`; `read_f32`, `read_u32`, `read_u16` and `read_u8` with `ReadError` (`component_type`, `capacity`).
- **`chunk_next(it)` returns `res[opt[Chunk], ContainerError]`** instead of filling an out parameter and returning a boolean.
- **doc: the `NONE` sentinel is gone.** Indices are `usize`, and an optional reference (`scene`, `mesh`, `skin`, `camera`, `indices`, `material`, `buffer_view`, `source`, `sampler`, `skeleton`, `inverse_bind_matrices`, `target_node`) is `opt[usize]`. A material texture reference is `opt[TextureRef]`.
- **doc: every glTF enumeration is a tag.** `ComponentType`, `AccessorType`, `PrimitiveMode`, `Interpolation`, `TargetPath` and `AlphaMode` replace their integer aliases and `COMPONENT_*`, `TYPE_*`, `MODE_*`, `INTERP_*`, `PATH_*` and `ALPHA_*` constants, and the new `BufferTarget`, `MagFilter`, `MinFilter` and `WrapMode` type the buffer view target and sampler fields. `component_count` and `component_size` are total and no longer return 0.
- **parse: the input is held to the specification's shapes.** A required member that is absent is `missing`, and a wrong JSON type, a negative index, a non-integer index or a code outside its enumeration is `invalid`, where it used to fall back to a default or `NONE`. A document whose `asset.version` is not 2.x, or whose `minVersion` is above 2.0, is refused with `version`.

### Fixed
- String members are decoded. Names, URIs and MIME types used to be copied with their JSON escapes intact, so `"a\/b"` read back as `a\/b`.

## [0.3.0] - 2026-08-07

A `Document` now owns its strings, so it no longer borrows the JSON buffer it
was parsed from.

### Changed
- **doc: every string field is an owned, null-terminated `str` instead of a borrowed `StrView`** (#7, #8). Nothing in a parsed `Document` points into the source JSON, so a caller may free or reuse those bytes the moment `parse_document` returns. Every std string function now applies directly to a name or URI, and `view_eq` — the byte comparison this library hand-rolled because `str` functions could not reach a view — is gone in favour of `str_equals`. An absent member is an owned empty string rather than nil, so consumers never nil-check before comparing or formatting.
- parse: the eight parse functions that newly allocate (`parse_asset`, `parse_buffer`, `parse_buffer_view`, `parse_accessor`, `parse_material`, `parse_texture`, `parse_image`, `parse_sampler`) take the allocator and return `Result`, matching the rule the file already followed for the array parsers.
- manifest: Re-touched `mach.toml` to RFC-exact totality per mach#1964/mach#1979.

### Fixed
- Builds against mach-std 0.25.x. `StrView` moved to `std.types.view.View` in mach-std `25b7ba0`; the borrowed design is what turned that move into a breakage, so this release removes the coupling rather than chasing the rename.

### Lifetime discipline, unchanged
An arena freed wholesale, matching `std.data.json`'s own Value tree. There is no
per-field teardown to call and none was added.

### Verification
- 26/26 tests against mach-std 0.25.1.
- A new test parses a document, overwrites **every byte** of the source buffer with `0xAA`, then reads the strings back. It fails against the borrowed implementation (23 passed, 3 failed) and passes against this one, so it is not vacuous.

## [0.2.0] - 2026-07-07

Updates the project's manifest (`mach.toml`) to the V2 manifest format and points dependencies to git URLs.

### Changed
- manifest: Migrated manifest layout and dependencies to comply with the V2 manifest spec.
