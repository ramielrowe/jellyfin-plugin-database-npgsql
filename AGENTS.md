# Agent guide

This file is for coding agents and contributors working in this repository.
`README.md` is written for people who install and run the plugin. Keep it in
plain English and put implementation detail, invariants, and workflow rules here
or in `docs/` instead.

## What this repository is

A standalone Npgsql-backed `IJellyfinDatabaseProvider` that loads into an
unmodified Jellyfin server through the vanilla `PLUGIN_PROVIDER` loader. The
repository must build, test, and package without a sibling or parent Jellyfin
checkout.

| Path | Contents |
| --- | --- |
| `src/Jellyfin.Plugin.Database.Npgsql` | The provider and the restore-guard plugin (one assembly) |
| `tests/…UnitTests` | Fast tests; no Docker, PostgreSQL, or network |
| `tests/…IntegrationTests` | Real PostgreSQL and pristine-host tests; opt-in via env vars |
| `tests/…TestInfrastructure`, `tests/…TestHarness` | PostgreSQL fixture, host staging, `hash-publish` helper, ownership-checked cleanup |
| `tests/fixtures/predecessor` | Frozen prior plugin lineage used for upgrade and rollback tests |
| `tests/black-box-smoke.sh`, `tests/scripts` | Packaged-ZIP smoke test; Python audit tests |
| `tools/…Migrations` | EF design-time project for the independent migration lineage |
| `tools/…Packaging` | Reproducible ZIP/PDB packager |
| `build/Package.proj`, `build/release-policy.json` | Package target and the machine-readable release contract |
| `scripts/` | `audit-build.sh`, `verify-migrations.sh`, `verify-release.sh`, dependency and vulnerability audits |
| `docker/linuxserver`, `docker/kubernetes` | Derivative LinuxServer image and Kubernetes init-container seed image |
| `docs/` | Design, operations, and qualification records (map below) |

## Invariants — do not break these

### Identity and compatibility

- The plugin GUID `8a6e4c5e-2185-45df-a30f-cc828529330b` is permanent. Never
  change it.
- The support matrix is exact: plugin `0.1.6.0`, Jellyfin database ABI
  `12.4.0.0` (vanilla Jellyfin `12.4.0.0`), PostgreSQL `16.6`, .NET 10, EF Core
  10.0.14, Npgsql 10.0.3. The project compiles against the published
  `Jellyfin.Database.Implementations` 12.4.0 contract.
- Runtime startup guards enforce the Jellyfin ABI, the finalized EF model, the
  host code-migration set, and the package artifacts. PostgreSQL 16.6 is the
  qualified target but is **not** enforced at startup.
- Never widen `targetAbi`, relax a guard, or bypass one because a newer host
  happens to start. Every Jellyfin release needs ABI and persisted-model audits,
  even if the ABI number is unchanged, and normally a new plugin release.

### Packaging

- Jellyfin, EF Core, and `Microsoft.Extensions.*` assemblies are host-owned
  compile contracts. They must never be packaged.
- The ZIP contains exactly these seven root-level files, as listed in
  `build/release-policy.json` and `build.yaml`:
  `Jellyfin.Plugin.Database.Npgsql.dll`, `Jellyfin.Plugin.Database.Npgsql.deps.json`,
  `Npgsql.EntityFrameworkCore.PostgreSQL.dll`, `Npgsql.dll`, `meta.json`,
  `LICENSE`, `THIRD-PARTY-NOTICES.md`.
- The portable PDB is a separate checksummed diagnostic artifact under
  `artifacts/symbols/`. It is never installed. The packager binds it to the DLL
  by the full CodeView debug identifier and rejects stale or unrelated PDBs.
- Output is reproducible: source and relocated builds must produce
  byte-identical ZIP and PDB files. Builds are isolated from any enclosing Git
  repository so moving the workspace does not change the binary.
- The packaged `meta.json` must stay `Active` (see below).

### Load model and the restore guard

