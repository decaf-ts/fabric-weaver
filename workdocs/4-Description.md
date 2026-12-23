### Description

`@decaf-ts/fabric-weaver` (`fabric-weaver`) packages the Hyperledger Fabric setup and
operation workflows used by Decaf into a reusable library, builders and command line tools.

- **Utilities** (`./utils`): `safeParseJSON`, `safeParseInt`, `safeParseCSV`, `safeParseSSV`,
  `mapParser`, `readFileYaml`, `writeFileYaml`, `runCommand`, plus legacy helpers in
  `./utils-old` (`BuildScriptsCustom`, banner, path/environment helpers).
- **Fabric builders** (`./fabric`): config builders such as `FabricCAClientConfigBuilder`,
  `FabricCAServerConfigBuilder`, `FabricPeerConfigBuilder`, `FabricOrdererConfigBuilder`;
  command builders such as `FabricCAServerCommandBuilder`, `FabricCAClientCommandBuilder`,
  `FabricPeerCommandBuilder`, `FabricOrdererCommandBuilder`, `FabricOSNAdminCommandBuilder`,
  `ConfigtxgenCommandBuilder`, `ConfigtxlatorCommandBuilder`; chaincode and node-OU builders.
- **Docker Compose generation** (`./docker`): `generateDockerComposeFile(config)`,
  `createCAService`, `createBaseDockerService`, and the `WeaverConfig` /
  `WeaverGlobalConfig` / `WeaverOrgConfig` types.
- **Core CLI** (`./core`): `CoreCLI` (runner in `./core/cli`), wired through the package
  binary `weaver` (`./lib/core/cli.cjs` after `npm run build`). Commands cover CA
  configuration and enrollment, orderer/peer boot, peer genesis/join/channel, OSN admin join,
  chaincode package/install/approve/commit, peer middleware, and contract compilation.
- **Fabric install CLI** (`./bin/fabric.ts`): `update` and `setup` commands driven by the
  `update-fabric` / `setup` npm scripts.

```ts
import { FabricCAClientConfigBuilder, safeParseCSV } from "@decaf-ts/fabric-weaver";

const builder = new FabricCAClientConfigBuilder();
builder
  .setCustom("bccsp", { default: "PKCS11" })
  .save("./ca-client");
```

See [How to Use](./workdocs/5-HowToUse.md) for CLI examples and known gaps (including the
stale package metadata and skipped compile-contract test).
