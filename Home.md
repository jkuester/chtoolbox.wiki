CHToolbox is a command-line utility for development and testing of the [Community Health Toolkit](https://communityhealthtoolkit.org/). The goal is to provide a platform that makes it easy to create and share utility scripts.

CHToolbox is not intended to be used with production data/instances. The [cht-conf](https://github.com/medic/cht-conf) utility provides functionality targeted at the needs of production instances.

Check the [usage instructions](https://github.com/jkuester/chtoolbox/wiki/Usage) for details on what kinds of things are supported by CHToolbox.

## Install

_(Note that some features, such as maintaining local CHT instances, require Docker and Docker Compose to also be installed.)_

To globally install the app run:

```shell
npm i -g chtoolbox
```

### Target specific branch

A particular branch can be installed directly from GitHub by running:

```shell
npm i -g github:jkuester/chtoolbox#<branch>
```

### Run without installing

The `npx` command can be used to run one-off chtx commands without installing anything locally:

```shell
npx -y chtoolbox --help
```

## Upgrade

To upgrade your local installation of CHToolbox to the latest version, simply re-execute the installation command:

```shell
npm i -g chtoolbox
```

## Uninstall

CHToolbox can be completely removed by running:

```shell
npm r -g chtoolbox
```