- The provider assembly is loaded early, before ordinary plugin initialization.
  Its constructor and first configuration path may depend only on early host
  services. It deliberately loads the two adjacent Npgsql dependencies.
- Provider conventions and services are applied during late EF model
  finalization, after Jellyfin's shared configurations.
- The same assembly also contains a minimal `IPluginServiceRegistrator` that
  replaces only `IBackupService` with a fail-closed restore guard. Jellyfin may
  load a collectible copy of the assembly for this registration; the database
  provider itself runs only from the early default load context.
- Before opening PostgreSQL, the early provider proves this exact guard is the
  final `IBackupService` registration. If the ordinary plugin is disabled,
  deleted, malformed, absent, throws during registration, or its guard is
  replaced, startup stops before any database or restore access.
- Every full-system restore (dashboard, API, scheduled, startup) is rejected
  before Jellyfin can change Config, Data, Root, migration history, PostgreSQL,
  or create or fall back to SQLite. That includes PostgreSQL-origin,
  SQLite-origin, unknown, and corrupt archives, and archives that claim to have
  no database. `--restore-archive` is rejected even earlier, before Jellyfin's
  preliminary migration container can touch PostgreSQL. See
  `docs/full-system-restore.md`.
- Stock backup creation, listing, and manifest inspection are left unchanged.
- Provider migration snapshots are a separate internal format and remain
  supported. Before a pending migration the provider writes a streamed,
  rollback-capable snapshot under the Jellyfin data path, without external
  PostgreSQL clients or elevated privileges. Jellyfin restores it only on
  migration failure and deletes it on success. Unsupported populated layouts
  fail before mutation. See `docs/migration-backups.md`.
- The plugin validates the exact versioned directory name
  (`Npgsql Database_<version>`) because vanilla Jellyfin selects plugins by
  prefix search.

### Configuration and secrets

`database.xml` is the only configuration source. Keep these behaviors intact:

- Host, database, and username must be explicit. UTC and the `public` search
  path are forced. The fixed `Options=-c jit=off` startup parameter is injected
  on every connection and operator `Options` are rejected. JIT is off because
  compiling Jellyfin's large generated Continue Watching query blocked requests.
- `command-timeout` is case-insensitive and bounded 1–3600 s. Connection timeout
  is 1–120 s, cancellation timeout 1–30000 ms, minimum pool 0–200, maximum pool
  1–200.
- Rejected connection settings include anything that logs parameters, exposes
  secret server details, persists security info, preserves pooled session
  state, or supplies arbitrary server startup options.
- TLS certificate files are validated and loaded before Npgsql starts, and
  their paths are removed from the normalized connection string. Client
  certificates must be a PEM cert/key pair or PFX/PKCS#12; root certificates
  must be PEM or unencrypted PFX/PKCS#12.
- A configured passfile is preflighted, its path removed, and a password
  callback reopens it for each physical pool. This keeps Npgsql multi-host
  behavior: each child pool matches its own host, port, database, and user, not
  the parent's comma-separated host list.
