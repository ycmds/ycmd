# Ycmd – Commands

> @ycmd/commands – Ycmd – Commands – CLI commands for Ycmd framework

[![LSK logo](https://badgen.net/badge/icon/MADE%20BY%20LSK?icon=zeit\&label\&color=red\&labelColor=red)](https://github.com/lskjs)
[![NPM version](https://badgen.net/npm/v/@ycmd/commands)](https://www.npmjs.com/package/@ycmd/commands)
[![NPM downloads](https://badgen.net/npm/dt/@ycmd/commands)](https://www.npmjs.com/package/@ycmd/commands)
[![NPM Dependency count](https://badgen.net/bundlephobia/dependency-count/@ycmd/commands)](https://bundlephobia.com/result?p=@ycmd/commands)
[![Have TypeScript types](https://badgen.net/npm/types/@ycmd/commands)](https://www.npmjs.com/package/@ycmd/commands)
[![Have tree shaking](https://badgen.net/bundlephobia/tree-shaking/@ycmd/commands)](https://bundlephobia.com/result?p=@ycmd/commands)
[![NPM Package size](https://badgen.net/bundlephobia/minzip/@ycmd/commands)](https://bundlephobia.com/result?p=@ycmd/commands)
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
    *   [Available Commands](#available-commands)
    *   [Build Commands](#build-commands)
    *   [Development Commands](#development-commands)
    *   [Testing Commands](#testing-commands)
    *   [Release Commands](#release-commands)
*   [📚 API Reference](#-api-reference)
*   [🔧 Configuration](#-configuration)
*   [📖 License](#-license)
*   [👥 Contributors](#-contributors)
*   [👏 Contributing](#-contributing)
*   [📮 Any questions? Always welcome :)](#-any-questions-always-welcome-)

# ⌨️ Install

```sh
# pnpm
pnpm add @ycmd/commands

# yarn
yarn add @ycmd/commands

# npm
npm i @ycmd/commands
```

# 📖 Features

- 🛠️ **Comprehensive CLI commands** for project development and maintenance
- 🏗️ **Build system support** for TypeScript, Babel, SWC, NestJS, and more
- 🧪 **Testing integration** with Jest, ESLint, Uvu, and Size Limit
- 📦 **Release management** with versioning and publishing
- 🔄 **Development workflow** with watch mode and hot reload
- 📋 **Project utilities** for cleaning, copying, and linking
- 🎯 **Monorepo support** with recursive command execution
- 💻 **TypeScript-first** with full type definitions
- 🔧 **Configurable** with flexible options and presets

# 🚀 Usage

## Available Commands

The `@ycmd/commands` package provides a comprehensive set of CLI commands for managing your projects:

### Build Commands

- `build` - Build project (supports TypeScript, Babel, SWC, NestJS)
- `build:ts` - Build TypeScript project
- `build:swc` - Build with SWC compiler
- `build:babel` - Build with Babel
- `build:nest` - Build NestJS application
- `build:docker-stack` - Build Docker stack
- `build:gitlab-ci` - Build GitLab CI configuration
- `build:yaml` - Build YAML files

### Development Commands

- `dev` - Start development server with watch mode
- `start` - Start application
- `info` - Show project information

### Testing Commands

- `test` - Run tests
- `test:jest` - Run Jest tests
- `test:uvu` - Run Uvu tests
- `test:eslint` - Run ESLint
- `test:size-limit` - Check bundle size limits

### Release Commands

- `release` - Prepare and publish release
- `release-prepare` - Prepare release (version bump, changelog)
- `publish` - Publish package to npm
- `version` - Manage version numbers
- `bump` - Bump version

### Utility Commands

- `clean` - Clean build artifacts
- `copy` - Copy files and directories
- `link` - Link packages
- `update` - Update dependencies
- `fix` - Fix common issues
- `prepack` - Prepare package for publishing
- `show-contributors` - Show project contributors
- `show-licenses` - Show license information

## Build Commands

### Basic Build

```bash
# Build current project
ycmd build

# Build with watch mode
ycmd build --watch

# Build for production
ycmd build --prod

# Build silently
ycmd build --silent
```

### TypeScript Build

```bash
# Build TypeScript project
ycmd build:ts

# Build with watch mode
ycmd build:ts --watch
```

### NestJS Build

```bash
# Build NestJS application
ycmd build:nest
```

## Development Commands

### Development Server

```bash
# Start development server
ycmd dev

# Start with watch mode (default)
ycmd dev --watch
```

### Project Information

```bash
# Show project information
ycmd info
```

## Testing Commands

### Run Tests

```bash
# Run all tests
ycmd test

# Run Jest tests
ycmd test:jest

# Run Uvu tests
ycmd test:uvu

# Run ESLint
ycmd test:eslint

# Check bundle size
ycmd test:size-limit
```

## Release Commands

### Release Workflow

```bash
# Full release (prepare + publish)
ycmd release

# Prepare release only
ycmd release-prepare

# Publish to npm
ycmd publish

# Bump version
ycmd bump
```

# 📚 API Reference

The package exports various command implementations that can be used programmatically or through the CLI.

### Command Structure

All commands follow a consistent structure using `createCommand` from `ycmd`:

```typescript
import { createCommand } from 'ycmd';

export default createCommand({
  command: 'command-name [options]',
  describe: 'Command description',
  builder: (yargs) => yargs.options({ /* options */ }),
  async main({ argv, isRoot, log, cwd, ctx }) {
    // Command implementation
  },
});
```

### Common Options

Most commands support common options:

- `--watch` / `-w` - Enable watch mode
- `--prod` / `-p` - Production mode
- `--silent` / `-s` - Silent mode
- `--exec` / `-e` - Execute command
- `--dist` - Distribution directory

### Utilities

The package also exports utility functions:

- `commonOptions` - Common command options
- `defaultOptions` - Default configuration options
- `writeFileAndDir` - File writing utilities
- `writePackageJsonModules` - Package.json module writing

# 🔧 Configuration

Commands can be configured through:

1. **CLI arguments** - Pass options directly via command line
2. **Environment variables** - Use `YCMD_*` prefixed variables
3. **Package.json** - Configure in `ycmd` section
4. **Config files** - Use `ycmd.config.*` files

### Environment Variables

```bash
# Skip build
SKIP_BUILD=1 ycmd build

# Set production mode
YCMD_PROD=1 ycmd build

# Enable silent mode
YCMD_SILENT=1 ycmd build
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

- `ycmd` - Core Ycmd framework
- `@ycmd/helpers` - Helper utilities
- `@ycmd/run` - Command execution utilities
- `yargs` - CLI argument parsing
- `chokidar` - File watching
- Various build tools (TypeScript, Babel, SWC, etc.)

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
3.  Commit your changes (`git commit -am 'feat(commands): Add some fooBar'`)
4.  Push to the branch (`git push origin feature/fooBar`)
5.  Create a new Pull Request

# 📮 Any questions? Always welcome :)

*   [Email](mailto:hi@isuvorov.com)
*   [LSK.news – Telegram channel](https://t.me/lskjs)
*   [Спроси нас в телеграме ;)](https://t.me/lskjschat)
