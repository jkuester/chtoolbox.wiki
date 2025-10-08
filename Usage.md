This documentation highlights some example workflows that can be achieved using CHToolbox. Check the help documentation included with your CHToolbox installation for the most complete and up-to-date information regarding the various commands/features of CHToolbox.

```shell
chtx --help
```

You can also get more detailed help information for each of the various sub-commands:

```shell
chtx db ls --help
```

## Specifying the target CHT instance

Most CHToolbox commands are targeting a particular CHT instance. The instance URL (including the admin username:password) must be specified when running these commands.

You can use the `--url` flag to specify the URL for a particular command:

```shell
 chtx --url https://medic:password@192-168-1-34.local-ip.medicmobile.org:37691
```

If no `--url` flag is provided, CHToolbox will try to use the value of the `COUCH_URL` environment variable.

## Manage CHT instance

### Local usage

_Requires Docker and Docker Compose_

The `chtx instance` commands can be used to deploy and maintain local CHT instances (similar to the [docker-helper script](https://docs.communityhealthtoolkit.org/hosting/4.x/app-developer/#cht-docker-helper-for-4x)).

Both CHToolbox and the docker-helper script use the official docker compose configuration to deploy a local CHT instance complete with valid SSL certs from [local-ip.medicmobile.org](https://local-ip.medicmobile.org/). The differences between the two scripts include:

- Running `chtx instance` commands can be done from a terminal in any directory since you do not have to reference a .env file.
- Completely destroying an instance deployed with `chtx instance` is more convenient since you do not need `sudo` to remove the locally mapped volume data. All the data for the CHT instance is stored in a named volume. So, Docker can completely remove the data without any need for additional cleanup of data in the filesystem.
- When creating a CHT instance with CHToolbox, you can choose to map all of the data and config to a local directory. This includes the complete Docker Compose configuration so that the instance can be maintained/manipulated directly (without using CHToolbox) if needed.

Check for any existing instances deployed with CHToolbox:

```shell
chtx instance ls
```

When a new local CHT instance is created, it is configured with valid SSL certs from `local-ip.medicmobile.org`. The `chtx instance set-ssl` command can be used to set different SSL certificates.

Deploy a new instance named `my_first_instance`:

_(when no version number is provided, the latest build of the `master` branch will be used. This may contain unreleased functionality.)_

```shell
chtx instance create my_first_instance
```

Additional CHT instances can be run at the same time by re-running the `create` command with different project names.

_(Use the `-v` flag to specify a particular CHT version to deploy)_

```shell
chtx instance create -v 4.14.0 my_second_instance
```

Once the instance has started, the username/password will be printed to the console along with the `local-ip` URL. At this point you can access the CHT app via your browser and use cht-conf to deploy your custom configuration to the instance.

The CHT instance will continue running. If you restart your host machine the CHT instance will automatically restart. 

When not using the CHT instance, you can stop it (without losing any data):

```shell
chtx instance stop my_second_instance
```

Finally, once you are done with your instance, you can totally remove it (including all the data):

```shell
chtx instance rm my_first_instance my_second_instance
```

### Upgrading a CHT instance

CHToolbox can also upgrade any CHT instance directly from the command line. The command will trigger the upgrade via REST calls to the CHT api server (the same calls made when an upgrade is triggered via the Admin app).

_(The `--stage` and `--complete` flags can be used if you do not want to immediately deploy the upgrade.)_

```shell
chtx upgrade -f 4.15.0
```

## Monitor a CHT instance

### Active tasks

You can display the active tasks running on an instance's Couch database: 

_(Use the `-f` flag to "follow" the active tasks and continue displaying changes in the terminal.)_

```shell
chtx active-tasks -f
```

### Storage metrics

CHToolbox can collect a large amount of low-level metrics (currently focused on storage consumption) as CSV data. This can be useful for bench-marking various performance sensitive operations when doing testing/development. Consider using [cht-watchdog](https://github.com/medic/cht-watchdog) for more long-term monitoring and alerting. 

```shell
chtx monitor
```

## Manage Couch databases

List all the current Couch databases for a given CHT instance:

```shell
chtx db ls
```

Create a new database:

```shell
chtx db create test1
```

Remove a database:

```shell
chtx db rm test1
```

Compact a database (but not its views):

```shell
chtx db compact test1
```

Compact a database and its views:

```shell
chtx db compact --all test1
```

Compact all databases (and views):

```shell
chtx db compact --all
```

## Manage documents

### Generate

Generate documents using [test-data-generator](https://github.com/medic/test-data-generator) scripts:

```shell
chtx doc generate <designScriptPath>
```

### Replicate

Replicate documents from one Couch database to another: 

_(Set the `-f` flag to display real-time progress of the replication.)_

```shell
chtx doc replicate -f medic test1
```

Replication works between databases on the same Couch instance and also with remote Couch instances. To replicate to/from a remote Couch instance, provide the complete URL (including username/password) to the database instead of just the database name:

```shell
chtx doc replicate medic https://medic:password@192-168-1-80.local-ip.medicmobile.org:38593/medic
```

#### Design docs

By default, design documents are not replicated. Set `--all` to also replicate design documents.

#### Replicate by contact type

The replication can also be filtered so only contact docs with the specified type(s) are replicated. This is done by setting the `--contact` (`-c`) option with the desired contact type id. The `--contact` option can be set multiple times to replicate more than one type of contact:

```shell
chtx doc replicate -c person -c clinic medic test1
```

### Purge

CHToolbox can also purge documents from a database. This operation is inefficient with large numbers of docs. When possible, simply delete and recreate the database. The results of a purge operation will NOT be replicated to client dbs, so any currently logged in users should be logged out and have their cache cleared to force a re-sync after purging.

(Note that some of the features around filtering which docs to purge rely on Couch views that are only present in the `medic` database.)

Purging all docs (including design docs):

```shell
chtx doc purge --all
```

Purging contacts of a specific type:

```shell
chtx doc purge --contacts health_center medic
```

Purging just report docs (the contact hierarchy is left intact):

_(You can also include the `--since` and/or `--before` options to further scope which reports should be purged.)_

```shell
chtx doc purge --reports medic
```

## Debug logging

For many commands, including the `--log-level debug` flag will result in additional logs being printed to the console. This can be helpful when troubleshooting.

## Integrating with other workflows

### Getting authenticated URL for local instance

When working with locally deployed CHT instances, it is common to use [cht-conf](https://github.com/medic/cht-conf) to push config changes. You must specify the authenticated CHT URL in each cht-conf command. The `chtx instance ls` command helps make this easier by actually returning the authenticated URL when you specify your target instance name:

```shell
chtx instance ls test1
# Prints
https://medic:password@192-168-1-34.local-ip.medicmobile.org:42077
```

This can then be embedded in your cht-conf command using standard command substitution:

```shell
cht --url $(chtx instance ls test1) upload-app-settings
```