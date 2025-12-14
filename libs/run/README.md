# Ycmd – Run

> @ycmd/run – Ycmd – Run – Command execution utilities for Ycmd framework

[![LSK logo](https://badgen.net/badge/icon/MADE%20BY%20LSK?icon=zeit\&label\&color=red\&labelColor=red)](https://github.com/lskjs)
[![NPM version](https://badgen.net/npm/v/@ycmd/run)](https://www.npmjs.com/package/@ycmd/run)
[![NPM downloads](https://badgen.net/npm/dt/@ycmd/run)](https://www.npmjs.com/package/@ycmd/run)
[![NPM Dependency count](https://badgen.net/bundlephobia/dependency-count/@ycmd/run)](https://bundlephobia.com/result?p=@ycmd/run)
[![Have TypeScript types](https://badgen.net/npm/types/@ycmd/run)](https://www.npmjs.com/package/@ycmd/run)
[![Have tree shaking](https://badgen.net/bundlephobia/tree-shaking/@ycmd/run)](https://bundlephobia.com/result?p=@ycmd/run)
[![NPM Package size](https://badgen.net/bundlephobia/minzip/@ycmd/run)](https://bundlephobia.com/result?p=@ycmd/run)
[![Package size](https://badgen.net//github/license/ycmds/ycmd)](https://github.com/ycmds/ycmd/blob/main/LICENSE)
[![Ask us in Telegram](https://img.shields.io/badge/Ask%20us%20in-Telegram-brightblue.svg)](https://t.me/lskjschat)

<!-- template file="scripts/templates/preview.md" start -->

<!-- template end -->

***

<!-- # 📒 Table of contents  -->

# Table of contents

*   [⌨️ Install](#️-install)
*   [📖 Features](#-features)
*   [🚀 Usage](#-usage)
    *   [Command Creation](#command-creation)
    *   [Script Execution](#script-execution)
    *   [Monorepo Support](#monorepo-support)
    *   [Shell Commands](#shell-commands)
*   [📚 API Reference](#-api-reference)
    *   [createCommand](#createcommand)
    *   [findCommands](#findcommands)
    *   [pathexec](#pathexec)
    *   [shell](#shell)
    *   [shellParallel](#shellparallel)
    *   [pnpmRecursive](#pnpmrecursive)
    *   [wrapMain](#wrapmain)
    *   [findMonorepoRoot](#findmonoreporoot)
*   [🔧 Configuration](#-configuration)
*   [📖 License](#-license)
*   [👥 Contributors](#-contributors)
*   [👏 Contributing](#-contributing)
*   [📮 Any questions? Always welcome :)](#-any-questions-always-welcome-)

# ⌨️ Install

```sh
# pnpm
pnpm add @ycmd/run

# yarn
yarn add @ycmd/run

# npm
npm i @ycmd/run
```

# 📖 Features

- 🎯 **Command creation** with automatic execution support
- 🔍 **Command discovery** from configured script directories
- 🚀 **Script execution** via path resolution (pathexec)
- 🏗️ **Monorepo support** with recursive command execution
- ⚡ **Parallel execution** for monorepo workspaces
- 🐚 **Shell command execution** with flexible options
- 🔄 **Auto-run detection** for direct script execution
- 📦 **TypeScript-first** with full type definitions
- 🎨 **Flexible configuration** through config files and environment

# 🚀 Usage

## Command Creation

### Basic Command

```typescript
import { createCommand } from '@ycmd/run';

export default createCommand({
  command: 'hello [name]',
  describe: 'Say hello',
  async main({ argv, log }) {
    const name = argv.name || 'World';
    log.info(`Hello, ${name}!`);
  },
});
```

### Command with Options

```typescript
import { createCommand } from '@ycmd/run';

export default createCommand({
  command: 'build [options]',
  describe: 'Build project',
  builder: (yargs) => {
    return yargs
      .option('watch', {
        alias: 'w',
        type: 'boolean',
        describe: 'Watch mode',
      })
      .option('prod', {
        alias: 'p',
        type: 'boolean',
        describe: 'Production mode',
      });
  },
  async main({ argv, log }) {
    if (argv.watch) {
      log.info('Building in watch mode...');
    } else if (argv.prod) {
      log.info('Building for production...');
    } else {
      log.info('Building...');
    }
  },
});
```

### Function-based Command

```typescript
import { createCommand } from '@ycmd/run';

export default createCommand(async ({ argv, log }) => {
  log.info('Simple command executed');
});
```

## Script Execution

### Using pathexec

Execute scripts by name from configured paths:

```typescript
import { pathexec } from '@ycmd/run';

// Execute script by name
await pathexec('my-script', {
  cwd: process.cwd(),
  args: ['arg1', 'arg2'],
  argv: { flag: true },
});

// Execute script by relative path
await pathexec('./scripts/build.sh', {
  cwd: process.cwd(),
});
```

### Supported Script Types

The `pathexec` function supports:
- `.sh` - Shell scripts
- `.js`, `.cjs`, `.mjs` - JavaScript files
- `.ts`, `.cts`, `.mts` - TypeScript files

Scripts can export:
- Default function
- `run` function
- `main` function

## Monorepo Support

### Parallel Execution

Execute commands across all workspaces in parallel:

```typescript
import { shellParallel } from '@ycmd/run';

// Run test in all workspaces
await shellParallel('ycmd test', {
  npmClient: 'pnpm',
  parallel: true,
});
```

### Recursive Execution

Execute commands recursively in monorepo:

```typescript
import { pnpmRecursive } from '@ycmd/run';

// Run build in all workspaces
await pnpmRecursive('exec ycmd build', {
  parallel: false,
});
```

### Finding Monorepo Root

```typescript
import { findMonorepoRoot } from '@ycmd/run';

const root = await findMonorepoRoot({ cwd: process.cwd() });
if (root) {
  console.log('Monorepo root:', root);
}
```

## Shell Commands

### Basic Shell Execution

```typescript
import { shell } from '@ycmd/run';

// Execute shell command
await shell('npm install', {
  cwd: process.cwd(),
});

// Execute with silence
await shell('npm run build', {
  silence: true, // Hide stdout
});

// Execute with full silence
await shell('npm run test', {
  silence: 'all', // Hide stdout and stderr
});
```

### Ycmd Command Execution

The `shell` function automatically detects and executes ycmd commands:

```typescript
import { shell } from '@ycmd/run';

// These are automatically routed through pathexec
await shell('ycmd build');
await shell('ycmd test --watch');
```

# 📚 API Reference

## createCommand

Creates a command with automatic execution support when run directly.

```typescript
function createCommand(
  params: CreateCommandParams
): CreateCommandResult
```

**Parameters:**
- `params` - Command definition (function, object with `main`, or full command object)

**Returns:** Command object with wrapped main function

**Example:**
```typescript
const command = createCommand({
  command: 'test',
  describe: 'Run tests',
  async main({ argv }) {
    // Command logic
  },
});
```

## findCommands

Discovers and loads commands from configured script directories.

```typescript
function findCommands(
  options: FindCommandOptions
): Promise<CommandModule[]>
```

**Parameters:**
- `options.cwd` - Working directory (default: `process.cwd()`)
- `options.exts` - File extensions to search (default: `['.ts', '.js']`)
- `options.nodemodules` - Search in node_modules (default: `false`)
- `options.local` - Search in local directories (default: `true`)
- `options.config` - Use config file (default: `true`)

**Returns:** Array of command modules

**Example:**
```typescript
const commands = await findCommands({
  cwd: process.cwd(),
  exts: ['.ts', '.js'],
});
```

## pathexec

Executes scripts by name from configured paths.

```typescript
function pathexec(
  command: string,
  options?: PathexecOptions
): Promise<any>
```

**Parameters:**
- `command` - Script name or path (e.g., `'build'` or `'./scripts/build.sh'`)
- `options.cwd` - Working directory
- `options.args` - Additional arguments
- `options.argv` - Named arguments object
- `options.log` - Logger instance
- `options.ctx` - Execution context
- `options.name` - Package name
- `options.cmdName` - Command name prefix (default: `'ycmd'`)

**Returns:** Script execution result

**Example:**
```typescript
await pathexec('build', {
  cwd: process.cwd(),
  args: ['--watch'],
  argv: { prod: true },
});
```

## shell

Executes shell commands with flexible options.

```typescript
function shell(
  command: string,
  options?: ShellOptions
): Promise<any>
```

**Parameters:**
- `command` - Shell command to execute
- `options.silence` - Silence output (`true` for stdout, `'all'` for stdout+stderr)
- `options.args` - Additional command arguments
- `options.argv` - Named arguments object
- `options.ctx` - Execution context
- `options` - Additional spawn options

**Returns:** Command execution result

**Example:**
```typescript
await shell('npm run build', {
  silence: true,
  cwd: process.cwd(),
});
```

## shellParallel

Executes commands in parallel across monorepo workspaces.

```typescript
function shellParallel(
  command: string,
  options?: ShellParallelOptions
): Promise<any>
```

**Parameters:**
- `command` - Command to execute
- `options.npmClient` - Package manager (`'npm' | 'yarn' | 'pnpm'`, default: `'pnpm'`)
- `options.parallel` - Enable parallel execution (default: `false`)
- `options` - Additional shell options

**Returns:** Execution results

**Example:**
```typescript
await shellParallel('ycmd test', {
  npmClient: 'pnpm',
  parallel: true,
});
```

## pnpmRecursive

Executes pnpm recursive commands.

```typescript
function pnpmRecursive(
  command: string,
  options?: ShellParallelOptions
): Promise<any>
```

**Parameters:**
- `command` - pnpm command (e.g., `'exec ycmd build'`)
- `options.parallel` - Enable parallel execution
- `options` - Additional shell options

**Returns:** Command execution result

**Example:**
```typescript
await pnpmRecursive('exec ycmd build', {
  parallel: true,
});
```

## wrapMain

Wraps main function with default options loading.

```typescript
function wrapMain(
  main: MainFunction
): WrappedMainFunction
```

**Parameters:**
- `main` - Main function to wrap

**Returns:** Wrapped main function

**Example:**
```typescript
const wrapped = wrapMain(async ({ argv, log }) => {
  log.info('Executed');
});
```

## findMonorepoRoot

Finds the root directory of a monorepo.

```typescript
function findMonorepoRoot(
  options?: CwdParams
): Promise<string | null>
```

**Parameters:**
- `options.cwd` - Starting directory (default: `process.cwd()`)

**Returns:** Root directory path or `null` if not found

**Example:**
```typescript
const root = await findMonorepoRoot({ cwd: process.cwd() });
```

# 🔧 Configuration

Commands and scripts can be configured through:

1. **Config files** - `ycmd.config.*` files in project root
2. **Package.json** - Configure in `ycmd` section
3. **Environment variables** - Use `YCMD_*` prefixed variables

### Package.json Configuration

```json
{
  "ycmd": {
    "scripts": [
      "./scripts",
      "./node_modules/ycmd/scripts"
    ]
  }
}
```

### Environment Variables

```bash
# Set concurrency for parallel execution
PNPM_CONCURRENCY=8 ycmd build

# Disable auto-run
YCMD_DISABLE_AUTORUN=1 ycmd script
```

### Script Discovery

The `findCommands` function searches for commands in:
- Directories specified in `ycmd.scripts` config
- Default paths: `./scripts`, `./node_modules/ycmd/scripts`
- Files matching extensions: `.ts`, `.js`, `.sh`, etc.

Commands are detected by:
- Exporting `createCommand` result
- Exporting command object with `command` or `handler` property
- Being executable files (starting with `#!/`)

### Dependencies

The package requires:

- `@ycmd/helpers` - Helper utilities
- `@ycmd/spawn` - Process spawning
- `@ycmd/utils` - Utility functions
- `yargs` - CLI argument parsing
- `fishbird` - Async utilities

***

# 📖 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details

# 👥 Contributors

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->

<!-- prettier-ignore-start -->

<!-- markdownlint-disable -->

<table>
  <tr>
    <td align="center"><a href="https://isuvorov.com"><img src="https://avatars2.githubusercontent.com/u/1056977?v=4?s=100" width="100px;" alt=""/><br /><sub><b>Igor Suvorov</b></sub></a><br /><a href="ycmds/ycmd///commits?author=isuvorov" title="Code">💻</a> <a href="#design-isuvorov" title="Design">🎨</a> <a href="#ideas-isuvorov" title="Ideas, Planning, & Feedback">🤔</a></td>
  </tr>
</table>
<!-- markdownlint-restore -->
<!-- prettier-ignore-end -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

# 👏 Contributing

1.  Fork it (<https://github.com/ycmds/ycmd/fork>)
2.  Create your feature branch (`git checkout -b features/fooBar`)
3.  Commit your changes (`git commit -am 'feat(run): Add some fooBar'`)
4.  Push to the branch (`git push origin feature/fooBar`)
5.  Create a new Pull Request

# 📮 Any questions? Always welcome :)

*   [Email](mailto:hi@isuvorov.com)
*   [LSK.news – Telegram channel](https://t.me/lskjs)
*   [Спроси нас в телеграме ;)](https://t.me/lskjschat)
