# Jellyfin PostgreSQL database plugin

This plugin lets Jellyfin store its database in PostgreSQL instead of SQLite.
It works with the normal Jellyfin server. You do not need a patched or custom
build of Jellyfin.

The plugin is strict on purpose. It supports one exact version of Jellyfin and
one exact version of PostgreSQL. It checks a lot of things at startup, and it
refuses to start if anything looks wrong. This keeps your data safe, but it also
means you need to follow the setup steps closely.

## Read this first

There are a few limits you should know about before you install the plugin.

- **Full-system restore does not work.** Jellyfin's own restore feature is
  turned off while this plugin is in use. That applies to the dashboard, the
  API, scheduled tasks, and the `--restore-archive` startup option. You can
  still create Jellyfin backups, but you cannot restore them with this plugin.
  You need your own PostgreSQL backup plan.
- **Your existing data does not move over.** Switching an existing server to
  this plugin does not copy your SQLite data into PostgreSQL. You start with an
  empty database. There is no supported way to convert one to the other.
- **Keep the plugin enabled.** The plugin has two parts. One part is the
  database provider. The other part is a small guard that blocks restores. If
  you disable or remove the plugin in the dashboard, the guard goes away, and
  Jellyfin will refuse to start.
- **Only the listed versions are supported.** A newer Jellyfin version may need
  a new plugin release. Do not edit the plugin files to make it load on a
  version it does not support.

## Supported versions

| Component | Version |
| --- | --- |
| Plugin | `0.1.6.0` |
| Jellyfin | `12.4.0` (database ABI `12.4.0.0`) |
| PostgreSQL | `16.6` |
| Platform | Linux x64 with .NET 10 |

Older plugin versions match older Jellyfin versions. Plugin `0.1.5.0` is for
Jellyfin 12.3, and plugin `0.1.4.0` is for Jellyfin 12.2.

The plugin checks the Jellyfin version when it starts. It does not check the
PostgreSQL version. Other PostgreSQL versions might work, but they have not been
tested and are not supported.

## Ways to install

There are three ways to get the plugin onto a server.

1. **Use the LinuxServer image.** This is a Docker image based on the
   LinuxServer.io Jellyfin image, with the plugin already installed. See the
   [LinuxServer image guide](docker/linuxserver/README.md).
2. **Use the Kubernetes seed image.** This is a small init container. It copies
   the plugin into your config volume before a normal LinuxServer Jellyfin
   container starts. See the [Kubernetes guide](docker/kubernetes/README.md).
