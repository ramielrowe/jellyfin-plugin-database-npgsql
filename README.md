# Jellyfin Npgsql database provider

This repository is the standalone development workspace for an Npgsql-backed
`IJellyfinDatabaseProvider` that loads into an unmodified Jellyfin server. The
release ZIP is intentionally self-contained except for Jellyfin's host-owned
database, Entity Framework Core, and Microsoft Extensions assemblies.

The permanent plugin GUID is `8a6e4c5e-2185-45df-a30f-cc828529330b`. Do not
change it between releases.

## Compatibility baseline

The supported production matrix is deliberately narrow: plugin `0.1.6.0`, exact
Jellyfin database ABI `12.4.0.0` (the vanilla Jellyfin `12.4.0.0` host), and
PostgreSQL `16.6`. The release project targets .NET 10, compiles against the
published `Jellyfin.Database.Implementations` 12.4.0 contract, and pins EF Core
10.0.14 and Npgsql 10.0.3. No other Jellyfin or PostgreSQL version is supported
by this release, even if it appears to start. The runtime startup guards enforce
the exact Jellyfin ABI, model, and package artifacts; PostgreSQL 16.6 is the
exact qualified server and support target, not a server version enforced at
startup. Do not bypass the Jellyfin or artifact guards. The evidence behind this
matrix is documented in
[`docs/release-process.md`](docs/release-process.md); the original 12.2 feasibility
proof remains in [`docs/feasibility-report.md`](docs/feasibility-report.md). Jellyfin and EF Core
assemblies are host-owned compile contracts; only the provider and Npgsql runtime
assemblies belong in the plugin package.

> **Full-system restore is not supported.** While this provider is selected,
> every dashboard, API, scheduled, and startup full-system restore request is
> rejected before Jellyfin can change Config, Data, Root, migration history,
> PostgreSQL, or create/fall back to SQLite. This includes PostgreSQL-origin,
> SQLite-origin, unknown, and corrupt archives. Provider migration snapshots
> used for automatic migration rollback remain supported; they are a separate
> internal format and workflow.

The provider assembly is loaded before Jellyfin's ordinary plugin
initialization. Its provider constructor consequently depends only on early
host services. The same assembly also contains a very small ordinary
`IPluginServiceRegistrator` which replaces only `IBackupService` with the
fail-closed restore guard. Before opening PostgreSQL, the early provider proves
that this exact guard is the final registration. If the ordinary plugin is
disabled, deleted, malformed, absent, throws during registration, or its guard
is replaced, startup stops before database or restore access.
The `--restore-archive` entry point is rejected even earlier, before Jellyfin's
preliminary migration container can change PostgreSQL.

## Installation and version selection

Extract one complete release ZIP into the exact versioned directory
`Npgsql Database_0.1.6.0`. In `database.xml`, select `PLUGIN_PROVIDER`, set
`PluginName` to that exact directory name, and set `PluginAssembly` to
`Jellyfin.Plugin.Database.Npgsql.dll`. The plugin validates the exact directory
because vanilla Jellyfin uses a prefix search; this prevents a leftover older or
similarly named folder from silently selecting an unintended binary.

For a 12.3-to-12.4 host upgrade, install plugin `0.1.6.0` and update Jellyfin
together while the service is stopped. Plugin `0.1.5.0` remains specific to
12.3, and `0.1.4.0` to 12.2; neither the 12.3 nor the 12.4 qualification adds a
PostgreSQL schema migration.

For upgrades or rollback, verify the checksum and exact seven-file allowlist,
extract into a fresh unique staging directory, and atomically rename the
complete package to its new versioned directory before changing `PluginName`
and restarting. Keep the prior package and configuration outside Jellyfin's
plugin root until the new version starts successfully; ordinary plugin
housekeeping may delete an older same-GUID directory. If startup reports a
missing dependency or unsupported database ABI before a schema migration
succeeds, move the newer package out of the plugin root, restore the complete
prior package and matching `PluginName` (or the prior Jellyfin version), and
restart. After a successful schema migration, package-only downgrade is
unsupported without separately qualified database recovery. Do not partially
overwrite a live version directory.

