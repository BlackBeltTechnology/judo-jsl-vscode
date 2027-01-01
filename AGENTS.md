# JUDO JSL VS Code Extension - Project Documentation

## Project Overview


**Repository:** BlackBeltTechnology/judo-jsl-vscode
**License:** Eclipse Public License 2.0 (EPL-2.0)
**Java Version:** 21
**Build System:** Maven 3.9.4+ with frontend-maven-plugin for Node.js/npm/TypeScript/VSCE toolchain

1. Provides a VS Code extension for the JUDO Specification Language (JSL), a domain-specific language for the JUDO platform
2. Bundles an embedded Java-based language server (`hu.blackbelt.judo.meta.jsl.server.embedded`) that provides code completion, diagnostics, and symbol lookup via the Language Server Protocol (LSP)
3. Includes TextMate grammar for JSL syntax highlighting, sourced from the `judo-jsl-tmbundle` dependency
4. Communicates between the TypeScript extension host and the Java language server over stdio
5. Packages as a `.vsix` file for manual installation (not yet on the VS Code Marketplace)

## Code Instructions

1. First think through the problem, read the codebase for relevant files.
2. Before you make any major changes, check in with me and I will verify the plan.
3. Please every step of the way just give me a high level explanation of what changes you made.
4. Make every task and code change you do as simple as possible. We want to avoid making any massive or complex changes. Every change should impact as little code as possible. Everything is about simplicity.
5. Maintain a documentation file that describes how the architecture of the app works inside and out.
6. Never speculate about code you have not opened. If the user references a specific file, you MUST read the file before answering. Make sure to investigate and read relevant files BEFORE answering questions about the codebase. Never make any claims about code before investigating unless you are certain of the correct answer - give grounded and hallucination-free answers.
7. For implementation use TDD (Test-Driven Development): write or update tests first to define the expected behaviour, verify they fail, then write the minimal implementation to make them pass.
8. Use DRY (Don't Repeat Yourself): extract reusable logic into separate classes, utilities, or components. If the same pattern appears in multiple places, refactor it into a shared helper.

## Directory Structure

```
judo-jsl-vscode/
├── src/
│   ├── extension.ts          # Extension entry point — LSP client setup
│   ├── tsconfig.json          # TypeScript compiler config (ES6, CommonJS)
│   └── jsl/
│       ├── bin/               # Language server launcher scripts
│       │   ├── jsl-standalone      # POSIX launcher
│       │   └── jsl-standalone.bat  # Windows launcher
│       └── lib/               # Language server JARs (copied by Maven)
├── out/                       # Compiled JS output (from tsc)
├── syntaxes/
│   └── jsl.tmLanguage         # TextMate grammar (copied from tmbundle)
├── images/                    # Extension icon
├── doc/                       # Documentation images
├── .vscode/
│   ├── launch.json            # Debug configuration
│   └── settings.json          # Java/editor settings
├── .github/
│   └── workflows/             # CI/CD GitHub Actions
├── package.json               # VS Code extension manifest and npm scripts
├── language-configuration.json # Bracket/comment rules for JSL
└── pom.xml                    # Maven build configuration
```

## Core Modules

This is a single-module project (no Maven submodules). The main components are:

| Component | Type | Purpose |
|-----------|------|---------|
| `src/extension.ts` | TypeScript | Extension entry point; creates `LanguageClient`, spawns Java language server, configures LSP |
| `src/jsl/bin/jsl-standalone` | Shell/Batch | Platform-specific launcher scripts for the embedded Java language server |
| `src/jsl/lib/` | Java JARs | Bundled language server from `hu.blackbelt.judo.meta.jsl.server.embedded` |
| `syntaxes/jsl.tmLanguage` | TextMate | Syntax highlighting grammar extracted from `judo-jsl-tmbundle` |
| `language-configuration.json` | JSON | Bracket pairs (`{}`, `[]`, `()`), comment syntax (`//`, `/* */`), auto-closing pairs |
| `package.json` | JSON | Extension manifest: activation event (`onLanguage:jsl`), language contribution (`.jsl` files), grammar binding |

## Technology Stack

### Core Technologies
- **TypeScript 4.6** — Extension host code, compiled to ES6/CommonJS
- **vscode-languageclient 8.0.1** — LSP client library for VS Code extensions
- **Java 21** — Language server runtime (bundled, not compiled here)
- **Language Server Protocol** — Communication between extension and server over stdio

### Build & Quality
- **Maven** — Primary build orchestrator with `frontend-maven-plugin` (v1.12.1) for Node.js management
- **Node.js v16.14.2** — Managed by frontend-maven-plugin, runs TypeScript compiler and VSCE
- **vsce 2.7.0** — VS Code Extension CLI for packaging VSIX files
- **flatten-maven-plugin 1.3.0** — Resolves CI-friendly `${revision}` versions
- **Sonarqube** — Code quality metrics (on develop branch)
- No test framework configured (test dependencies exist but no test suites)
- No linter/formatter configured (relies on TypeScript compiler)

## Build Commands

```sh
# Full build: compile TypeScript, copy language server + grammar, package VSIX
mvn clean install

# TypeScript compilation only
npm run compile

# TypeScript watch mode
npm run watch

# Skip frontend build (Maven only, no VSIX packaging)
mvn clean install -DskipModules=true
```

> **Note:** The Maven wrapper (`mvnw`) is available and used in CI.

### Maven Profiles

| Profile | Purpose |
|---------|---------|
| `modules` | Default; runs frontend-maven-plugin (Node install, npm install, vsce package) |
| `generate-checksum` | Creates checksum CSV/XML artifacts for build verification |
| `sign-artifacts` | GPG-signs artifacts using `sign-maven-plugin` |
| `release-dummy` | Deploys to local `/tmp/` directory for testing |
| `release-judong` | Deploys to internal Nexus repository (`nexus.judo.technology`) |
| `release-central` | Deploys to Maven Central via Sonatype OSSRH |

## Key Configuration Files

| File | Purpose |
|------|---------|
| `pom.xml` | Maven build: dependency management, frontend-maven-plugin config, profiles, version properties |
| `package.json` | VS Code extension manifest: activation events, language contributions, npm scripts |
| `src/tsconfig.json` | TypeScript config: target ES6, module CommonJS, output to `../out` |
| `language-configuration.json` | JSL language rules: brackets, comments, auto-closing pairs |
| `.vscode/launch.json` | Debug config: launches extension in new VS Code window |
| `.github/workflows/build.yml` | Main CI pipeline: build, test, deploy, tag, release |

## Development Environment

**Required:**
- Java 21 JDK
- Maven 3.9.4+
- VS Code (for running/debugging the extension)

**Managed automatically:**
- Node.js v16.14.2 (installed by `frontend-maven-plugin`)
- npm packages (installed during Maven build)

**Debugging:**
- Use `.vscode/launch.json` — launches extension in a new VS Code window with `--extensionDevelopmentPath`
- Java remote debugging available on port 8000 (set via `JAVA_OPTS` in `createDebugEnv()` in `extension.ts`)

## Git Workflow

- **Main Branch:** `develop`
- **Versioning:** `${revision}` = `1.0.4-SNAPSHOT` (CI-friendly, resolved by flatten-maven-plugin)
- **Branching:** GitFlow — `feature/JNG-xxx`, `release/x.y.z`, `bugfix/JNG-xxx`, `hotfix/JNG-xxx`, `master`
- **Commit rule:** Every commit must include a Jira ticket number (`JNG-xxx`)
- **CI:** GitHub Actions on self-hosted `judong` runner; builds deploy to Nexus, releases to Maven Central
- **Version format on develop:** `major.minor.patch.YYYYMMDD_HHMMSS_commitId_branchName`
- **Version format on release/master:** clean `major.minor.patch`

## Important Notes

1. The language server JARs in `src/jsl/lib/` are **not committed** — they are copied during Maven build from the `hu.blackbelt.judo.meta.jsl.server.embedded` dependency (`.gitignore` excludes `src/jsl/lib/*.jar`)
2. The `syntaxes/jsl.tmLanguage` file is also **not committed** — it is extracted from the `judo-jsl-tmbundle` dependency during Maven's `generate-resources` phase
3. The compiled `out/` directory is **not committed** — TypeScript is compiled during build
4. The VSIX file (`jsl-language.vsix`) is **not committed** — it is produced by `vsce package` during build
5. The extension activates lazily via `onLanguage:jsl` — it only loads when a `.jsl` file is opened
6. There are **no automated tests** currently configured, despite test dependencies being present in `package.json`
7. The extension's display name in VS Code is "JUDO JSL" and it registers the `jsl` language ID with the `.jsl` file extension

## Related Documentation

- [README.md](README.md) — Project overview, installation guide, architecture
- [CONTRIBUTING.md](CONTRIBUTING.md) — Contribution guidelines, build instructions
- [.github/CIFLOW.md](.github/CIFLOW.md) — Detailed CI/CD workflow documentation with diagrams

<!-- dox-doctrine -->
## Documentation Update Protocol (WRITE discipline)

Per-directory `AGENTS.md` files form a tree. Each directory `AGENTS.md` is the
per-file record for the files in that directory. This module-root `AGENTS.md`
holds doctrine + architecture pointers only — never a per-file index.

**Keep the root lean.** This file loads into every agent turn — every byte costs
tokens on every turn. A verbose root file buries the rules the model must follow
(signal dilution) and measurably degrades adherence; a lean file keeps doctrine
salient. Default assumption: your update does NOT belong in the root — route it
by the table below.

**Route every doc update by kind:**

| Kind of update | Goes in |
|---|---|
| New file in a directory, or its per-file detail / change history | Nearest directory `AGENTS.md`. Add a `` | `<basename>` | <purpose> | `` row, path-alphabetical. |
| Data flow, protocol, architecture rationale | `docs/architecture.md` or a `docs/<topic>.md` |
| End-user / developer setup | `README.md` |
| Cross-cutting rule every agent needs every turn (rare) | this module-root `AGENTS.md` |

**Read before editing (chain walk).** Before editing a file, read the nearest
`AGENTS.md` chain root→leaf so you know the file's recorded purpose, contracts,
and change history. Do not edit blind.

**Update after editing (closeout pass).** After changing a file, update its row
in the nearest directory `AGENTS.md`: find the file's row, update its purpose in
place; if absent, add it in path-alphabetical order. New directory → scaffold
its `AGENTS.md`. One row per file. The purpose carries a one-line summary, key
exported symbols, contracts/invariants, and `See change: <id>` history.

**Row style (caveman).** Short declarative fragments. Drop articles. Subject →
verb → object, present tense. One fact per row. Prefer concrete tokens (paths,
symbols, env vars) over prose. Keep identifiers verbatim.

**Size rule — split an over-large directory `AGENTS.md` file-based.** pi
auto-injects a directory `AGENTS.md` on every turn when cwd sits at/below it, so
an over-large directory `AGENTS.md` is not supported. Split it file-based: a row
exceeding the length threshold promotes to a per-file `<File>.AGENTS.md`
sidecar carrying that file's full detail (including every `See change:`). The
sidecar is pull-only — its name is not `AGENTS.md`, so pi never auto-injects it
— yet it stays search-indexed (`agents` doc_type). The directory `AGENTS.md`
keeps a one-line summary plus a `→ see `<File>.AGENTS.md`` pointer. Rows within
the threshold stay verbatim (lossless).

## Finding docs (READ discipline)

`kb_*` tools are faster and cheaper than raw search — they return a one-line
purpose + key exports per file, not raw bytes. **This fires on the ACTION, not
the intent** — before you `grep`/`rg` for a symbol, `cat`/read a file to learn
what it does, or chase an import, the kb call goes first. It fires **even
mid-task when you already know the file**; knowing the file does not exempt you.
When your reflex is the left column, run the right column instead:

| You're about to… | Do this FIRST instead |
|---|---|
| `grep -rn "SymbolName" src/` — find where a fn / type / const lives | `kb_search --doc-type agents "SymbolName"` — tree indexes key exports per file |
| `grep -rn "feature\|topic" src/` — how does X work / where's X handled | `kb_search "feature topic"` |
| `cat` / read a file just to learn its purpose before editing | `kb agents <path>` — one-line purpose + exports + change history |
| chase imports / callers across files | `kb_neighbors <path\|heading>` |
| read one doc section in full | `kb_get <path> <section>` |

**Fall-through (explicit):** if the kb call returns nothing relevant, `rg` /
source read is allowed — then add the missing directory `AGENTS.md` row per the
WRITE discipline. kb does NOT replace grep; it goes first.

<!-- dox-check -->
## Pull request check for `AGENTS.md` rows

Which files need a row: files in a directory that has an `AGENTS.md`. Files in the repository root need none, and files
in an existing directory without an `AGENTS.md` need none until it gets one; never add them to this file. A new source
directory gets its own `AGENTS.md`. Without the `kb_*` tools, search with `rg` and read the files directly.

`.github/workflows/dox.yml` reports on a pull request: a changed file whose row was not updated, a deleted file that still
has a row, and in `src/` also a new file without a row, a new directory without an `AGENTS.md`, and a new row that
names a missing file. It does not ask for changes to `pom.xml` rows. With `--mode warn` in the workflow it only reports, with `--mode fail` it fails the pull request.
Run it before you push: `python3 .github/scripts/check-dox.py --base origin/develop` (`origin/master` in a repository
without `develop`).

Rows still right after the change? End a commit message with an empty line and then this line:
`Dox-Unchanged: <reason>`
It counts for every unchanged row of the pull request, so read them all first.
