This project is built on the [Effect](https://effect.website/) framework. New functionality should be implemented with Effect. However, it is not expected that new contributors will be experts with Effect. The moderate size and complexity of this code-base make it a great starting point for learning the framework. All levels of PRs are welcome and the review process can be an opportunity to refine and improve the Effectful nature of the code.

This wiki is not the place for a comprehensive guide to Effect. The [Effect documentation](https://effect.website/docs/introduction) and [API reference](https://effect-ts.github.io/effect/docs/effect) are good places to start. Also, see [this interactive visual guide](https://effect.kitlangton.com) for an introduction to the basic effect-ful process flow.

 However, here are some specifics that should help orient you to the code-base:

- Implementation code in the `src` directory is written using the [pipeline pattern](https://effect.website/docs/guides/essentials/pipeline). Code in the test directory is written using the [generator pattern](https://effect.website/docs/guides/essentials/using-generators).
    - The primary motivation for this is to provide the opportunity to demonstrate both patterns in the code-base (without confusingly mixing them in the same code).
    - It is also a natural fit since the pipeline code needs to be more carefully structured while the generator code is a bit more free-form.
- Dependency injection is achieved using Effect [services](https://effect.website/docs/guides/context-management/services). This allows for proper separation of concerns and testability.
    - Each service produces a `Default` layer that represents the implementation of the service. When the app is run, these layers are injected in the [`src/index.ts`](src/index.ts) file.
        - New services will need to be added to the dependency tree in the `src/index.ts` file to be available in the app.
    - In the tests, instead of injecting the `Default` layers of dependency services, mocked services should be injected in the `run` function (along with the `Default` layer for the service being tested).
    - For consistency and convenience in testing, service properties should always be functions.
- The CLI interface is built using the [Effect CLI](https://github.com/Effect-TS/effect/blob/main/packages/cli/README.md) package.
    - New sub-commands should be added to the `src/commands` directory and then included in the `Command.withSubcommands` array in the `src/index.ts` file.  
- The Effect [platform library](https://effect.website/docs/guides/platform/introduction) is used for file system access and other platform-specific operations.
- The Effect [schema library](https://effect.website/docs/guides/schema/introduction) is used for data deserialization (e.g. extracting typed data from the JSON payload of HTTP responses).

## Development Environment

Using recent versions of Node.js and NPM, you can install the project dependencies by running:

```shell
npm ci
``` 

## Building the app

To build the app run:

```shell
npm run build-app
```

When committing changes to the app, make sure to run the build command first. Then include any changes to the files in the `dist` directory in your commit. If you do not include these changes, they will not be reflected for anyone installing the app directly from GitHub. (The app is not rebuilt when globally installing from a git repository.)

## Run command locally

Use the `npm run local` script to execute the app locally (without needing to rebuild it).

You can include sub-commands, options, and arguments after `--` in the command. For example, to run the `monitor` sub-command use:

```shell
npm run local -- monitor
```

## Run isolated service

Sometimes it can be useful to directly execute a service function without including the rest of the `Command` framework. You can use the `Effect.runPromise` function to execute an effect-ful function, but you will need to provide the various service dependencies. In WebStorm, you can include code like the following at the root level of your service file and then "Run" the file:

```ts
await Effect.runPromise(pipe(
  PurgeService.purgeAll('test1'),
  Effect.flatMap(Stream.runDrain),
  Effect.andThen(Effect.log('Purged all docs')),
  Effect.provide(PurgeService.Default),
  Effect.provide(ChtClientService.Default.pipe(
    Layer.provide(NodeHttpClient.layerWithoutAgent.pipe(
      Layer.provide(NodeHttpClient.makeAgentLayer({ rejectUnauthorized: false }))
    ))
  )),
  Effect.provide(PouchDBService.Default),
  Effect.provide(EnvironmentService.Default),
  Effect.provide(NodeContext.layer),
  Logger.withMinimumLogLevel(LogLevel.Debug),
));
```

## Unit tests

To execute the tests, run:

```shell
npm run test
```

Note that currently, the code in `src/commands` is not covered by automated tests. The goal is to strike a balance between development speed and stability. Reusable code in (e.g. `src/libs` and `src/services`) should be fully covered by automated tests. However, the top-level command code does not have any unit tests.

### Code coverage

The `test` script will automatically evaluate the code coverage of the tests. If the tests do not fully exercise the implementation code, the script will fail. For more details about the current code coverage, you can view the HTML report in `./.nyc_output/reports`.

### Mocking/stubbing

The unit tests can use the `sinon` sandbox in [utils/base.ts](https://github.com/jkuester/chtoolbox/blob/main/test/utils/base.ts) to create persistent stubs that will be reset between each test.

There are two types of dependencies in CHToolbox code that each require a specific approach when injecting stubs for unit testing. 

#### Effect services

Effect services can be stubbed by providing a mock implementation of the service in the `run` wrapper function for those tests. For example, the `run` function for the [WarmViewsService tests](https://github.com/jkuester/chtoolbox/blob/44e09b08932eae8d522589f2b127260d533c3ca6/test/services/warm-views.spec.ts#L23) provides a mock implementation of the `ChtClientService`:

```ts
const run = WarmViewsService.Default.pipe(
  Layer.provide(Layer.succeed(ChtClientService, {} as unknown as ChtClientService)),
  genWithLayer,
);
```

#### ES Modules

The other type of dependency to mock is simply the normal ES Modules representing other CHToolbox source files or external dependencies.

To effectively stub these modules, we use [esmock](https://github.com/iambumblehead/esmock) to actually load the code that we want to test. As a part of the `esmock` call, we can provide mock implementations for specific modules. (We use `sinon` for actually creating the test stubs, and `esmock` injects the stubs when loading the module to test.)

```ts
const {
  getAllDbsInfo,
  getDbNames,
  getDbsInfoByName
} = await esmock<typeof DbsInfoLibs>('../../../src/libs/couch/dbs-info.js', {
  '@effect/platform': { HttpClientRequest: mockHttpRequest }
});
```

## Design considerations

### When should something be an Effect service?

Services are inputs that do not have to be explicitly passed in as a parameter when calling a function. Ask the question: "should it propagate". If "yes", then it should probably be a service.

- Something MUST be a service when it provides data/functionality that would otherwise need to be propagated throughout many layers of the app.
  - The `EnvironmentService` provides access to data used throughout the app.
- Something SHOULD be a service if its functionality requires separate implementations for different environments.
  - The `LocalDiskUsageService` _could_ have separate implementations depending on which OS is being used.
- Something SHOULD be a service when it is encapsulating a full non-trivial workflow (e.g. the kind of thing you would call a traditional "service"). In the context of CHToolbox, `command` code should typically just be executing workflows modeled as services. If you have a lot of logic in a command, you should consider modeling the workflow as a service.
  - The `CompactService` handles making all the underlying Couch calls needed for the various compaction workflows. 
- Something CAN be a service if it is encapsulating multiple _other_ services. It is okay to depend on multiple services without wrapping the functionality in a service, but especially if it is a common pattern, it could simplify things to make it a service.
  - The `ChtClientService` wraps calls to the `HttpClient` and the `EnvironmentService`.

Otherwise, services add an extra level of abstraction/complexity and should be avoided when not necessary.
