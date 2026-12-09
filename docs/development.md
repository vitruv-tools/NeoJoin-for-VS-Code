# Development

This document is for contributors to the extension.
The [readme](../readme.md) describes the usage and the commands to build and debug the extension.

## Architecture

The extension is written in TypeScript and bundled with esbuild into `dist/extension.js`.
It does not contain the NeoJoin language itself: it starts the NeoJoin language server (the shaded IDE jar of the NeoJoin repository, built in `frontend/ide`) as a separate Java process and talks to it with the Language Server Protocol.

| Part                             | Content                                                                                                                                                                     |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `src/extension.ts`               | Activation, wires the parts together, registers **Restart Server** and the restart offer after a change of the settings                                                     |
| `src/lsp/`                       | The only part that handles the language client and the server process: `index.ts` (lifecycle, restarts, error messages), `process.ts` (starts and kills the server process) |
| `src/visualization/`             | Webview panel for the live visualization (`panel.html`, `panel.ts`, `manager.ts`); it talks to the server only through `VisualizationClient` in `request.ts`                |
| `src/viewtype.ts`                | **Generate View Type**                                                                                                                                                      |
| `src/config.ts`, `src/expand.ts` | Reading of the settings; `expand.ts` resolves the variables (`${userHome}`, `${env:NAME}`, ...) in the settings that contain paths                                          |
| `src/language/`                  | Language configuration and TextMate grammar (syntax highlighting, brackets), declared in `package.json`                                                                     |
| `resources/icons/`               | Icons                                                                                                                                                                       |
| `esbuild.cjs`                    | Bundler; defines `DEV`, which is true unless `--production` is passed                                                                                                       |

Code completion and error markers have no code of their own in the extension: they come from the language server through `vscode-languageclient`.

### Visualization Panel

The Content Security Policy of `panel.html` lets only the `<style>` and `<script>` elements run that carry the nonce, which `panel.ts` creates anew for each panel.
Inline event handlers (`onclick` attributes) are blocked, so the script adds the listeners itself.
Style attributes are allowed (`style-src-attr 'unsafe-inline'`), because the SVG of PlantUML sets the strokes of lines and borders with them; without them, lines are missing in the dark theme.
They cannot run scripts, and `default-src 'none'` blocks loading resources from CSS.
SonarCloud reports this directive (rule Web:S7039), which is accepted for this reason.

### Server Lifecycle

Only `src/lsp/` uses `vscode-languageclient` and the server process.
The rest of the extension uses the wrapper `NeoJoinLanguageClient` (`start`, `restart`, `isRunning`, `isStarting`, `sendRequest`, `showServerError`).
Boolean getters have an `is` prefix, as in the VS Code API.

The extension spawns the server process itself (the server options of the language client are a function that returns the process) instead of letting `vscode-languageclient` start it.
The reason is that the library only terminates a process that it started, and only when it can stop the client, which it cannot while the client is starting.
A server that hangs during its start, or that crashes and leaves Graphviz processes behind, would otherwise keep running.
Because the extension owns the process, it can terminate it in any state:

* On Linux and macOS, the server gets its own process group, so that terminating it also reaches the processes it started (Graphviz for the visualization), also after the server exited.
* On Windows, only the Java process is killed: Node.js cannot kill a process tree, and the alternative `taskkill` is a command found through the `PATH`, which SonarQube flags (rule S4036). The Graphviz processes of a killed or crashed server keep running.
* A running server that is stopped gets 2 seconds to exit by itself before it is killed; a server that is still starting is killed immediately. It has to be gone before a new server starts, otherwise both would run (in development mode, the old one would still hold the debug port).
* `LanguageClient.stop()` throws while the client is `Starting` or `StartFailed`. The wrapper handles each state: a running client is stopped normally, a starting one is stopped by killing the process, which ends the start.
* Concurrent restarts run their stop phases one after the other, so that one restart cannot recreate the client while another one stops it. A restart that arrives while another one is starting the server stops that server.

`QuietLanguageClient` turns the notifications that the library forces (start failures, crashes, connection errors) into log entries.
The wrapper reports each failure itself with one message that offers **Restart Server** and **Show Output**.
The library's own restart is disabled (`CloseAction.DoNotRestart`), because a failed automatic restart would only be logged.

### Restart Policy

* A crashed server is restarted automatically once. Another crash before the next manual restart shows an error message that offers the restart; the server is not restarted again, so that a server that crashes repeatedly does not restart endlessly. **Restart Server** allows one automatic restart again.
* A server that is still starting after 60 seconds is reported as unresponsive with a warning that offers the restart. It is not restarted automatically: loading large meta-models can take that long, and a debugger may hold the server.
* The language server reads the settings only when it starts, so a change of a `neojoin` setting offers a restart (several changes in a row offer it once).
* Messages about the language server start with "NeoJoin: ", end with a period and say "language server".

### Command Line of the Server

