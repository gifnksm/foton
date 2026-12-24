# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!-- next-header -->

## [Unreleased] - ReleaseDate

## [0.1.6] - 2026-12-24

### Changed

* Update the Git registry backend to `git2` 0.22.0 with bundled [libgit2 2.0.0].

### Security

* Cloning or updating a malicious Git registry with foton v0.1.5 could exhaust
  memory or write files outside the registry's working tree. These issues were
  fixed in [libgit2 1.9.8], whose fixes are included in this release.
* The `git2` update clears the audit finding for [RUSTSEC-2026-0706]. foton did
  not call the affected binary diff API, `DiffBinaryFile::data()`.

[libgit2 1.9.8]: https://github.com/libgit2/libgit2/releases/tag/v1.9.8
[libgit2 2.0.0]: https://github.com/libgit2/libgit2/releases/tag/v2.0.0
[RUSTSEC-2026-0706]: https://rustsec.org/advisories/RUSTSEC-2026-0706.html

## [0.1.5] - 2026-12-12

### Security

* Update `libz-sys` from 1.1.30 to 1.1.33. The build script in
  [RUSTSEC-2026-0418] could expose environment variables in build output on
  Unix. It skipped the affected compiler probe when targeting Windows, so builds
  of foton v0.1.4 were unaffected. The heap overflow in [RUSTSEC-2026-0544]
  required nonblocking gzip writes through zlib's `gz*` APIs. foton used zlib
  through libgit2 for Git object compression and decompression, which uses the
  deflate and inflate APIs.
* Update `quinn-proto` from 0.11.16 to 0.11.19 and `quinn-udp` from 0.5.15 to
  0.5.16 to address QUIC denial-of-service issues ([RUSTSEC-2026-0338],
  [RUSTSEC-2026-0339], [RUSTSEC-2026-0340], [RUSTSEC-2026-0341],
  [RUSTSEC-2026-0342], [RUSTSEC-2026-0523], [RUSTSEC-2026-0524], and
  [RUSTSEC-2026-0538]). The dependencies appeared in the v0.1.4 lockfile through
  reqwest's optional HTTP/3 support. foton left HTTP/3 disabled, so neither
  crate was built into the Windows releases.
* Update `serde_json` from 1.0.154 to 1.0.157. The three issues did not affect
  the foton v0.1.4 CLI.

  * [RUSTSEC-2026-0649] concerns converting a JSON map into a `RawValue` without
    validating the resulting JSON. foton read the database envelope's `RawValue`
    directly from the local JSON file.
  * [RUSTSEC-2026-0650] concerns a stack overflow when deserializing crafted
    input into `serde_json::Value` with `raw_value` enabled. foton enabled
    `raw_value` and deserialized the database payload into a typed schema with
    no `Value` fields.
  * [RUSTSEC-2026-0659] concerns invalid UTF-8 in errors when deserializing maps
    with boolean keys. The database maps used package names and versions as
    keys.
* Update `url` from 2.5.8 to 2.5.9 to address a stack overflow when calling
  `Url::origin()` on nested `blob:` URLs ([RUSTSEC-2026-0592]). The v0.1.4
  manifest, registry, and download paths did not call the affected API.
* Update `rustix` from 1.1.5 to 1.1.6 to address unsound handling of zero-length
  extended-attribute buffers ([RUSTSEC-2026-0486]). The dependency came from
  tempfile's Unix support and was absent from the v0.1.4 Windows builds.
* Replace yanked versions in `Cargo.lock` to clear audit warnings.

  * Update `chacha20` from 0.10.1 to 0.10.2. The [upstream SSE2 fix] had no
    runtime impact on foton v0.1.4 because the dependency was absent from the
    Windows builds.
  * Update `pin-project-lite` from 0.2.17 to 0.2.19, which fixes
    [macro validation bugs]. The dependency was used in v0.1.4's async stack. No
    affected macro usage was identified in the Windows builds.
  * Update `serde`, `serde_core`, and `serde_derive` from 1.0.229 to 1.0.230.
    The yanked versions had [incorrect minimum Rust version metadata] for
    toolchains older than 1.71. foton v0.1.4 already required Rust 1.96 or
    later.

