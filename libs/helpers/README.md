# Ycmd – Helpers

> @ycmd/helpers – Ycmd – Helpers – Helper utilities for creating CLI applications with Ycmd framework

[![LSK logo](https://badgen.net/badge/icon/MADE%20BY%20LSK?icon=zeit\&label\&color=red\&labelColor=red)](https://github.com/lskjs)
[![NPM version](https://badgen.net/npm/v/@ycmd/helpers)](https://www.npmjs.com/package/@ycmd/helpers)
[![NPM downloads](https://badgen.net/npm/dt/@ycmd/helpers)](https://www.npmjs.com/package/@ycmd/helpers)
[![NPM Dependency count](https://badgen.net/bundlephobia/dependency-count/@ycmd/helpers)](https://bundlephobia.com/result?p=@ycmd/helpers)
[![Have TypeScript types](https://badgen.net/npm/types/@ycmd/helpers)](https://www.npmjs.com/package/@ycmd/helpers)
[![Have tree shaking](https://badgen.net/bundlephobia/tree-shaking/@ycmd/helpers)](https://bundlephobia.com/result?p=@ycmd/helpers)
[![NPM Package size](https://badgen.net/bundlephobia/minzip/@ycmd/helpers)](https://bundlephobia.com/result?p=@ycmd/helpers)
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
    *   [Creating a CLI Application](#creating-a-cli-application)
    *   [Loading Main Options](#loading-main-options)
    *   [Error Handling](#error-handling)
    *   [Printing Information](#printing-information)
*   [📚 API Reference](#-api-reference)
    *   [createCli](#createcli)
    *   [loadMainOptions](#loadmainoptions)
    *   [argvToArgs](#argvtoargs)
    *   [createOnComplete](#createoncomplete)
    *   [getLogo](#getlogo)
    *   [onFail](#onfail)
    *   [printInfo](#printinfo)
*   [🔧 Configuration](#-configuration)
*   [📖 License](#-license)
*   [👥 Contributors](#-contributors)
*   [👏 Contributing](#-contributing)
*   [📮 Any questions? Always welcome :)](#-any-questions-always-welcome-)

# ⌨️ Install

```sh
# pnpm
pnpm add @ycmd/helpers

# yarn
yarn add @ycmd/helpers

# npm
npm i @ycmd/helpers
```

# 📖 Features

- 🛠️ **CLI Creation** - Easy-to-use utilities for creating command-line interfaces with yargs
- 📦 **Options Loading** - Automatic loading of configuration, package.json, and environment info
- 🎨 **Logo Generation** - ASCII art logo generation with color support
- ❌ **Error Handling** - Comprehensive error handling and reporting utilities
- 📋 **Info Printing** - Utilities for displaying command information, environment, and configuration
- 🔄 **Argument Conversion** - Convert argv objects to command-line argument arrays
- ⌨️ **Auto-completion** - Built-in support for shell command completion
- 💻 **TypeScript-first** - Full TypeScript type definitions included

# 🚀 Usage

## Creating a CLI Application

The `createCli` function is the main entry point for creating a CLI application:

```typescript
import { createCli } from '@ycmd/helpers';
import { myCommand } from './commands/myCommand.js';

await createCli({
  name: 'my-cli',
  commands: [myCommand],
});
```

## Loading Main Options

Use `loadMainOptions` to automatically load configuration, package.json, and environment information:

```typescript
import { loadMainOptions } from '@ycmd/helpers';

const options = await loadMainOptions();
// Returns: { cmdName, cmdVersion, config, cwd, cwdInfo, log, ... }
```

## Error Handling

The `onFail` function provides comprehensive error handling for yargs:

```typescript
import { createCli, onFail } from '@ycmd/helpers';

// onFail is automatically used by createCli
// It displays error messages, stack traces, and helpful debugging information
```

## Printing Information

Use `printInfo` to display detailed information about your CLI:

```typescript
import { loadMainOptions, printInfo } from '@ycmd/helpers';

const options = await loadMainOptions();
await printInfo(options);
// Displays: name, version, cwd, environment variables, config, etc.
```

# 📚 API Reference

## createCli

Creates a CLI application using yargs with built-in error handling and command completion.

```typescript
function createCli({
  name?: string;
  argv?: string[];
  commands?: CommandModule[] | Promise<CommandModule[]>;
}): Promise<yargs.Argv>
```

### Parameters

- `name` (optional) - Script name for the CLI (default: `'cli'`)
- `argv` (optional) - Command-line arguments array (default: `process.argv.slice(2)`)
- `commands` (optional) - Array of yargs command modules or a Promise that resolves to them

### Returns

Promise that resolves to the configured yargs instance.

### Example

```typescript
import { createCli } from '@ycmd/helpers';

const commands = [
  {
    command: 'build',
    describe: 'Build the project',
    handler: (argv) => {
      console.log('Building...');
    },
  },
];

await createCli({
  name: 'my-tool',
  commands,
});
```

## loadMainOptions

Loads main options including configuration, package.json, and current working directory information.

```typescript
function loadMainOptions({ cwd?: string }): Promise<MainOptions>
```

### Parameters

- `cwd` (optional) - Current working directory (default: `process.cwd()`)

### Returns

Promise that resolves to `MainOptions` object containing:

- `cmdName` - Command name from package.json
- `cmdVersion` - Command version from package.json
- `cmdPackage` - Full package.json object
- `config` - Loaded configuration object
- `configPath` - Path to the configuration file
- `cwd` - Current working directory
- `cwdInfo` - Information about the current working directory
- `log` - Logger instance
- `nodeBin` - Path to Node.js binary
- `ycmdBin` - Path to ycmd binary
- `args` - Command-line arguments array
- `argv` - Parsed arguments object
- `ctx` - Context object with command stack

### Example

```typescript
import { loadMainOptions } from '@ycmd/helpers';

const options = await loadMainOptions();
console.log(`Running ${options.cmdName} v${options.cmdVersion}`);
console.log(`Config loaded from: ${options.configPath}`);
```

## argvToArgs

Converts an argv object (from yargs) back to an array of command-line arguments.

```typescript
function argvToArgs(argv: Record<string, any>): string[]
```

### Parameters

- `argv` - Object with parsed arguments (typically from yargs)

### Returns

Array of command-line argument strings.

### Example

```typescript
import { argvToArgs } from '@ycmd/helpers';

const argv = {
  watch: true,
  output: 'dist',
  verbose: false,
  _: ['build'],
};

const args = argvToArgs(argv);
// Returns: ['--watch', '--output=dist']
```

## createOnComplete

Creates a completion function for shell auto-completion of commands.

```typescript
function createOnComplete({ commands }: { commands: CommandModule[] }): CompletionFunction
```

### Parameters

- `commands` - Array of yargs command modules

### Returns

Completion function that can be used with yargs `.completion()` method.

### Example

```typescript
import { createOnComplete } from '@ycmd/helpers';

const commands = [/* ... */];
const completion = createOnComplete({ commands });

yargs.completion('completion', completion);
```

## getLogo

Returns an ASCII art logo, optionally with colors.

```typescript
function getLogo({ color?: number }): string
```

### Parameters

- `color` (optional) - Enable color output (default: `1`)

### Returns

String containing the ASCII art logo.

### Example

```typescript
import { getLogo } from '@ycmd/helpers';

const logo = getLogo({ color: 1 });
console.log(logo);
```

## onFail

Error handler for yargs that provides detailed error reporting.

```typescript
function onFail(msg: string, err: any): void
```

### Parameters

- `msg` - Error message from yargs
- `err` - Error object

### Behavior

- Displays error code and message
- Shows command and exit code if available
- Displays error stack trace
- Shows helpful debugging hints
- Exits process with code 1

### Example

```typescript
import { onFail } from '@ycmd/helpers';

yargs.fail(onFail);
```

## printInfo

Prints detailed information about the CLI command, environment, and configuration.

```typescript
function printInfo(options: MainOptions): Promise<void>
```

### Parameters

- `options` - MainOptions object (typically from `loadMainOptions`)

### Output

Prints the following information:

- Command name and version
- Node.js and ycmd binary paths
- Current working directory and info
- Environment variables
- Configuration file path and contents
- Debug timing information (in dev mode)

### Example

```typescript
import { loadMainOptions, printInfo } from '@ycmd/helpers';

const options = await loadMainOptions();
await printInfo(options);
```

# 🔧 Configuration

The `loadMainOptions` function automatically loads configuration from:

1. **Config files** - Searches for `ycmd.config.*` files in the current directory and parent directories
2. **Package.json** - Reads package.json from the command's directory
3. **Environment variables** - Uses `@lsk4/env` to load environment-specific settings

### Configuration File Example

```json
{
  "scripts": ["./scripts"],
  "build": {
    "watch": true
  }
}
```

### Environment Variables

The package uses `@lsk4/env` for environment detection:

- `NODE_ENV` - Environment mode (development, production, etc.)
- `STAGE` - Deployment stage
- Other environment-specific variables

### Dependencies

The package requires:

- `yargs` - CLI argument parsing
- `@ycmd/utils` - Utility functions for config loading and path resolution
- `@lsk4/log` - Logging utilities
- `@lsk4/colors` - Color utilities for logo generation
- `@lsk4/err` - Error handling utilities
- `@lsk4/env` - Environment variable management
- `@lsk4/algos` - Algorithm utilities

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
3.  Commit your changes (`git commit -am 'feat(helpers): Add some fooBar'`)
4.  Push to the branch (`git push origin feature/fooBar`)
5.  Create a new Pull Request

# 📮 Any questions? Always welcome :)

*   [Email](mailto:hi@isuvorov.com)
*   [LSK.news – Telegram channel](https://t.me/lskjs)
*   [Спроси нас в телеграме ;)](https://t.me/lskjschat)
