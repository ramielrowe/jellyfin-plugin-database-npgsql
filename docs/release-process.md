# Contributor release and qualification guide

Run release qualification from the standalone plugin root. The repository must
not depend on a sibling Jellyfin checkout, and the release verifier proves that
by copying the tracked source into an isolated directory outside the checkout.

## Compatibility policy

The `0.1.5.0` release is pinned to the exact Jellyfin database ABI `12.3.0.0`,
the audited vanilla Jellyfin `12.3.0.0` host and its 49 code migrations, EF Core
10.0.12, Npgsql/EF provider 10.0.3, .NET 10, and PostgreSQL 16.6. PostgreSQL 16.6
is the exact qualified server and the only version in the support matrix; the
runtime startup guards verify the Jellyfin ABI, model, and package artifacts,
not the PostgreSQL server version. A new Jellyfin release requires both ABI and
persisted-model audits even when the public ABI number does not change. Review
the final relational model, host code-migration set, query semantics, generated
SQL, and real lifecycle before changing the supported matrix. Never widen
`targetAbi` or bypass runtime guards merely because a newer host starts.

The provider is loaded by Jellyfin before ordinary plugins. Its constructor and
first configuration path therefore use only early host contracts and load the
two adjacent Npgsql runtime dependencies deliberately. The plugin applies
provider-specific conventions and services during late EF model finalization,
after Jellyfin's shared configurations. The same assembly is discovered later
as an active ordinary plugin solely to register the full-system restore guard;
the early provider proves that exact guard registration before database access.

## Fast local gates

Run these commands in the listed order. The first command supplies the locked
restore required by the following `--no-restore` commands, and the Release build
supplies the outputs required by the `--no-build` test command.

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

`verify-migrations.sh` checks for pending EF model changes and regenerates the
idempotent migration script under ignored `.artifacts/migrations`. Review every
new migration, snapshot diff, hand-authored SQL boundary, generated script, and
real PostgreSQL catalog. The upstream model and code-migration audits are also
runtime guards, not documentation-only checks. The checked-in predecessor
fixture supplies the prior plugin lineage for upgrade, restart, failure, and
package rollback tests.

## Real PostgreSQL and pristine-host qualification

Build the helper, hash an independently produced untouched Jellyfin 12.3
publish, and pin that exact input:

```sh
dotnet build tests/Jellyfin.Plugin.Database.Npgsql.TestHarness/Jellyfin.Plugin.Database.Npgsql.TestHarness.csproj \
  --configuration Release --no-restore
dotnet tests/Jellyfin.Plugin.Database.Npgsql.TestHarness/bin/Release/net10.0/Jellyfin.Plugin.Database.Npgsql.TestHarness.dll \
  hash-publish /path/to/vanilla-jellyfin-12.3-publish
```

Independently publish and hash the original Jellyfin 12.2 host with the same
helper for the immutable predecessor. Then run the complete integration project against the immutable PostgreSQL 16.6
container and the exact host. The test runner uses four module workers; the
suite and fixture add their own concurrent process/database cases.

```sh
export JELLYFIN_NPGSQL_TEST_USE_CONTAINER=true
export JELLYFIN_NPGSQL_TEST_REQUIRED=true
export JELLYFIN_NPGSQL_TEST_HOST_PUBLISH=/path/to/vanilla-jellyfin-12.3-publish
export JELLYFIN_NPGSQL_TEST_HOST_SHA256=REPLACE_WITH_HASH_FROM_HELPER
export JELLYFIN_NPGSQL_TEST_PREDECESSOR_HOST_PUBLISH=/path/to/vanilla-jellyfin-12.2-publish
export JELLYFIN_NPGSQL_TEST_PREDECESSOR_HOST_SHA256=REPLACE_WITH_PREDECESSOR_HASH_FROM_HELPER
dotnet test --project tests/Jellyfin.Plugin.Database.Npgsql.IntegrationTests/Jellyfin.Plugin.Database.Npgsql.IntegrationTests.csproj \
  --configuration Release --no-build --max-parallel-test-modules 4
```

This covers migrations and drift, SQLite differential/query parity, late model
behavior, fresh/restart/predecessor upgrade/failure rollback, provider migration
backup, lifecycle recovery, stock-host API/media paths, restore rejection, and
test-infrastructure containment. PostgreSQL test containers are digest-pinned
and must report exact `server_version_num = 160006`.

## Relocated package qualification

The release gate performs source and relocated restore/build/test/package runs,
dependency and license inspection, NuGet vulnerability audit, negative controls,
path-leak checks, and byte-for-byte ZIP/PDB reproducibility. Its black-box phase
installs only the final ZIP into a staged copy of the exact pristine host:

```sh
export RUN_BLACK_BOX=true
export JELLYFIN_HOST_PUBLISH=/path/to/vanilla-jellyfin-12.3-publish
export JELLYFIN_HOST_SHA256=REPLACE_WITH_HASH_FROM_HELPER
./scripts/verify-release.sh
```