The complete operational procedure—including interrupted staging, package-only
downgrade limits, dashboard disable, uninstall, missing-file recovery, portable
symbols, and checksum verification—is in
[`docs/installation-lifecycle.md`](docs/installation-lifecycle.md).
The end-to-end database provisioning and operator runbook is in
[`docs/operator-guide.md`](docs/operator-guide.md).

Container deployment options are documented separately: the
[LinuxServer derivative image](docker/linuxserver/README.md) bundles the plugin
for Docker/Compose, while the
[Kubernetes seed image](docker/kubernetes/README.md) installs the exact package
into a shared config PVC from a locked-down init container before an unmodified
LinuxServer Jellyfin container starts.

The packaged `meta.json` must remain `Active`. `database.xml` selects the early
database provider, while active ordinary discovery installs the independent
restore guard. Do not disable the plugin entry: the early provider treats a
missing or disabled late registration as an unsafe partial installation and
refuses startup. Jellyfin may load a collectible copy of the same assembly for
service registration; the database provider itself still runs only from the
early default load context.

## Database configuration

`database.xml` is the only configuration source used by the provider. A minimal
configuration is:

```xml
<DatabaseConfigurationOptions>
  <DatabaseType>PLUGIN_PROVIDER</DatabaseType>
  <CustomProviderOptions>
    <PluginName>Npgsql Database_0.1.6.0</PluginName>
    <PluginAssembly>Jellyfin.Plugin.Database.Npgsql.dll</PluginAssembly>
    <ConnectionString>Host=db.example;Database=jellyfin;Username=jellyfin_runtime;Passfile=/run/secrets/jellyfin-pgpass;SSL Mode=VerifyFull;Root Certificate=/run/secrets/postgresql-root.crt</ConnectionString>
    <Options>
      <CustomDatabaseOption>
        <Key>command-timeout</Key>
        <Value>30</Value>
      </CustomDatabaseOption>
    </Options>
  </CustomProviderOptions>
  <LockingBehavior>NoLock</LockingBehavior>
</DatabaseConfigurationOptions>
```

The command timeout is case-insensitive and bounded from 1 to 3600 seconds.
Connection, cancellation, and pool sizes are also bounded. The provider requires
an explicit host, database, and username, forces UTC and the `public` search path,
disables PostgreSQL JIT for its connections, and rejects connection settings that
log parameters, include potentially secret server details, retain security
information, preserve pooled session state, or supply arbitrary server startup
options. Disabling JIT avoids request-blocking compilation overhead on Jellyfin's
large generated Continue Watching query; operators cannot override the fixed
`Options=-c jit=off` session policy through `database.xml`.
TLS certificate settings are validated and loaded before Npgsql startup, then
their paths are removed from the normalized connection string. A configured
passfile is preflighted, its path is removed, and a password callback safely
reopens it for each physical connection pool. This preserves Npgsql's multi-host
behavior: each child pool selects the first entry matching its own host, port,
database, and user instead of resolving against the parent's comma-separated
host list. Configuration failures identify only the setting—not its path or
contents. A passfile used for authentication must be readable, no larger than 1
MiB, and contain well-formed PostgreSQL password entries. As in Npgsql, lines
are trimmed, escaped colons and backslashes are decoded, first-match precedence
applies, and `*` is a wildcard in every field (including a null password).
An explicitly configured password takes precedence over an otherwise unused
passfile. Client certificates must be a PEM certificate/key pair or a
PFX/PKCS#12 file; root certificates must be PEM or an unencrypted PFX/PKCS#12
file.

Passfile processing uses positional reads on the opened file handle rather than
a buffered stream, stops at the first applicable entry, and clears every owned
byte and character buffer. The selected password must be returned through
Npgsql's managed `string` callback contract; .NET strings are immutable and
cannot be deterministically wiped after authentication. The passfile path
remains private callback state so it can be reopened, but neither the path nor
any credential is placed in the normalized connection string or provider
diagnostics.