3. **Install the ZIP by hand.** Download the plugin ZIP and its `.sha256` file
   from the
   [GitHub releases page](https://github.com/ramielrowe/jellyfin-plugin-database-npgsql/releases).
   You can also build the ZIP yourself. The steps are in
   [Building from source](#building-from-source) below.

Neither image is made or supported by LinuxServer.io or by the Jellyfin team.

## Setting up a server

The [operator guide](docs/operator-guide.md) has the full, tested steps. It
includes the SQL to run, the install script, and the complete config file. This
section gives you the big picture.

### 1. Create the database

Create an empty PostgreSQL database that uses UTF8. Create a login role that
owns it. That role needs to be able to connect to the database and create
tables in its `public` schema. It does not need to be a superuser. Give Jellyfin
its own database, and do not put other apps' tables in it.

### 2. Store the password safely

The best option is a PostgreSQL passfile. This is a small text file that holds
the password. Only the Jellyfin user should be able to read it. On Linux, set
its mode to `0600`. The plugin checks this and will not start if the file is
readable by other users.

If you run on Kubernetes, secret files are often readable by a group. The
[Kubernetes guide](docker/kubernetes/README.md#postgresql-passfile-secret)
explains a setting that allows this safely.

Do not set PostgreSQL environment variables like `PGUSER` or `PGPASSWORD` for
the Jellyfin process. The plugin wants all of its settings to come from one
place, so it refuses to start if it sees them. The operator guide has the full
list.

### 3. Install the plugin files

Stop Jellyfin first. Then put the plugin in a folder inside Jellyfin's plugin
directory. The folder name must be exactly:

```text
Npgsql Database_0.1.6.0
```

The plugin checks this name. Jellyfin picks plugins by the start of the folder
name, so an exact name stops an old or stray folder from being loaded by
mistake.

Check the ZIP's checksum before you extract it. Extract it into a new temporary
folder, then rename that folder into place in one step. Never copy new files
over a folder that Jellyfin is already using. The operator guide has a script
that does all of this for you.

### 4. Point Jellyfin at PostgreSQL

Jellyfin reads its database settings from `database.xml` in its config
directory. This is the only place the plugin reads settings from. Here is a
small example:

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

The `PluginName` must match the folder name from step 3. The connection string
must name the host, the database, and the user. Use `SSL Mode=VerifyFull` when
the database is on another machine.

Some connection settings are not allowed. These include settings that could
log secrets, and the `Options` setting. The plugin will tell you which setting
it did not accept. It never prints the password or file paths in its error
messages or logs.

### 5. Start Jellyfin

Start Jellyfin once everything is in place. On the first start, the plugin runs
its checks and then creates the tables. Look at the log to confirm it connected
to the right host and database.

## Upgrading

To move from Jellyfin 12.3 to 12.4, stop Jellyfin. Install plugin `0.1.6.0` in
its own new folder. Change `PluginName` in `database.xml` to the new folder
name. Then upgrade Jellyfin and start it again. Neither the 12.3 nor the 12.4
release changes the database tables.

Keep a copy of the old plugin and your old `database.xml` outside the plugin
directory until the new version starts cleanly. Jellyfin may delete old plugin
folders on its own, so do not rely on the copy in the plugin directory.

If the new version will not start, and it has not changed the database yet, you
can go back. Move the new plugin folder out, put the old one back, set
`PluginName` back, and restart. Once a database upgrade has finished, you cannot
go back just by swapping the plugin files.

The [installation lifecycle guide](docs/installation-lifecycle.md) covers
upgrades, rollback, uninstalling, and recovering from missing files.

## Backups

When Jellyfin upgrades its database, the plugin takes a snapshot first. If the
upgrade fails, Jellyfin rolls back to that snapshot automatically. When the
upgrade succeeds, the snapshot is deleted. You cannot keep these snapshots or
use them as general backups.

Jellyfin's own backup feature still creates backup files. With this plugin,
treat them as an export only. They cannot be restored. For real disaster
recovery, back up PostgreSQL with your own tools and test your restore process.

## Building from source

You need the .NET 10 SDK. You do not need a copy of the Jellyfin source code.
Run these commands from the root of this repository:

```sh
dotnet restore Jellyfin.Plugin.Database.Npgsql.slnx --locked-mode
dotnet build Jellyfin.Plugin.Database.Npgsql.slnx --configuration Release --no-restore
dotnet test --solution Jellyfin.Plugin.Database.Npgsql.slnx --configuration Release --no-build
dotnet msbuild build/Package.proj -target:Package -property:Configuration=Release
```

The last command writes the plugin ZIP and its checksum file to the `artifacts`
folder. The ZIP holds exactly seven files. The normal tests do not need Docker,
PostgreSQL, or a network connection.

If you want to contribute, read [AGENTS.md](AGENTS.md) and the
[release process](docs/release-process.md). They cover the full set of checks
and how a new Jellyfin version gets qualified.

## More documentation

- [Operator guide](docs/operator-guide.md): the full setup steps.
- [Installation lifecycle](docs/installation-lifecycle.md): upgrades,
  rollback, and recovery.
- [Full-system restore](docs/full-system-restore.md): why restore is turned
  off.
- [Migration backups](docs/migration-backups.md): how the upgrade snapshots
  work.
- [Migrations](docs/migrations.md): how the database schema is managed.
- [Model compatibility](docs/model-compatibility.md): how the plugin matches
  Jellyfin's data model.
- [Persistence parity](docs/persistence-parity.md): how PostgreSQL results
  compare with SQLite.
- [Stock lifecycle](docs/stock-lifecycle.md): the tested upgrade and restart
  cases.
- [Test infrastructure](docs/test-infrastructure.md): running tests against a
  real database and server.
- [Release process](docs/release-process.md): release checks and past test
  results.
- [Feasibility report](docs/feasibility-report.md): the original proof that
  this approach works.

## License

This project is licensed under the GNU General Public License, version 3. See
[LICENSE](LICENSE). Notices for bundled third-party code are in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
