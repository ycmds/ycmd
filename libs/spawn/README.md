# Ycmd – Spawn

> @ycmd/spawn – Ycmd – Spawn – Enhanced child process spawning with logging and error handling

[![LSK logo](https://badgen.net/badge/icon/MADE%20BY%20LSK?icon=zeit\&label\&color=red\&labelColor=red)](https://github.com/lskjs)
[![NPM version](https://badgen.net/npm/v/@ycmd/spawn)](https://www.npmjs.com/package/@ycmd/spawn)
[![NPM downloads](https://badgen.net/npm/dt/@ycmd/spawn)](https://www.npmjs.com/package/@ycmd/spawn)
[![NPM Dependency count](https://badgen.net/bundlephobia/dependency-count/@ycmd/spawn)](https://bundlephobia.com/result?p=@ycmd/spawn)
[![Have TypeScript types](https://badgen.net/npm/types/@ycmd/spawn)](https://www.npmjs.com/package/@ycmd/spawn)
[![Have tree shaking](https://badgen.net/bundlephobia/tree-shaking/@ycmd/spawn)](https://bundlephobia.com/result?p=@ycmd/spawn)
[![NPM Package size](https://badgen.net/bundlephobia/minzip/@ycmd/spawn)](https://bundlephobia.com/result?p=@ycmd/spawn)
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
    *   [Basic Usage](#basic-usage)
    *   [With Options](#with-options)
    *   [Error Handling](#error-handling)
    *   [Silent Mode](#silent-mode)
*   [📚 API Reference](#-api-reference)
    *   [spawn](#spawn)
    *   [SpawnOptions](#spawnoptions)
*   [🔧 Configuration](#-configuration)
*   [📖 License](#-license)
*   [👥 Contributors](#-contributors)
*   [👏 Contributing](#-contributing)
*   [📮 Any questions? Always welcome :)](#-any-questions-always-welcome-)

# ⌨️ Install

```sh
# pnpm
pnpm add @ycmd/spawn

# yarn
yarn add @ycmd/spawn

# npm
npm i @ycmd/spawn
```

# 📖 Features

- 🚀 **Enhanced child process spawning** with Promise-based API
- 📝 **Automatic logging** with configurable log levels
- 🔇 **Silent mode support** for suppressing output
- 🎯 **Smart path resolution** with short path display
- ⚠️ **Comprehensive error handling** with detailed error information
- 🔧 **Flexible configuration** with custom working directory and logger
- 💻 **TypeScript-first** with full type definitions
- 📦 **Lightweight** with minimal dependencies

# 🚀 Usage

## Basic Usage

The `spawn` function provides a Promise-based wrapper around Node.js `child_process.spawn`:

```typescript
import spawn from '@ycmd/spawn';

// Execute a simple command
await spawn('npm', ['install']);

// Execute with command as string
await spawn('npm install');
```

## With Options

You can customize the spawn behavior with options:

```typescript
import spawn from '@ycmd/spawn';

// Set working directory
await spawn('npm', ['install'], {
  cwd: '/path/to/project',
});

// Use custom logger
import { createLogger } from '@ycmd/utils';

const logger = createLogger({ name: 'my-app' });
await spawn('npm', ['install'], {
  log: logger,
});

// Pass additional spawn options
await spawn('node', ['script.js'], {
  cwd: './src',
  env: { NODE_ENV: 'production' },
  stdio: 'inherit',
});
```

## Error Handling

The function returns a Promise that rejects on errors:

```typescript
import spawn from '@ycmd/spawn';

try {
  await spawn('npm', ['install']);
  console.log('Installation successful');
} catch (error) {
  console.error('Installation failed:', error);
  // error contains: { command, args, cwd, options, proc, code }
}
```

## Silent Mode

Control output visibility with the `silence` option:

```typescript
import spawn from '@ycmd/spawn';

// Suppress all output (logs and errors)
await spawn('npm', ['install'], {
  silence: 'all',
});

// Suppress only logs (errors still shown)
await spawn('npm', ['install'], {
  silence: true,
});

// Show all output (default)
await spawn('npm', ['install'], {
  silence: false,
});
```

# 📚 API Reference

## spawn

Executes a command using Node.js `child_process.spawn` with enhanced logging and error handling.

### Signature

```typescript
function spawn(
  command: string,
  args?: string[],
  options?: SpawnOptions
): Promise<any>
```

### Parameters

- **command** (`string`): The command to execute. Can be a full command string (e.g., `"npm install"`) or just the executable name.
- **args** (`string[]`, optional): Array of command arguments. Defaults to `[]`.
- **options** (`SpawnOptions`, optional): Configuration options. See [SpawnOptions](#spawnoptions) below.

### Returns

- **Promise<any>**: Resolves with the process object on success, rejects with error information on failure.

### Behavior

- Automatically logs command execution with debug level
- Shows full command path in trace logs
- Handles stdout and stderr streams
- Provides detailed error information on failure
- Supports all standard `child_process.spawn` options

## SpawnOptions

Extended options for the spawn function.

### Properties

```typescript
interface SpawnOptions extends SpawnOptionsWithoutStdio {
  silence?: boolean | 'all';
  cwd?: string;
  log?: any;
}
```

- **silence** (`boolean | 'all'`, optional): 
  - `false` (default): Show all output (logs and errors)
  - `true`: Suppress logs, show errors
  - `'all'`: Suppress all output (logs and errors)

- **cwd** (`string`, optional): Working directory for the command. Defaults to `process.cwd()`.

- **log** (`any`, optional): Custom logger instance. If not provided, a logger is created using `createLogger` from `@ycmd/utils`.

- **...otherOptions**: All standard `child_process.spawn` options are supported (e.g., `env`, `stdio`, `shell`, etc.)

### Error Object

When the promise rejects, the error object contains:

```typescript
{
  command: string;    // The command that was executed
  args: string[];     // Command arguments
  cwd: string;        // Working directory
  options: object;    // Options that were passed
  proc: Process;      // The process object
  code: string;       // Exit code
}
```

# 🔧 Configuration

The spawn function uses the following configuration sources:

1. **Package name detection**: Automatically detects package name from `package.json` in the current working directory for logger naming
2. **Logger creation**: Uses `createLogger` from `@ycmd/utils` if no custom logger is provided
3. **Path resolution**: Uses `getShortPath` from `@ycmd/utils` to display shortened command paths

### Environment Variables

The function respects standard Node.js environment variables and can be configured through:

- `process.cwd()` - Default working directory
- Custom logger via `log` option
- Standard `child_process.spawn` environment options

### Dependencies

The package requires:

- `@ycmd/utils` - Utility functions for logging and path resolution
- `child_process` - Node.js built-in module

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
3.  Commit your changes (`git commit -am 'feat(spawn): Add some fooBar'`)
4.  Push to the branch (`git push origin feature/fooBar`)
5.  Create a new Pull Request

# 📮 Any questions? Always welcome :)

*   [Email](mailto:hi@isuvorov.com)
*   [LSK.news – Telegram channel](https://t.me/lskjs)
*   [Спроси нас в телеграме ;)](https://t.me/lskjschat)
