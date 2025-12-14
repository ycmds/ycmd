# Ycmd – Utils

> @ycmd/utils – Ycmd – Utils – Utility functions for Ycmd framework

[![LSK logo](https://badgen.net/badge/icon/MADE%20BY%20LSK?icon=zeit\&label\&color=red\&labelColor=red)](https://github.com/lskjs)
[![NPM version](https://badgen.net/npm/v/@ycmd/utils)](https://www.npmjs.com/package/@ycmd/utils)
[![NPM downloads](https://badgen.net/npm/dt/@ycmd/utils)](https://www.npmjs.com/package/@ycmd/utils)
[![NPM Dependency count](https://badgen.net/bundlephobia/dependency-count/@ycmd/utils)](https://bundlephobia.com/result?p=@ycmd/utils)
[![Have TypeScript types](https://badgen.net/npm/types/@ycmd/utils)](https://www.npmjs.com/package/@ycmd/utils)
[![Have tree shaking](https://badgen.net/bundlephobia/tree-shaking/@ycmd/utils)](https://bundlephobia.com/result?p=@ycmd/utils)
[![NPM Package size](https://badgen.net/bundlephobia/minzip/@ycmd/utils)](https://bundlephobia.com/result?p=@ycmd/utils)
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
    *   [Path Utilities](#path-utilities)
    *   [File System Utilities](#file-system-utilities)
    *   [Project Information](#project-information)
    *   [Configuration Utilities](#configuration-utilities)
    *   [Environment Utilities](#environment-utilities)
    *   [Data Utilities](#data-utilities)
    *   [Logging Utilities](#logging-utilities)
*   [📚 API Reference](#-api-reference)
*   [🔧 Configuration](#-configuration)
*   [📖 License](#-license)
*   [👥 Contributors](#-contributors)
*   [👏 Contributing](#-contributing)
*   [📮 Any questions? Always welcome :)](#-any-questions-always-welcome-)

# ⌨️ Install

```sh
# pnpm
pnpm add @ycmd/utils

# yarn
yarn add @ycmd/utils

# npm
npm i @ycmd/utils
```

# 📖 Features

- 🔍 **Path resolution** utilities for finding files, binaries, and directories
- 📁 **File system helpers** for reading JSON, checking file existence, and directory operations
- 🏗️ **Monorepo support** with workspace root detection and package identification
- ⚙️ **Configuration loading** with support for multiple config formats and locations
- 🌍 **Environment detection** for CI, development, production, and debug modes
- 📦 **Project analysis** utilities to detect project type (TypeScript, Babel, SWC, NestJS, Next.js)
- 🛠️ **General utilities** for array manipulation, argument joining, and data transformation
- 📝 **Logging utilities** integrated with LSK logging system
- 💻 **TypeScript-first** with full type definitions

# 🚀 Usage

## Path Utilities

### Finding Paths and Files

```typescript
import { findPath, findPaths, findBin, findFileUp, findMonorepoRoot } from '@ycmd/utils';

// Find a file path (searches in node_modules and local directories)
const babelPath = findPath('node_modules/.bin/babel');
// Returns: '/path/to/node_modules/.bin/babel' or null

// Find executable binary
const babelBin = findBin('babel');
// Returns: '/path/to/node_modules/@babel/cli/bin/babel.js' or 'npx babel'

// Find file by walking up directory tree
const configPath = await findFileUp('package.json', { cwd: process.cwd() });
// Returns: '/path/to/package.json' or null

// Find multiple files
const monorepoRoot = await findMonorepoRoot({ cwd: process.cwd() });
// Returns: '/path/to/monorepo/root' or null
```

### Path Resolution

```typescript
import { resolvePaths, getPaths, getRootPath, getShortPath, addCwd } from '@ycmd/utils';

// Resolve multiple paths
const resolved = await resolvePaths(['./src', '~/projects'], { cwd: process.cwd() });
// Returns: ['/absolute/path/to/src', '/home/user/projects']

// Get all possible paths for a script
const scriptPaths = getPaths({ name: 'build.js', cwd: process.cwd() });
// Returns: Array of possible script locations

// Get workspace root path
const root = getRootPath({ cwd: process.cwd() });
// Returns: '/path/to/workspace/root' or null

// Get short relative path
const short = getShortPath('/very/long/path/to/file', { cwd: process.cwd() });
// Returns: './file' or relative path

// Add current working directory to path
const withCwd = addCwd('./src', { cwd: process.cwd() });
```

## File System Utilities

### Reading Files

```typescript
import { readJson, readJsonSync, isFileExist } from '@ycmd/utils';

// Read JSON file asynchronously
const packageJson = await readJson('./package.json');
// Returns: parsed JSON object

// Read JSON file synchronously
const config = readJsonSync('./config.json');

// Check if file exists
const exists = await isFileExist('./package.json');
// Returns: true or false
```

### Directory Operations

```typescript
import { rmDirs } from '@ycmd/utils';

// Remove directories recursively
await rmDirs(['./dist', './build']);
// or
await rmDirs('./dist');
```

## Project Information

### Getting Project Details

```typescript
import { getCwdInfo, getPackageName, isPackage, isWorkspaceRoot } from '@ycmd/utils';

// Get comprehensive project information
const info = await getCwdInfo({ cwd: process.cwd() });
// Returns: {
//   name: 'package-name',
//   isMonorepo: true,
//   isRoot: false,
//   rootPath: '/path/to/root',
//   isJs: false,
//   isSwc: false,
//   isBabel: false,
//   isTs: true,
//   isLib: true,
//   isApp: false,
//   isNest: false,
//   isNext: false
// }

// Get package name from workspace
const packageName = getPackageName({ cwd: process.cwd() });
// Returns: 'package-name'

// Check if current directory is a package
const isPkg = isPackage({ cwd: process.cwd() });
// Returns: true or false

// Check if current directory is workspace root
const isRoot = isWorkspaceRoot({ cwd: process.cwd() });
// Returns: true or false
```

### Execution Detection

```typescript
import { isExecutedFile } from '@ycmd/utils';

// Check if current file is being executed directly
if (isExecutedFile(import.meta)) {
  // This file is being run directly
}
```

## Configuration Utilities

### Loading Configuration

```typescript
import { loadConfig, getLskConfig } from '@ycmd/utils';

// Load configuration with defaults
const { path, config } = await loadConfig({
  cwd: process.cwd(),
  default: true, // Include default config
});
// Returns: { path: '/path/to/config', config: { scripts: [...], ... } }

// Get LSK config
const lskConfig = getLskConfig({ cwd: process.cwd() });
```

## Environment Utilities

### Environment Detection

```typescript
import { isCI, isDev, isProd, isDebug, isTTY, stage } from '@ycmd/utils';

// Check environment type
if (isCI()) {
  // Running in CI environment
}

if (isDev()) {
  // Development environment
}

if (isProd()) {
  // Production environment
}

if (isDebug()) {
  // Debug mode enabled
}

if (isTTY()) {
  // Running in terminal
}

// Get current stage
const currentStage = stage();
// Returns: 'development' | 'production' | 'test' | etc.
```

### Environment Checks

```typescript
import { isEnvSkip, isYes } from '@ycmd/utils';

// Check if environment variable indicates skip
if (isEnvSkip('SKIP_BUILD')) {
  // Skip build
}

// Check if environment variable indicates yes
if (isYes('AUTO_CONFIRM')) {
  // Auto confirm
}
```

## Data Utilities

### Array and Data Manipulation

```typescript
import { toArray, uniq, joinArgs, undefault } from '@ycmd/utils';

// Convert value to array
const arr1 = toArray('single'); // ['single']
const arr2 = toArray(['multiple']); // ['multiple']

// Remove duplicates
const unique = uniq([1, 2, 2, 3, 3]); // [1, 2, 3]

// Join arguments with proper quoting
const command = joinArgs(['npm', 'run', 'build with spaces']);
// Returns: 'npm run "build with spaces"'

// Remove default export wrapper
const actualExport = undefault(module.exports);
```

### JSON Parsing

```typescript
import { jsoncParse, tryJSONparse } from '@ycmd/utils';

// Parse JSON with comments support
const config = jsoncParse('{ "key": "value" // comment }');

// Try to parse JSON, return null on error
const data = tryJSONparse('{"valid": "json"}');
// Returns: { valid: 'json' } or null
```

## Logging Utilities

### Creating Loggers

```typescript
import { createLogger, log } from '@ycmd/utils';

// Create logger instance
const logger = createLogger({ name: 'my-module' });

logger.info('Information message');
logger.warn('Warning message');
logger.error('Error message');
logger.debug('Debug message');
logger.trace('Trace message');
logger.fatal('Fatal error');
```

# 📚 API Reference

## Path Utilities

### `findPath(params)`

Finds a file path by searching in multiple locations.

**Parameters:**
- `params` - `string | { name?: string, cwd?: string, scriptsDir?: string, exts?: string[] }`

**Returns:** `string | null`

### `findPaths(params, options)`

Gets all possible paths for a file or script.

**Parameters:**
- `params` - `{ name?: string, cwd?: string, scriptsDir?: string, exts?: string[] }`
- `options` - `{ config?: LskrcConfig }`

**Returns:** `string[]`

### `findBin(command)`

Finds the path to an executable binary.

**Parameters:**
- `command` - `string` - Command name

**Returns:** `string` - Path to binary or `npx ${command}` fallback

### `findFileUp(name, options)`

Finds a file by walking up the directory tree.

**Parameters:**
- `name` - `string | string[]` - Filename(s) to find
- `options` - `{ cwd?: string }`

**Returns:** `Promise<string | null>`

### `findMonorepoRoot(options)`

Finds the root of a monorepo workspace.

**Parameters:**
- `options` - `{ cwd?: string }`

**Returns:** `Promise<string | null>`

### `resolvePaths(paths, options)`

Resolves multiple paths to absolute paths.

**Parameters:**
- `paths` - `string | string[]`
- `options` - `{ cwd?: string }`

**Returns:** `Promise<string[]>`

### `getRootPath(params)`

Gets the workspace root path.

**Parameters:**
- `params` - `{ cwd: string }`

**Returns:** `string | null`

### `getShortPath(link, options)`

Gets a short relative path representation.

**Parameters:**
- `link` - `string`
- `options` - `{ cwd?: string }`

**Returns:** `string`

## File System Utilities

### `readJson(jsonPath)`

Reads and parses a JSON file asynchronously.

**Parameters:**
- `jsonPath` - `string`

**Returns:** `Promise<any>`

### `readJsonSync(jsonPath)`

Reads and parses a JSON file synchronously.

**Parameters:**
- `jsonPath` - `string`

**Returns:** `any`

### `isFileExist(filePath)`

Checks if a file exists.

**Parameters:**
- `filePath` - `string`

**Returns:** `Promise<boolean>`

### `rmDirs(dirs)`

Removes directories recursively.

**Parameters:**
- `dirs` - `string | string[]`

**Returns:** `Promise<void>`

## Project Information

### `getCwdInfo(params)`

Gets comprehensive information about the current working directory.

**Parameters:**
- `params` - `{ cwd: string }`

**Returns:** `Promise<CwdInfo>`

**CwdInfo interface:**
```typescript
{
  name: string | null;
  isMonorepo: boolean;
  isRoot: boolean;
  rootPath: string | null;
  isJs: boolean;
  isSwc: boolean;
  isBabel: boolean;
  isTs: boolean;
  isLib: boolean;
  isApp: boolean;
  isNest: boolean;
  isNext: boolean;
}
```

### `getPackageName(params)`

Gets the package name from workspace structure.

**Parameters:**
- `params` - `{ cwd: string }`

**Returns:** `string`

### `isPackage(params)`

Checks if current directory is a package in a workspace.

**Parameters:**
- `params` - `{ cwd: string }`

**Returns:** `boolean`

### `isWorkspaceRoot(params)`

Checks if current directory is a workspace root.

**Parameters:**
- `params` - `{ cwd: string }`

**Returns:** `boolean`

### `isExecutedFile(meta)`

Checks if the current file is being executed directly.

**Parameters:**
- `meta` - `ImportMeta`

**Returns:** `boolean`

## Configuration Utilities

### `loadConfig(options)`

Loads configuration from various sources.

**Parameters:**
- `options` - `{ cwd?: string, configFile?: string, default?: boolean }`

**Returns:** `Promise<{ path?: string, config?: LskrcConfig }>`

### `getLskConfig(params)`

Gets LSK configuration.

**Parameters:**
- `params` - `{ cwd?: string }`

**Returns:** `LskrcConfig | null`

## Environment Utilities

### `isCI()`

Checks if running in CI environment.

**Returns:** `boolean`

### `isDev()`

Checks if running in development environment.

**Returns:** `boolean`

### `isProd()`

Checks if running in production environment.

**Returns:** `boolean`

### `isDebug()`

Checks if debug mode is enabled.

**Returns:** `boolean`

### `isTTY()`

Checks if running in a terminal.

**Returns:** `boolean`

### `stage()`

Gets the current environment stage.

**Returns:** `string`

### `isEnvSkip(name)`

Checks if environment variable indicates skip.

**Parameters:**
- `name` - `string`

**Returns:** `boolean`

### `isYes(name)`

Checks if environment variable indicates yes/true.

**Parameters:**
- `name` - `string`

**Returns:** `boolean`

## Data Utilities

### `toArray(value)`

Converts a value to an array.

**Parameters:**
- `value` - `T | T[]`

**Returns:** `T[]`

### `uniq(arr)`

Removes duplicates from an array.

**Parameters:**
- `arr` - `T[]`

**Returns:** `T[]`

### `joinArgs(args)`

Joins command arguments with proper quoting.

**Parameters:**
- `args` - `string[]`

**Returns:** `string`

### `undefault(value)`

Removes default export wrapper.

**Parameters:**
- `value` - `any`

**Returns:** `any`

### `jsoncParse(text)`

Parses JSON with comments support.

**Parameters:**
- `text` - `string`

**Returns:** `any`

### `tryJSONparse(text)`

Tries to parse JSON, returns null on error.

**Parameters:**
- `text` - `string`

**Returns:** `any | null`

## Logging Utilities

### `createLogger(options)`

Creates a logger instance.

**Parameters:**
- `options` - `{ name?: string, ... }`

**Returns:** `Logger`

### `log`

Default logger instance.

# 🔧 Configuration

The package supports configuration through:

1. **Environment variables** - Various environment detection utilities
2. **Config files** - Support for `.ycmd.config.*` files
3. **Package.json** - Configuration in `ycmd` section

### Environment Variables

```bash
# Environment detection
NODE_ENV=production
CI=true
DEBUG=1
```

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

### Dependencies

The package requires:

- `@lsk4/config` - Configuration loading
- `@lsk4/env` - Environment utilities
- `@lsk4/log` - Logging system
- `bundle-require` - Dynamic require support
- `fishbird` - Async utilities
- `joycon` / `lilconfig` - Config file loading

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
3.  Commit your changes (`git commit -am 'feat(utils): Add some fooBar'`)
4.  Push to the branch (`git push origin feature/fooBar`)
5.  Create a new Pull Request

# 📮 Any questions? Always welcome :)

*   [Email](mailto:hi@isuvorov.com)
*   [LSK.news – Telegram channel](https://t.me/lskjs)
*   [Спроси нас в телеграме ;)](https://t.me/lskjschat)