[RUSTSEC-2026-0338]: https://rustsec.org/advisories/RUSTSEC-2026-0338.html
[RUSTSEC-2026-0339]: https://rustsec.org/advisories/RUSTSEC-2026-0339.html
[RUSTSEC-2026-0340]: https://rustsec.org/advisories/RUSTSEC-2026-0340.html
[RUSTSEC-2026-0341]: https://rustsec.org/advisories/RUSTSEC-2026-0341.html
[RUSTSEC-2026-0342]: https://rustsec.org/advisories/RUSTSEC-2026-0342.html
[RUSTSEC-2026-0418]: https://rustsec.org/advisories/RUSTSEC-2026-0418.html
[RUSTSEC-2026-0486]: https://rustsec.org/advisories/RUSTSEC-2026-0486.html
[RUSTSEC-2026-0523]: https://rustsec.org/advisories/RUSTSEC-2026-0523.html
[RUSTSEC-2026-0524]: https://rustsec.org/advisories/RUSTSEC-2026-0524.html
[RUSTSEC-2026-0538]: https://rustsec.org/advisories/RUSTSEC-2026-0538.html
[RUSTSEC-2026-0544]: https://rustsec.org/advisories/RUSTSEC-2026-0544.html
[RUSTSEC-2026-0592]: https://rustsec.org/advisories/RUSTSEC-2026-0592.html
[RUSTSEC-2026-0649]: https://rustsec.org/advisories/RUSTSEC-2026-0649.html
[RUSTSEC-2026-0650]: https://rustsec.org/advisories/RUSTSEC-2026-0650.html
[RUSTSEC-2026-0659]: https://rustsec.org/advisories/RUSTSEC-2026-0659.html
[upstream SSE2 fix]: https://github.com/RustCrypto/stream-ciphers/pull/580
[macro validation bugs]: https://github.com/taiki-e/pin-project-lite/blob/main/CHANGELOG.md#0219---2026-12-02
[incorrect minimum Rust version metadata]: https://github.com/serde-rs/serde/issues/3088

## [0.1.4] - 2026-10-23

### Added

* Embed dependency information in binaries published on GitHub Releases using
  [`cargo auditable`], enabling dependency inspection and vulnerability
  scanning.

[`cargo auditable`]: https://github.com/rust-secure-code/cargo-auditable

### Changed

* Use rustls instead of native-tls for HTTPS package downloads, retaining
  Windows certificate store integration.
* Publish crates through crates.io trusted publishing and attest GitHub release
  assets

### Security

* Update the transitive dependency `ctutils` from 0.4.2 to 0.4.5 to address
  [RUSTSEC-2026-0385] (non-constant-time mask generation and `u128`
  comparisons).
* Update the dependency `zip` from 8.6.0 to 9.0.5 to address [RUSTSEC-2026-0367]
  (preservation of SUID/SGID bits during extraction), [RUSTSEC-2026-0368]
  (creation of symlinks targeting paths outside the extraction directory), and
  [RUSTSEC-2026-0369] (permission changes through symlinks without confining the
  target).

[RUSTSEC-2026-0367]: https://rustsec.org/advisories/RUSTSEC-2026-0367
[RUSTSEC-2026-0368]: https://rustsec.org/advisories/RUSTSEC-2026-0368
[RUSTSEC-2026-0369]: https://rustsec.org/advisories/RUSTSEC-2026-0369
[RUSTSEC-2026-0385]: https://rustsec.org/advisories/RUSTSEC-2026-0385

## [0.1.3] - 2026-08-29

### Added

* Add `-V` and `--version`
* Embed Windows version information in `foton.exe`

## [0.1.2] - 2026-07-31

### Fixed

* Use `zip` release assets for `cargo binstall` on Windows
* Statically link the CRT in `aarch64-pc-windows-msvc` builds

## [0.1.1] - 2026-07-31

### Changed

* Distribute Windows release archives as `.zip` instead of `.tar.gz`

## [0.1.0] - 2026-07-12

* First release

<!-- next-url -->
[Unreleased]: https://github.com/gifnksm/foton/compare/v0.1.6...HEAD
[0.1.6]: https://github.com/gifnksm/foton/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/gifnksm/foton/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/gifnksm/foton/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/gifnksm/foton/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/gifnksm/foton/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/gifnksm/foton/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/gifnksm/foton/commits/v0.1.0