Do not supply a host repository to the release verifier. It accepts only a
prebuilt publish plus its digest, stages it through the marker-owned isolated
root, and proves the input is unchanged. Cleanup is performed by the ownership-
checking C# harness. Do not replace it with ad-hoc recursive shell deletion.

The package must be the canonical file
`artifacts/jellyfin-plugin-database-npgsql_0.1.5.0.zip` and contain exactly the
seven entries in `build/release-policy.json`. Its adjacent `.zip.sha256` is in
canonical SHA256SUMS form. The portable PDB and its own checksum live under
`artifacts/symbols/`; the package builder verifies that the PDB debug identifier
matches the release DLL, but the PDB is not installed. Source and relocated ZIP
bytes and PDB bytes must match exactly.

## Final evidence and repository checks

Record the following in the release bead or equivalent immutable release
record: commit, branch, upstream ancestry, SDK/runtime/OS, exact host digest,
PostgreSQL image digest and runtime version, test pass/skip counts, every gate
result, retained sanitized evidence path, ZIP/PDB paths and SHA-256 values, and
accepted limitations. Validate every local Markdown link and every documented
configuration snippet. Review `git status`, including ignored-artifact policy,
and prove the branch consists only of upstream master plus standalone-plugin
work. Do not publish, push, create a catalog entry, issue, or pull request as
part of local qualification.

Accepted limitations for `0.1.5.0` are exact Jellyfin 12.3/PostgreSQL 16.6 only;
no SQLite migration; no HA claim; no cross-server migration-backup portability;
no qualified operator database restore; and fail-closed dashboard, API,
scheduled, and startup full-system restore.


## Local 12.3 qualification record — 2026-10-25

Plugin `0.1.5.0` passed local qualification on Ubuntu 24.04, linux-x64, SDK
10.0.401 and runtime 10.0.12. Qualification ran on plugin `main` from base commit
`b34864c4705276750c7821d60c251fe4089ea5ad`. The sibling Jellyfin checkout was
left unchanged; both host inputs were independently published from Git archives
of the pinned upstream tags.

| Input | Pinned identity |
| --- | --- |
| Jellyfin 12.3 | `06de749d435e2d0be0c5119a41f2300fdd7143e5` |
| 12.3 publish SHA-256 | `44a15eda3755a1da07d1b2829bb68655afbc8896f7119e63b239acb19b394eef` |
| Predecessor Jellyfin 12.2 | `ca0f16eb7c195f720a1493ed469a27c4657db0c6` |
| 12.2 publish SHA-256 | `1545a16ae1712729caa1b77d6588b42086fddf32f3218770fea07c743ea90057` |
| PostgreSQL | `16.6`, runtime `server_version_num = 160006` |
| PostgreSQL manifest SHA-256 | `557fea37a744d5f4c8faab304b0a90858b53ab119735a88c131fd19dab802f36` |
| LinuxServer base | `12.3ubu2604-ls56`, manifest `sha256:4212ca390fbc6bd5002048d2d2ce2b8a5b1ad278ec4cbabe6519869117404308` |

The Release build completed with zero warnings or errors. All 139 unit tests,
114 integration tests, and seven Python audit tests passed. The fully configured
PostgreSQL/host integration run had zero skips and exercised the cross-host
upgrade, mismatched-provider rejection, matching-host rollback, restart, restore
guard, concurrency, migration backup, and query/persistence cases. The frozen
predecessor's source, DLL, ZIP, lock file, and migration lineage retained their
original hashes.

Formatting, Markdown links, workflow/deployment YAML, both container-workflow
validation scripts, and the migration snapshot check passed. EF reported no
pending model changes. The LinuxServer image passed startup, PostgreSQL
persistence, and restart; the Kubernetes seed passed the installer conflict
matrix and stock-host PostgreSQL restart. The canonical release verifier passed
its source and relocated audits, vulnerability checks, negative controls,
ZIP/PDB byte reproducibility, and packaged-host black-box smoke test. No known
vulnerable direct or transitive dependencies were reported.

| Artifact | SHA-256 |
| --- | --- |
| `artifacts/jellyfin-plugin-database-npgsql_0.1.5.0.zip` | `fe6b7df92ca178ea2174f32435dd49ee8b61a60868e24c329059d54fea2f3118` |
| `artifacts/symbols/Jellyfin.Plugin.Database.Npgsql.pdb` | `24cbc9f89e82169eb38b921421719dbac800b93d6e7b5250dd8090da250c0569` |

Retained local evidence is under `.artifacts/qualification-12.3/`, including
`evidence.json`, the final integration and release-verification logs, container
smoke logs, and both normalized model representations. The model audit is
explained in [model-compatibility.md](model-compatibility.md). This qualification
adds no PostgreSQL schema migration and retains the limitations listed above.
No release, registry image, catalog entry, or pull request was published.