- Passfile parsing matches Npgsql: lines are trimmed, escaped `:` and `\` are
  decoded, first match wins, `*` is a wildcard in every field (including a null
  password). Max size is 1 MiB. An explicit password takes precedence over an
  otherwise unused passfile.
- Passfile reads use positional reads on the opened handle, stop at the first
  match, and clear every owned byte and char buffer. The password still has to
  cross Npgsql's managed `string` callback, which cannot be wiped.
- Unix permissions: passfiles and client private keys allow no group or other
  bits (`0600` or `0400`). The opt-in `passfile-permission-policy` value
  `owner-or-group-read` additionally allows group read on Linux when the opened
  file's GID is one of the process's effective or supplementary groups. It
  never relaxes PEM key or PFX rules. Checks use the opened handle, so symlinks
  are judged by their target and path swaps cannot bypass them.
  Certificate-only PEM files may be world-readable. Windows ACLs are not
  interpreted.
- Startup rejects these environment variables when present, even if empty:
  `PGUSER`, `PGPASSWORD`, `PGPASSFILE`, `PGSSLCERT`, `PGSSLKEY`,
  `PGSSLROOTCERT`, `PGCLIENTENCODING`, `PGTZ`, `PGOPTIONS`,
  `PGTARGETSESSIONATTRS`, `PGSSLNEGOTIATION`, `PGGSSENCMODE`, `PGREQUIREAUTH`,
  `PGAPPNAME`. Npgsql 10.0.3 does not read `PGHOST`, `PGPORT`, `PGDATABASE`, or
  `PGSSLMODE`. It also rejects conventional password or TLS files in the home
  directory whenever Npgsql could load them.
- Configuration errors name only the setting, never its path or contents. Logs
  and the normalized connection string must never contain a password, passfile
  path, certificate path, or token.

## Commands

Run from the repository root, in this order. The locked restore feeds the
`--no-restore` steps, and the Release build feeds `--no-build`.

```sh
dotnet restore Jellyfin.Plugin.Database.Npgsql.slnx --locked-mode
dotnet format Jellyfin.Plugin.Database.Npgsql.slnx --verify-no-changes --no-restore
dotnet build Jellyfin.Plugin.Database.Npgsql.slnx --configuration Release --no-restore
dotnet test --solution Jellyfin.Plugin.Database.Npgsql.slnx \
  --configuration Release --no-build --max-parallel-test-modules 4
./scripts/verify-migrations.sh
dotnet msbuild build/Package.proj -target:Package -property:Configuration=Release
./scripts/audit-build.sh
```

- Default test runs never contact Docker, PostgreSQL, or the network. Real
  infrastructure is opt-in through `JELLYFIN_NPGSQL_TEST_*` variables; see
  `docs/test-infrastructure.md` and `docs/release-process.md`.
- `verify-migrations.sh` fails on pending EF model changes and writes the
  idempotent script to `.artifacts/migrations`.
- `audit-build.sh` rejects host-owned runtime assemblies, any ZIP entry outside
  the allowlist, and external project references after MSBuild resolution. It
  includes a negative control that injects a bad reference and proves the guard
  fires.
- `scripts/audit-vulnerabilities.py` validates NuGet's report schema,
  parameters, source, and exact project set before accepting "no findings".

### Full qualification

Integration tests against a pinned PostgreSQL 16.6 container and pristine hosts:

```sh
export JELLYFIN_NPGSQL_TEST_USE_CONTAINER=true
export JELLYFIN_NPGSQL_TEST_REQUIRED=true
export JELLYFIN_NPGSQL_TEST_HOST_PUBLISH=/path/to/vanilla-jellyfin-12.4-publish
export JELLYFIN_NPGSQL_TEST_HOST_SHA256=...   # from TestHarness hash-publish
export JELLYFIN_NPGSQL_TEST_PREDECESSOR_HOST_PUBLISH=/path/to/vanilla-jellyfin-12.2-publish
export JELLYFIN_NPGSQL_TEST_PREDECESSOR_HOST_SHA256=...
dotnet test --project tests/Jellyfin.Plugin.Database.Npgsql.IntegrationTests/Jellyfin.Plugin.Database.Npgsql.IntegrationTests.csproj \
  --configuration Release --no-build --max-parallel-test-modules 4
