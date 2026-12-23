### How to Use

- [Installation](#installation)
- [Library usage](#library-usage)
- [CLI usage](#cli-usage)
- [Initial Setup](./workdocs/tutorials/For%20Developers.md#_initial-setup_)
- [Installation (development)](./workdocs/tutorials/For%20Developers.md#installation)
- [Scripts](./workdocs/tutorials/For%20Developers.md#scripts)
- [Linting](./workdocs/tutorials/For%20Developers.md#testing)
- [CI/CD](./workdocs/tutorials/For%20Developers.md#continuous-integrationdeployment)
- [Publishing](./workdocs/tutorials/For%20Developers.md#publishing)
- [Structure](./workdocs/tutorials/For%20Developers.md#repository-structure)
- [IDE Integrations](./workdocs/tutorials/For%20Developers.md#ide-integrations)
  - [VSCode(ium)](./workdocs/tutorials/For%20Developers.md#visual-studio-code-vscode)
  - [WebStorm](./workdocs/tutorials/For%20Developers.md#webstorm)
- [Considerations](./workdocs/tutorials/For%20Developers.md#considerations)

#### Installation

```sh
npm install @decaf-ts/fabric-weaver
```

Building the repository (`npm run build`) compiles the library, builds the CLI command files
and adds a Node shebang to `./lib/core/cli.cjs` so the `weaver` binary is executable.

#### Library usage

```ts
import {
  FabricCAClientConfigBuilder,
  safeParseCSV,
  safeParseInt,
  readFileYaml,
  writeFileYaml,
  runCommand,
} from "@decaf-ts/fabric-weaver";
import { generateDockerComposeFile } from "@decaf-ts/fabric-weaver/lib/docker";

const caClient = new FabricCAClientConfigBuilder();
caClient.setCustom("bccsp", { default: "PKCS11" }).save("./ca-client");

const ports = safeParseCSV("7050,7051");
const port = safeParseInt("7051");
const compose = generateDockerComposeFile(weaverConfig);
```

`safeParseCSV`/`safeParseSSV` return an empty array for blank input; `safeParseJSON` and
`safeParseInt` throw on invalid JSON/non-integer values. Builder `.save(dir)` writes the
generated YAML configuration; command builders assemble Fabric CLI argument lists for the
scripts.

#### CLI usage

After building/installing, the `weaver` command exposes the core Fabric commands:

```sh
weaver issue-ca --help
weaver boot-ca --help
weaver start --debug
weaver client-enrollment --help
weaver configtxgen --help
weaver node-ou --help
weaver boot-orderer --help
weaver boot-peer --help
weaver peer-fetch-genesis-block --help
weaver peer-join-channel --help
weaver osn-admin-join --help
weaver package-chaincode --help
weaver install-chaincode --help
weaver approve-chaincode --help
weaver commit-chaincode --help
weaver boot-peer-middleware --help

weaver compile-contract \
  --contract-file ./path/to/contract.ts \
  --output-dir ./compiled

weaver add-contract-packages \
  --contract-filename contract \
  --contract-version 1.0.0 \
  --output-path ./compiled
```

`BaseCLI` also provides `sleep --time <seconds>` and `copy --origin <path> --dest <path>`.
Global flags `--skip-banner` and `--limiter` suppress the banner and trailing separator.

Fabric binary installation is handled by the separate `fabric` CLI:

```sh
npm run update-fabric      # download/update the Fabric install script
npm run setup              # build, then install configured Fabric components
node ./bin/fabric.cjs setup --fabric-version 2.5.12 --ca-version 1.5.15 \
  --components binary docker
```

Docker images are built through the `docker:build*` scripts (Fabric 2.5.12 base/builder/
weaver images and CouchDB). The default Fabric version in `src/bin/fabric.ts` is `2.5.12`
with CA `1.5.15`.

#### FAQ and known issues

- **`package.json` still describes the template.** The published name/version is
  `@decaf-ts/fabric-weaver` `0.0.34`, but `description` is still `"template for ts projects"`.
  Treat the package metadata as a manifest defect for the owning team; do not rely on it for
  discovery.
- **The integration test is skipped and uses old flags.** `tests/integration/compile-contract.test.ts`
  is wrapped in `describe.skip` and calls `weaver compile-contract -d --contract-path ...
  --contract-filename ... --contract-version ... --tsconfig ... --output-path ...`. The current
  CLI accepts `--contract-file` and `--output-dir` only; update the test before enabling it.
- **`generateDockerComposeFile` is not exported from the package root.** `src/index.ts` exports
  `./utils`, `./utils-old` and `./fabric` only; the Docker helpers are exported from
  `src/docker/index.ts`. Check the built package `exports`/file layout before importing by
  subpath.
- **Commands need Fabric binaries on `PATH`.** `BaseCLI` adds `FABRIC_BIN_FOLDER` (when set)
  before commands run; ensure `configtxgen`, `peer`, `orderer`, `fabric-ca-server`,
  `fabric-ca-client` and `osnadmin` are installed (use the `setup` script/CLI).
- **CLI program name is `weaver-core`.** `CoreCLI` names its Commander program `weaver-core`,
  which affects `--help`/usage output even though the binary is `weaver`.
- **`--version` prints the template placeholder when unbuilt.** `VERSION` is injected at build
  time (`"##VERSION##"` in source); run from a built artifact for a real version string.
