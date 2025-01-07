Check the help documentation included with your CHToolbox installation for the most up-to-date information regarding the various commands/features of CHToolbox. This documentation here highlights some example workflows that can be achieved using these commands.

```shell
chtx --help
```

You can also get more detailed help information for each of the various sub-commands:

```shell
chtx db ls --help
```

## Managing local CHT instance(s)

_Requires Docker and Docker Compose_

The `chtx instance` commands can be used to deploy and maintain local CHT instances (similar to the [docker-helper script](https://docs.communityhealthtoolkit.org/hosting/4.x/app-developer/#cht-docker-helper-for-4x)).

Both CHToolbox and the docker-helper script use the official docker compose configuration to deploy a local CHT instance complete with "valid" SSL certs from [local-ip.medicmobile.org](https://local-ip.medicmobile.org/). The differences between the two scripts are minor and include:

- Running `chtx instance` commands can be done from a terminal in any directory since you do not have to reference a .env file. All you need is the name key for the instance (which can be discovered via the `chtx instance ls` command).
  - The flip-side, though, is that CHToolbox currently does not have any support for specifying the details of a CHT instance (e.g. via a .env file).
- Completely destroying an instance deployed with `chtx instance` is more convenient since you do not need `sudo` to remove the locally mapped volume data. All the data for the CHT instance is stored in a named volume. So Docker can completely remove the data without any need for additional cleanup of data in the filesystem.