```

Release verification with the black-box phase:

```sh
RUN_BLACK_BOX=true \
JELLYFIN_HOST_PUBLISH=/path/to/vanilla-jellyfin-12.4-publish \
JELLYFIN_HOST_SHA256=... \
./scripts/verify-release.sh
```

`verify-release.sh` copies tracked source to a marker-owned direct child of the
system temp directory, blocks discovery of any enclosing Git checkout, disables
persistent .NET/MSBuild build servers and node reuse, checks relocated `obj`
metadata for source-path leaks, and compares ZIP and PDB bytes with the source
build. With `RUN_BLACK_BOX=true` it rejects repository inputs and requires a
prebuilt publish plus its SHA-256 before any build work. It stages that publish
with Linux descriptor-relative, no-follow operations.

`tests/black-box-smoke.sh` still accepts a legacy `JELLYFIN_HOST_REPOSITORY`
input for local development. The release verifier does not.

## Publishing a release

Publishing a GitHub release tagged `v<version>` starts three workflows:

- `release-assets.yml` checks out the tag, runs `verify-release.sh`, and
  attaches the ZIP, the PDB, and both `.sha256` files to the release. It also
  adds build-provenance attestations. Asset names come from
  `build/release-policy.json`. It refuses to replace an existing asset unless
  the bytes are identical, so reruns are safe. To add assets to an existing
  release, run it by hand with `workflow_dispatch` and the tag name.
- `linuxserver-image.yml` and `kubernetes-seed-image.yml` publish the two
  container images to GHCR.

Each workflow fails if the tag does not match the version in
`build/release-policy.json`.

## Workflow rules

- Do not publish, push, tag, create a release, catalog entry, issue, or pull
  request as part of local qualification unless the user asks.
- Cleanup of test and relocation directories is done by the ownership-checking
  C# harness. Do not replace it with ad-hoc recursive shell deletion.
- The development machine runs Ubuntu 26.04 with its default uutils coreutils;
  CI runs Ubuntu 24.04 with GNU coreutils. Keep scripts portable across both
  rather than asking for a coreutils swap.
- Validate local Markdown links and documented configuration snippets when
  changing docs.

### Qualifying a new Jellyfin release

Use `git show --stat 7230539` (the 12.4 qualification) as a checklist. A
qualification typically touches:

- Version and ABI: `meta.json`, `build.yaml`, `build/release-policy.json`,
  `Directory.Build.props`, `Directory.Packages.props`, `PluginMetadata.cs`.
- Toolchain: `.github/actions/setup-dotnet-sdk/action.yml` (SDK pin),
  `.config/dotnet-tools.json` (`dotnet-ef`), `packages.lock.json` files.
- Pinned Jellyfin host commits in `.github/workflows/ci.yml`, and the version
  pins in both container workflows.
- The finalized-model fingerprint in `NpgsqlFinalizedModelContract.cs` and the
  audit in `docs/model-compatibility.md`.
- Test fixtures: `tests/fixtures/database.xml`,
  `tests/fixtures/predecessor/fixture-manifest.json`, and tests that pin
  versions.
- Docker: both Dockerfiles, `deployment.yaml`, smoke tests, and both
  `docker/*/README.md` files. The image workflows `grep` those READMEs for the
  plugin version, target ABI, image name, and (Kubernetes) the
  ``pre-owned by `1000:1000` `` phrase, so keep those strings exact.
- Docs: every doc that names the version, plus a new dated qualification
  record in `docs/release-process.md`.
- `README.md`: the version table, the `PluginName` example, and the upgrade
  note.

## Documentation map

| Doc | Covers |
| --- | --- |
| `docs/operator-guide.md` | Provisioning, credentials, install script, configuration, maintenance |
| `docs/installation-lifecycle.md` | Directory protocol, upgrade, rollback, disable, uninstall, recovery |
| `docs/full-system-restore.md` | Restore-guard boundary |
| `docs/migration-backups.md` | Provider migration snapshot format and transactional restore |
| `docs/migrations.md` | Independent migration lineage, design-time workflow, hand-authored SQL |
| `docs/model-compatibility.md` | Late-model transforms, chunk-interned text keys, query contract, model audits |
| `docs/persistence-parity.md` | SQLite differential matrix and intentional differences |
| `docs/stock-lifecycle.md` | Predecessor package and fresh/upgrade/restart/failure matrix |
| `docs/test-infrastructure.md` | PostgreSQL fixture, host fixture, env vars, containment |
| `docs/release-process.md` | Qualification gates, evidence contract, per-release records |
| `docs/feasibility-report.md` | Original 12.2 feasibility proof |