On Unix, the default passfile policy and every client private-key policy require
no group or other permission bits; mode `0600` is recommended (`0400` is also
accepted). Linux deployments that cannot control the passfile owner, notably a
Kubernetes Secret projection, may explicitly set the custom option
`passfile-permission-policy` to `owner-or-group-read`. That policy additionally
accepts group read only when the opened file's GID is one of the Jellyfin
process's effective or supplementary groups; group write, group execute, and
every other permission remain forbidden. It does not relax PEM key or
PFX/PKCS#12 permissions. This is intentionally opt-in because it differs from
libpq's owner-only passfile convention and every member of the selected group
can read the credential. The check uses the opened file handle, so a symlink is
judged by the permissions and GID of the target actually read and a pathname
swap cannot substitute an unchecked file. Certificate-only PEM files may
remain world-readable. On Windows, Unix mode checks do not apply: the plugin
preloads the configured files and removes their paths, but it does not attempt
to interpret Windows ACL inheritance. Administrators must restrict each
passfile, client private key, and client PFX/PKCS#12 ACL to the Jellyfin service
identity and trusted administrators.

Npgsql 10.0.3 recognizes several PostgreSQL environment fallbacks. To keep
`database.xml` authoritative, startup rejects `PGUSER`, `PGPASSWORD`,
`PGPASSFILE`, `PGSSLCERT`, `PGSSLKEY`, `PGSSLROOTCERT`, `PGCLIENTENCODING`,
`PGTZ`, `PGOPTIONS`, `PGTARGETSESSIONATTRS`, `PGSSLNEGOTIATION`,
`PGGSSENCMODE`, `PGREQUIREAUTH`, and `PGAPPNAME` when they are present (even
when empty). This Npgsql release does not consume `PGHOST`, `PGPORT`,
`PGDATABASE`, or `PGSSLMODE`; explicit connection-string endpoint and TLS
settings remain authoritative. Startup also rejects conventional password or
TLS files in the home directory whenever Npgsql could otherwise load them.

Create the UTF8 database before starting Jellyfin. The configured login should
own the Jellyfin objects and needs `CONNECT` on that database plus `USAGE` and
`CREATE` on its `public` schema. It does not need superuser, `CREATEDB`, or
`CREATEROLE`. Do not share that schema with unrelated application objects.

Before vanilla Jellyfin runs a pending database migration, the provider creates
a managed, streamed, rollback-capable snapshot below the Jellyfin data path. It
does not invoke external PostgreSQL clients or require elevated database
privileges. Jellyfin uses that snapshot automatically only if the migration
fails and deletes it after success; operators cannot retain or replay it.
Unsupported populated layouts fail before mutation.

## Backup and restore policy

The provider supports its own migration backup, rollback, and cleanup protocol
documented in [`docs/migration-backups.md`](docs/migration-backups.md). That
protocol is invoked by Jellyfin migrations and is not a user-selectable
full-system restore.

Stock full-system backup creation, manifest inspection, and backup listing are
left unchanged. A database-inclusive full-system backup is therefore an export,
not a restorable recovery artifact for this provider. Every stock full-system
restore is disabled—even one claiming not to contain a database—because a
restart-time handoff cannot safely preserve and re-prove that distinction
without implementing a cross-resource restore engine. See
[`docs/full-system-restore.md`](docs/full-system-restore.md).

## Build and test

The following commands work from this directory without a sibling Jellyfin source
checkout:

```sh
dotnet restore Jellyfin.Plugin.Database.Npgsql.slnx --locked-mode
dotnet build Jellyfin.Plugin.Database.Npgsql.slnx --configuration Release --no-restore
dotnet test --project tests/Jellyfin.Plugin.Database.Npgsql.UnitTests/Jellyfin.Plugin.Database.Npgsql.UnitTests.csproj --configuration Release --no-build
dotnet test --project tests/Jellyfin.Plugin.Database.Npgsql.IntegrationTests/Jellyfin.Plugin.Database.Npgsql.IntegrationTests.csproj --configuration Release --no-build
dotnet msbuild build/Package.proj -target:Package -property:Configuration=Release
./scripts/audit-build.sh
./scripts/verify-migrations.sh
```