The extension runs `java -Djava.awt.headless=true [debug options] -cp <ide jar><path separator><plantuml jar> tools.vitruv.neojoin.ide.Main --meta-model-path <path> [--excluded-directories <names separated by semicolons>] [--trace --log <file>]`.

* Java is the setting **Java Path**, else `bin/java` of `JAVA_HOME`, else `java` from the `PATH` (`Config.javaCommand`).
* The headless flag is set because PlantUML uses AWT for the visualization. Without it, Java initializes the GUI toolkit of the platform after the first visualization and the server becomes a GUI application (visible on macOS as a Java icon in the Dock). The server jar sets the flag in `ide.Main` itself; the extension also sets it for older server jars.
* The server jar does not contain PlantUML, so the configured PlantUML jar is appended to the class path. Without it, the server starts, but visualization requests fail.
* The debug setting adds `--trace --log <file>`, see [Debug log](#debug-log).

### Development Mode

In development mode (`DEV`, the default of `node esbuild.cjs`, used by **Launch Client**), `src/lsp/index.ts` starts the first existing jar of

1. `../NeoJoin/frontend/ide/target/tools.vitruv.neojoin.frontend.ide.jar` (a build of the NeoJoin repository next to this repository) and
2. `tools.vitruv.neojoin.frontend.ide.jar` in the root of this repository (see [Build and Packaging](#build-and-packaging)).

If neither jar exists, the first path is used and the start fails.
It starts the server with a debug agent that listens on port 8000 (`suspend=n`; set `suspend=y` in `src/lsp/index.ts` to wait for a debugger) and with `--trace --log neojoin-debug.log`, which writes the log into the root of this repository.
Two development windows both try to open the debug port 8000; the second server cannot open the port.
The production build starts the jar that is packaged next to the extension and does not open a debug port.

### Debug Log

With the setting **Debug**, the production build passes `--trace --log <file>` to the server.
The file is `neojoin-debug.log` in the first workspace folder, or in the home directory if no folder is open.

## Build and Packaging

`npm run package` runs `vsce package --no-dependencies --out neojoin.vsix`.
`vsce` first runs the script `vscode:prepublish`, which is `npm run bundle:production` (type check and production bundle).
`@vscode/vsce` is a development dependency.
Nothing is published to a marketplace.

* `files` in `package.json` lists everything the package contains; files that are not listed are left out. It has to name everything that the package needs: `package.json`, `LICENSE`, `readme.md`, `dist/extension.js`, `src/language/*`, `resources/**/*` and the language server jar.
* The language server jar `tools.vitruv.neojoin.frontend.ide.jar` has to be in the repository root when packaging (`*.jar` is ignored by git). To check the packaging without a NeoJoin build, use an empty file of that name in a scratch copy.
* `scripts/download-ide-jar.sh [target directory]` downloads the latest snapshot of the language server into the repository root (or into the given existing directory). The version is `config.languageServerVersion` in `package.json` (a snapshot version such as `0.1.0-SNAPSHOT`; the script rejects other versions). The file name in the Maven Central snapshot repository is timestamped, so the script reads `maven-metadata.xml` first.
    * Checks: only HTTPS (TLS 1.2 or later); the timestamp from the metadata has to match the expected format before it becomes part of a URL; the jar is written to a temporary file, whose SHA-1 has to match the checksum published next to the jar, and only then moved to its final name, so a failed download never leaves a jar behind.
    * Limits: the checksum comes from the same server, so it detects corrupt downloads but does not prove the origin. The GPG signature is not verified (it would need a pinned public key of the publisher). Release versions are not supported. After NeoJoin's first release on Maven Central, the script needs the release URL.
    * The script needs bash, node, curl, sed, tr, cut, mktemp and sha1sum or shasum (all part of Git Bash on Windows, macOS and Linux).

## Conventions

* Formatting (`.editorconfig`): 4 spaces indentation (2 for YAML), UTF-8, a final newline, no trailing whitespace.
* TypeScript in strict mode. ESLint (`eslint.config.mjs`, `npm run lint`; warnings fail it) checks code quality: curly braces, unused arguments with an `_` prefix, and the recommended and stylistic rules of ESLint and `typescript-eslint`.
* Prettier (`npm run format:check`; `npm run format` rewrites the files) checks `*.ts`, `*.cjs` and `*.mjs`. `.prettierrc.json` sets `trailingComma: es5` (trailing commas in multi-line arrays and objects, none in parameters and arguments) and `endOfLine: auto` (keeps the line endings of the file, so the check also passes for CRLF checkouts on Windows). The indentation comes from `.editorconfig`; the rest are Prettier defaults (80 columns, double quotes, semicolons).
* Commits that only change the formatting are listed in `.git-blame-ignore-revs`.

## Testing

The extension has no automated tests.
These checks have to pass (CI runs them):

```sh
npm run check-types    # tsc --noEmit
npm run lint           # ESLint, warnings fail
npm run format:check   # Prettier
```

Crashes, restarts, hanging servers and leftover processes of the language server are tested by hand with the scenarios in [Server Lifecycle Tests](server-lifecycle-tests.md), because the lifecycle depends on a real Java process and a real VS Code window, and a server that fails on purpose needs a modified NeoJoin build.
Run them after changes to `src/lsp/` or to the restart handling in `src/extension.ts`.
For other changes, run the **Launch Client** debug configuration and try the affected commands.

The extension has no automated tests, so SonarCloud measures 0% coverage, and its quality gate fails for pull requests that change TypeScript code (condition: coverage on new code, threshold 30%); pull requests without such changes pass.

## CI

`.github/workflows/ci.yml` runs on pull requests to `main`, manually and every night at 02:00 UTC.
The language server is the latest snapshot from Maven Central, which changes independently of this repository, so the nightly run finds problems with a new snapshot.
GitHub may delay scheduled runs, so a build can use the snapshot of the previous night.

| Job                               | Platform                                   | Content                                                                                                                                                                 |
| --------------------------------- | ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `build-extension`                 | Linux                                      | Downloads the language server, `npm clean-install`, `npm run package`, uploads `neojoin.vsix` as an artifact                                                            |
| `lint`                            | Linux, after `build-extension`             | `npm clean-install`, `npm run lint`, `npm run format:check` (a separate job, so that a style violation shows up on its own)                                             |
| `build-extension-other-platforms` | macOS and Windows, after `build-extension` | Same steps as `build-extension`, without the upload                                                                                                                     |
| `sonar`                           | Linux, after `build-extension`             | SonarQube scan of `src` (project `vitruv-tools_NeoJoin-for-VS-Code`); runs for scheduled runs and for pull requests from this repository that Dependabot did not create |

Nothing is published automatically.
The `.vsix` file can be downloaded from the artifacts of the successful nightly runs.

## Dependencies

Dependabot updates the npm dependencies and the GitHub Actions daily; its pull requests use the prefixes `NPM(deps-dev):` (development dependencies), `NPM(deps):` (`vscode-languageclient`) and `GitHub Actions(deps):` and only the label `dependencies`.
Some updates are ignored on purpose.
Dependabot does not propose ignored updates again, so whoever changes the trigger revisits the rule.
The reasons are also comments in the [Dependabot configuration](../.github/dependabot.yml).

| Dependency      | Ignored       | Reason                                                                                                                                                                           | Trigger to revisit                                                                                                                                                      |
| --------------- | ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `@types/vscode` | all updates   | Has to be the same version as `engines.vscode` (1.91): the typings must not offer APIs that the minimum VS Code version lacks. `vscode-languageclient` 11 requires VS Code 1.91. | The minimum VS Code version is raised, for example because a new `vscode-languageclient` requires it. Then raise `engines.vscode` and `@types/vscode` together by hand. |
| `@types/node`   | major updates | Has to match the Node.js of the extension host of the minimum VS Code version (Node.js 20 for 1.91).                                                                             | Revisit together with `engines.vscode`.                                                                                                                                 |
| `typescript`    | 6.1 and later | `typescript-eslint` supports TypeScript below 6.1 (peer range `<6.1.0`).                                                                                                         | A `typescript-eslint` release widens the range.                                                                                                                         |

The ESLint packages (`@eslint/js`, `eslint`, `typescript-eslint`) are updated in one group.
Building the extension needs Node.js 20.19 or newer, because ESLint 10 requires it. `@vscode/vsce` 4 declares Node.js 22 or newer in its `engines`; CI packages the extension on Node.js 20.

Other dependencies: `vscode-languageclient` communicates with the language server, `esbuild` bundles the extension.

## Versions

The extension version (`version` in `package.json`) and the language server version (`config.languageServerVersion`, the version of the NeoJoin artifact) are independent.
Raise each one on its own and do not derive one from the other.
The extension version is a plain `x.y.z`, because Marketplace versions have to be.

The readme names the PlantUML version that the language server is built with.
Keep it equal to the version of `net.sourceforge.plantuml:plantuml` in the root `pom.xml` of the NeoJoin repository; Dependabot bumps it there without touching this repository.

## Issues and Pull Requests

The scheme is the same as in the NeoJoin repository, without its component areas.

* Issue types: Bug, Feature or Task (issues only).
* Labels: `area: build`, `area: docs` or `area: tests` where they fit (work in the single area of this repository needs no area label), `refactoring`, `breaking change` (the generated release notes in `.github/release.yml` list these pull requests separately), `dependencies` (set by Dependabot), `status: blocked` or `status: needs discussion` for open items, and `good first issue`. Bug, feature, duplicate and not planned are expressed by the issue type or the close reason, not by labels.
* Milestones are set on issues only.
* The title of a pull request is a short imperative subject. Pull requests are squash-merged and GitHub appends `(#NNN)` to the subject.
* The pull request template and the issue templates in `.github/` list what a description needs.
