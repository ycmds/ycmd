# Ycmd – CLI

> ycmd – Ycmd – CLI – Command Line Interface for Ycmd framework

[![LSK logo](https://badgen.net/badge/icon/MADE%20BY%20LSK?icon=zeit\&label\&color=red\&labelColor=red)](https://github.com/lskjs)
[![NPM version](https://badgen.net/npm/v/ycmd)](https://www.npmjs.com/package/ycmd)
[![NPM downloads](https://badgen.net/npm/dt/ycmd)](https://www.npmjs.com/package/ycmd)
[![NPM Dependency count](https://badgen.net/bundlephobia/dependency-count/ycmd)](https://bundlephobia.com/result?p=ycmd)
[![Have TypeScript types](https://badgen.net/npm/types/ycmd)](https://www.npmjs.com/package/ycmd)
[![Have tree shaking](https://badgen.net/bundlephobia/tree-shaking/ycmd)](https://bundlephobia.com/result?p=ycmd)
[![NPM Package size](https://badgen.net/bundlephobia/minzip/ycmd)](https://bundlephobia.com/result?p=ycmd)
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
    *   [Command Discovery](#command-discovery)
    *   [Available Commands](#available-commands)
    *   [Programmatic Usage](#programmatic-usage)
*   [📚 API Reference](#-api-reference)
*   [🔧 Configuration](#-configuration)
*   [📖 License](#-license)
*   [👥 Contributors](#-contributors)
*   [👏 Contributing](#-contributing)
*   [📮 Any questions? Always welcome :)](#-any-questions-always-welcome-)

# ⌨️ Install

```sh
# pnpm
pnpm add -g ycmd

# yarn
yarn global add ycmd

# npm
npm i -g ycmd
```

# 📖 Features

- 🎯 **Command Discovery** - Automatically finds and loads commands from multiple sources
- 📦 **Monorepo Support** - Works seamlessly in monorepo environments
- 🔌 **Extensible** - Easy to add custom commands via scripts or node_modules
- 🛠️ **Multiple Formats** - Supports `.sh`, `.js`, `.cjs`, `.mjs`, `.ts`, `.cts`, `.mts` command files
- 🎨 **Unified CLI** - Single entry point for all Ycmd framework commands
- 💻 **TypeScript-first** - Full TypeScript support with type definitions
- 🔧 **Configurable** - Flexible configuration through config files and package.json
- 🚀 **Fast** - Efficient command loading and execution
- 📋 **Helper Exports** - Re-exports utilities from `@ycmd/helpers`, `@ycmd/run`, and `@ycmd/utils`

# 🚀 Usage

## Command Discovery

`ycmd` automatically discovers commands from multiple sources:

1. **Local scripts** - Commands in `./scripts` directory
2. **Node modules** - Commands from installed packages
3. **Config scripts** - Commands specified in configuration files
4. **Built-in commands** - Commands from `@ycmd/commands` package

Commands can be written in various formats:
- Shell scripts (`.sh`)
- JavaScript (`.js`, `.cjs`, `.mjs`)
- TypeScript (`.ts`, `.cts`, `.mts`)

### Basic Usage

```bash
# Show help
ycmd --help

# Show version
ycmd --version

# Run any discovered command
ycmd <command> [options]
```

## Available Commands

Once installed, `ycmd` automatically discovers and makes available commands from:

- **Built-in commands** from `@ycmd/commands` package
- **Local scripts** in your project's `scripts` directory
- **Package commands** from installed dependencies

### Common Commands

```bash
# Build project
ycmd build

# Start development server
ycmd dev

# Run tests
ycmd test

# Show project information
ycmd info

# Release workflow
ycmd release

# Clean build artifacts
ycmd clean
```

### Command Examples

```bash
# Build with watch mode
ycmd build --watch

# Run tests
ycmd test:jest

# Publish package
ycmd publish

# Show contributors
ycmd show-contributors
```

## Programmatic Usage

You can also use `ycmd` programmatically by importing its utilities:

```typescript
import { createCli, createCommand } from 'ycmd';
import { findCommands } from 'ycmd';
import { log, getCwdInfo } from 'ycmd';

// Create a custom CLI
createCli({
  name: 'my-cli',
  commands: await findCommands({
    exts: ['.ts', '.js'],
    local: true,
  }),
});

// Create a custom command
export default createCommand({
  command: 'my-command [options]',
  describe: 'My custom command',
  builder: (yargs) => yargs.options({
    flag: {
      type: 'boolean',
      default: false,
    },
  }),
  async main({ argv, log, cwd }) {
    log.info('Running my command', argv);
  },
});
```

# 📚 API Reference

The `ycmd` package exports utilities from multiple packages:

## Core Exports

### From `@ycmd/helpers`

- `createCli(options)` - Create a CLI application
- `createCommand(params)` - Create a command definition
- `createOnComplete(callback)` - Create completion handler
- `getLogo()` - Get CLI logo
- `loadMainOptions()` - Load main CLI options
- `onFail(error)` - Error handling utility
- `printInfo()` - Print CLI information

### From `@ycmd/run`

- `findCommands(options)` - Discover commands from various sources
- `createCommand(params)` - Create a command module
- `autoRun()` - Auto-run utilities
- `shell(command, options)` - Execute shell commands
- `shellParallel(command, options)` - Execute commands in parallel
- `findMonorepoRoot(options)` - Find monorepo root directory
- `wrapMain(main)` - Wrap main function for command execution

### From `@ycmd/utils`

- `log` - Logger utility
- `getCwdInfo()` - Get current working directory info
- `findBin(name)` - Find executable binary
- `findFileUp(name, options)` - Find file walking up directory tree
- `findMonorepoRoot(options)` - Find monorepo root
- `loadConfig(options)` - Load configuration files
- `readJson(path)` - Read JSON file
- `resolvePaths(paths, options)` - Resolve file paths
- And many more utility functions...

## Command Discovery Options

The `findCommands` function accepts the following options:

```typescript
interface FindCommandOptions {
  cwd?: string;              // Working directory (default: process.cwd())
  exts?: string[];           // File extensions to search (default: ['.sh', '.js', '.cjs', '.mjs', '.ts', '.cts', '.mts'])
  nodemodules?: boolean;      // Search in node_modules (default: true)
  local?: boolean;           // Search in local scripts (default: true)
  config?: boolean;          // Use config file (default: true)
}
```

# 🔧 Configuration

`ycmd` can be configured through multiple methods:

## 1. Package.json Configuration

Add a `ycmd` section to your `package.json`:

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

## 2. Config Files

Create a `ycmd.config.js` or `ycmd.config.json` file:

```javascript
// ycmd.config.js
export default {
  scripts: [
    './scripts',
    './node_modules/ycmd/scripts',
    './custom-commands'
  ]
};
```

## 3. Environment Variables

```bash
# Set working directory
YCMD_CWD=/path/to/project ycmd build

# Enable debug mode
YCMD_DEBUG=1 ycmd build

# Skip certain operations
SKIP_BUILD=1 ycmd build
```

## 4. Command Files

Commands are discovered from files that:

- Are in configured script directories
- Have supported extensions (`.sh`, `.js`, `.cjs`, `.mjs`, `.ts`, `.cts`, `.mts`)
- Export a command definition using `createCommand` or have a `@YCMD-command` comment
- Are executable (for shell scripts)

### Command File Format

```typescript
// scripts/my-command.ts
import { createCommand } from 'ycmd';

export default createCommand({
  command: 'my-command [options]',
  describe: 'Description of my command',
  builder: (yargs) => {
    return yargs.options({
      flag: {
        type: 'boolean',
        default: false,
        describe: 'Enable flag',
      },
    });
  },
  async main({ argv, log, cwd, ctx }) {
    log.info('Running my command', argv);
    // Command implementation
  },
});
```

Or for simple re-exports:

```javascript
// scripts/my-command.js
// @YCMD-command
export { default } from '@ycmd/commands/my-command';
```

### Dependencies

The package requires:

- `@ycmd/commands` - Built-in commands
- `@ycmd/helpers` - Helper utilities
- `@ycmd/run` - Command execution utilities
- `@ycmd/utils` - Utility functions
- `yargs` - CLI argument parsing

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
3.  Commit your changes (`git commit -am 'feat(ycmd): Add some fooBar'`)
4.  Push to the branch (`git push origin feature/fooBar`)
5.  Create a new Pull Request

# 📮 Any questions? Always welcome :)

*   [Email](mailto:hi@isuvorov.com)
*   [LSK.news – Telegram channel](https://t.me/lskjs)
*   [Спроси нас в телеграме ;)](https://t.me/lskjschat)
