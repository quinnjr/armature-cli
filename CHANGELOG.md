# Changelog — `armature-cli`

All notable changes to this crate will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this crate adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Earlier changes are recorded in the workspace [`CHANGELOG.md`](../CHANGELOG.md).

## [Unreleased]

### Changed

- `armature dev`: updated `notify` to 9 and `notify-debouncer-mini` to 0.8. When the file watcher backend reports missed events, the server now rebuilds instead of waiting for the next change.

## [0.10.1] - 2026-12-04

### Fixed

- Generated projects and the REPL now depend on the current releases: `armature-framework` 0.10 (was 0.8), `armature-core` 0.14 (was 0.11, which mismatched the framework and pulled two copies of core into a new project), and, for the opt-in extras, `armature-websocket` 0.6, `armature-storage` 0.5, `armature-mail` 0.4 and `armature-cron` 0.8 (was 0.5, 0.1, 0.1 and 0.5).

## [0.10.0] - 2026-12-04

### Changed

- Requires `armature-app` 0.8, `armature-core` 0.14.
- **Breaking:** newly generated code uses `time` instead of `chrono`, since `chrono` is unmaintained ([RUSTSEC-2026-0543](https://rustsec.org/advisories/RUSTSEC-2026-0543.html)). Existing projects are not touched. The changes:
  - `armature new` adds `time = { version = "0.3", features = ["serde", "formatting", "parsing"] }` to the generated `Cargo.toml`, and the `sqlx` line for `--database postgres|mysql|sqlite` now enables sqlx's `time` feature.
  - `generate entity` emits `time::OffsetDateTime` timestamps with `#[serde(with = "time::serde::rfc3339")]`. The SeaORM model uses `TimeDateTimeWithTimeZone`, so it needs sea-orm's `with-time` feature (was `DateTimeUtc`, which needs `with-chrono`); the Diesel variant needs diesel's `time` feature. The command prints the dependency lines it needs.
  - `generate repository` emits `time::OffsetDateTime` timestamps the same way.
  - `generate graphql`, `exception-filter` and `health` format the current time with `time` (RFC 3339, UTC with `Z`, e.g. `2026-01-02T03:04:05.123Z`; chrono wrote `+00:00` with 0/3/6/9 fraction digits).
  - The Prax templates (`entity --orm prax`, `prax-*`) still use chrono, because Prax's own code generator emits `chrono` types.
- Replaced the `chrono` dependency with `time` 0.3, since `chrono` is unmaintained ([RUSTSEC-2026-0543](https://rustsec.org/advisories/RUSTSEC-2026-0543.html)). Output is unchanged: `generate … --migration` still names directories `YYYY-MM-DD-HHMMSS_create_<table>` (UTC), and `armature mock` still emits `date-time` values as `2026-01-02T03:04:05.123+00:00` and `date` values as `2026-01-02`.
- Raised the MSRV to Rust 1.100 (`rust-version = "1.100"`); the CI MSRV job now checks on 1.100.0.

### Removed

- Dropped unused dependencies: `dirs`, `include_dir`, `open`, `owo-colors`, `reqwest`.

## [0.9.0] - 2026-10-29

### Changed

- Requires `armature-core` 0.12 (was `0.11`).
- Requires `armature-app` 0.7 (was `0.6`).

## [0.8.0] - 2026-10-17

### Security

- **Breaking (generated code):** every `armature generate guard` template now authorizes only from the verified `armature_auth::UserContext` attached by `JwtAuthMiddleware` and fails closed (401 without it). The permission/role guards no longer trust the client-controlled `x-user-permissions` / `x-user-role` headers, and the generic/auth guards no longer accept a bare `Authorization` header. Generated projects need the `auth` feature on `armature`.
- The API-key guard template has no `Default`, rejects keys shorter than 32 bytes and compares in constant time; migrate with `#[guard(XGuard::from_env().expect(..))]`.
- The rate-limit guard template keys on `HttpRequest::client_address` (socket peer unless proxies are explicitly trusted) instead of the spoofable `X-Forwarded-For`, and bounds its client table.
- Generated Dockerfile uses `rust:1.99.1-slim-trixie` / `debian:trixie-slim` (was EOL `rust:1.75`), builds `--locked`, drops OpenSSL, runs as numeric UID 10001 and explains digest pinning. The Lambda/Cloud Run Dockerfiles mirror the digest-pinned canonical `templates/`: cargo-lambda 1.9.2 with a hardcoded SHA-256 (no skip path) and a pinned cargo-chef.
- Generated GitHub Actions workflow pins every action to a commit SHA, sets top-level `permissions: contents: read`, checks out with `persist-credentials: false`, grants `packages: write` only to the image job and tags images with the commit SHA instead of `latest`.
- Generated docker-compose files ship no passwords (`${VAR:?}` from `.env`), password-protect Redis and publish ports on 127.0.0.1 only; `.env.example` no longer suggests a placeholder `JWT_SECRET`. The Cloud Run service manifest deploys by digest; the SAM template flags that its API is public.
- External `armature <name>` subcommands are no longer looked up in empty or relative `PATH` entries or the current directory, so a binary checked into an untrusted repository cannot be run by accident.
- Install hints use `cargo install ... --locked`.
- **Breaking (generated code):** `armature generate websocket` was rewritten against the `armature-websocket` API (it previously emitted a non-existent `WebSocket` type and a stub HTTP route). The generated module builds its server with an Origin allowlist and a handshake authorizer that requires `Authorization: Bearer <token>` and a caller-supplied `verify` function returning the connection's `Principal`; handlers receive that `Principal`. The `websockets`/`realtime` project feature now adds `armature-websocket` to the generated `Cargo.toml`.

### Changed

- Replaced the deprecated `serde_yaml` (unmaintained `unsafe-libyaml`) with `serde_norway`.
- Generated projects depend on `armature-framework` 0.7 and `armature-core` 0.10 (were 0.2 / 0.4), so the templates compile against the APIs they use.

## [0.7.0] - 2026-09-15

### Changed

- **Breaking:** requires `armature-app` 0.5 (was `0.4`); its types appear in this crate's API, so the requirement change is breaking here and the minor moves. Part of the `armature-core` 0.10 release train.
- **Breaking:** requires `armature-core` 0.10 (was `0.9`); its types appear in this crate's API, so the requirement change is breaking here and the minor moves. Part of the `armature-core` 0.10 release train.

### Security

- Require `webbrowser` 1.2.4 or later, which fixes RUSTSEC-2026-0257 (browser argument injection through the Unix `BROWSER` variable).

## [0.6.0] - 2026-08-05

### Changed

- **Requires `armature-core` 0.9 (breaking).** The requirement moved `0.8` →
  `0.9`. `armature-core 0.9.0` itself moves `armature-h1` across a breaking
  0.x boundary; because `armature-core` types appear in this crate's own
  public API, the requirement change is breaking here too and the minor moves
  with it. Under Cargo's 0.x caret rules the 0.8 and 0.9 types are distinct
  and do not unify, so a consumer holding an `armature-core 0.8` type cannot
  pass it to this crate. Part of the `armature-core 0.9.0` release train; see
  `armature-core`'s CHANGELOG for the publish order.
- Requires `armature-app` 0.4 (was `0.3`); it moved its minor in the same train for the same reason.

## [0.5.1] - 2026-08-04

### Fixed

- Requirements on sibling armature crates name a minor instead of `0`. Under
  Cargo's 0.x rules `version = "0"` matches any release ever made, and edition
  2024 selects the MSRV-aware resolver, so a consumer declaring an older
  `rust-version` was handed the oldest version satisfying it — resolving
  `armature-core = "0"` on Rust 1.89 produced `armature-core 0.2.3` while an
  explicit `armature-core = "0.8"` elsewhere in the same graph pulled 0.8.2.
  Two copies of core, and a build failing on symbols the older one lacks. Each
  0.x minor in this family is a breaking change, so the requirement now names
  one. No API change.