The package target writes a staged, allowlisted layout and reproducible ZIP,
portable PDB, and a SHA-256 sidecar for each beneath `artifacts/`. The package
tool binds the PDB to the provider DLL by matching the complete portable-PDB
debug identifier recorded in the DLL's CodeView entry; stale or unrelated PDBs
are rejected. The audit rejects
host-owned runtime assemblies, any ZIP entry
outside the seven-file allowlist, and external project
references in every solution project after MSBuild resolves them. The audit also
runs a negative control that injects a known external project reference and proves
the guard rejects it. The vulnerability audit validates NuGet's report schema,
required parameters and source, and exact release project set before accepting a
no-findings result. `scripts/verify-release.sh` copies the source to a marker-owned
direct child of the system temporary directory, blocks discovery of an enclosing
Git checkout, and uses only copied or newly built tools for restore, build, tests,
audits, hashing, and cleanup. It compares both ZIP and PDB bytes with the source
build. Builds are isolated from an enclosing Git repository so moving the
workspace does not change the release binary. `build.yaml` lists the
same seven package artifacts for the official Jellyfin plugin packager.
The verifier disables persistent .NET/MSBuild build servers and node reuse for
both phases, then checks relocated NuGet/MSBuild `obj` metadata before and after
the relocated build so a source-checkout path cannot be supplied by cached
build-server state.
`build/release-policy.json` is the machine-readable release identity, install
directory, output, vulnerability-audit scope, redistribution, and license
contract. The checksummed PDB is a separate diagnostic artifact and is not
installed in the plugin directory.

Reusable opt-in PostgreSQL and pristine-host infrastructure is documented in
[`docs/test-infrastructure.md`](docs/test-infrastructure.md). Default test runs
do not contact Docker, PostgreSQL, or the network. The real fixture supports an
explicit test-administrator connection or an immutable pinned container; the
host fixture accepts an integrity-checked vanilla Jellyfin publish or ZIP and
has no sibling/parent checkout dependency.

The audited late-model transformations, exact chunk-interned text-key design,
and the public query-compatibility contract are
recorded in [`docs/model-compatibility.md`](docs/model-compatibility.md).
The independent migration lineage, design-time workflow, hand-authored SQL
boundary, and pinned host migration audit are documented in
[`docs/migrations.md`](docs/migrations.md).
The SQLite differential matrix, repeated PostgreSQL runs, stock-server
API/media-scan proof, and intentional provider differences are documented in
[`docs/persistence-parity.md`](docs/persistence-parity.md).
The atomic backup format, validation boundaries, and transactional restore are
documented in [`docs/migration-backups.md`](docs/migration-backups.md).
The checked-in predecessor package and exact fresh-start, upgrade, restart, and
failure matrix are documented in
[`docs/stock-lifecycle.md`](docs/stock-lifecycle.md).
The final contributor qualification, release audits, relocation proof, and
evidence contract are documented in
[`docs/release-process.md`](docs/release-process.md).

The black-box smoke test exercises the packaged ZIP, early dependency/ABI
guards, restricted PostgreSQL role, and untouched vanilla startup path:

```sh
JELLYFIN_HOST_PUBLISH=/path/to/vanilla-jellyfin-publish \
JELLYFIN_HOST_SHA256=REPLACE_WITH_DOCUMENTED_PUBLISH_HASH \
./tests/black-box-smoke.sh
```

The standalone smoke script retains an explicit legacy repository input for
development compatibility. The release verifier does not: when
`RUN_BLACK_BOX=true`, it rejects repository inputs and requires the exact
`JELLYFIN_HOST_PUBLISH` plus its `JELLYFIN_HOST_SHA256` before doing any build
work. It stages that publish through Linux descriptor-relative, no-follow
filesystem operations before the relocated smoke test can consume it.
