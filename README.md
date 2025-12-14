# 🚀 YCMD – CLI Framework for Distributed Commands

[![LSK logo](https://badgen.net/badge/icon/MADE%20BY%20LSK?icon=zeit&label&color=red&labelColor=red)](https://github.com/lskjs)
[![NPM version](https://badgen.net/npm/v/ycmd)](https://www.npmjs.com/package/ycmd)
[![NPM downloads](https://badgen.net/npm/dt/ycmd)](https://www.npmjs.com/package/ycmd)
[![Package size](https://badgen.net/github/license/ycmds/ycmd)](https://github.com/ycmds/ycmd/blob/main/LICENSE)
[![Ask us in Telegram](https://img.shields.io/badge/Ask%20us%20in-Telegram-brightblue.svg)](https://t.me/lskjschat)

<div align="center">
  <p><strong>⚡️ Framework for distributed commands on Yargs ⚡️</strong></p>
</div>

<img src="https://github.com/ycmds/ycmd/raw/main/blog/logo.png" align="right" width="120" height="120" />

**🚀 Production Ready**: Battle-tested framework used in production environments  
**💎 TypeScript**: Full TypeScript support with strict type checking  
**⚡ Fast**: Optimized for performance with minimal overhead  
**🔧 Modular**: Use only what you need, tree-shakeable packages  
**📦 Well Documented**: Comprehensive documentation and examples  
**🎯 Focused**: Essential functionality without bloat

## 📦 Packages

| Package | Version | Size | Description |
| ------- | ------- | ---- | ----------- |
| **[ycmd](https://www.npmjs.com/package/ycmd)** | [![npm](https://badgen.net/npm/v/ycmd)](https://www.npmjs.com/package/ycmd) | [![size](https://badgen.net/bundlephobia/minzip/ycmd)](https://bundlephobia.com/result?p=ycmd) | CLI framework for distributed commands on Yargs |
| **[@ycmd/commands](https://www.npmjs.com/package/@ycmd/commands)** | [![npm](https://badgen.net/npm/v/@ycmd/commands)](https://www.npmjs.com/package/@ycmd/commands) | [![size](https://badgen.net/bundlephobia/minzip/@ycmd/commands)](https://bundlephobia.com/result?p=@ycmd/commands) | CLI commands for Ycmd framework (build, test, release, etc.) |
| **[@ycmd/creds](https://www.npmjs.com/package/@ycmd/creds)** | [![npm](https://badgen.net/npm/v/@ycmd/creds)](https://www.npmjs.com/package/@ycmd/creds) | [![size](https://badgen.net/bundlephobia/minzip/@ycmd/creds)](https://bundlephobia.com/result?p=@ycmd/creds) | CLI tool for managing GitHub / GitLab secrets and credentials |
| **[@ycmd/spreadsheet](https://www.npmjs.com/package/@ycmd/spreadsheet)** | [![npm](https://badgen.net/npm/v/@ycmd/spreadsheet)](https://www.npmjs.com/package/@ycmd/spreadsheet) | [![size](https://badgen.net/bundlephobia/minzip/@ycmd/spreadsheet)](https://bundlephobia.com/result?p=@ycmd/spreadsheet) | Download and convert Google Spreadsheets to various formats |
| **[@ycmd/run](https://www.npmjs.com/package/@ycmd/run)** | [![npm](https://badgen.net/npm/v/@ycmd/run)](https://www.npmjs.com/package/@ycmd/run) | [![size](https://badgen.net/bundlephobia/minzip/@ycmd/run)](https://bundlephobia.com/result?p=@ycmd/run) | Command execution utilities for Ycmd framework |
| **[@ycmd/spawn](https://www.npmjs.com/package/@ycmd/spawn)** | [![npm](https://badgen.net/npm/v/@ycmd/spawn)](https://www.npmjs.com/package/@ycmd/spawn) | [![size](https://badgen.net/bundlephobia/minzip/@ycmd/spawn)](https://bundlephobia.com/result?p=@ycmd/spawn) | Enhanced child process spawning with logging and error handling |
| **[@ycmd/helpers](https://www.npmjs.com/package/@ycmd/helpers)** | [![npm](https://badgen.net/npm/v/@ycmd/helpers)](https://www.npmjs.com/package/@ycmd/helpers) | [![size](https://badgen.net/bundlephobia/minzip/@ycmd/helpers)](https://bundlephobia.com/result?p=@ycmd/helpers) | Helper utilities for creating CLI applications with Ycmd framework |
| **[@ycmd/utils](https://www.npmjs.com/package/@ycmd/utils)** | [![npm](https://badgen.net/npm/v/@ycmd/utils)](https://www.npmjs.com/package/@ycmd/utils) | [![size](https://badgen.net/bundlephobia/minzip/@ycmd/utils)](https://bundlephobia.com/result?p=@ycmd/utils) | Utility functions for Ycmd framework |

## 🚀 Quick Start

### Installation

```bash
# pnpm
pnpm add -g ycmd

# yarn
yarn global add ycmd

# npm
npm i -g ycmd
```

### Basic Usage

Ycmd automatically discovers commands from multiple locations:

- `./scripts` directory
- `./node_modules/ycmd/scripts` directory
- Custom script directories configured in `ycmd.config.ts` or `package.json`

```bash
# Run any discovered command
ycmd build
ycmd test
ycmd dev
```

### Using Custom Configuration

You can use `ycmd` with file configurations or in a property inside your `package.json`, and you can even use `TypeScript` and have type-safety while you are using it.

> INFO: Most of these options can be overwritten using the CLI options

You can use any of these files:

- `ycmd.config.ts`
- `ycmd.config.js`
- `ycmd.config.cjs`
- `ycmd.config.json`
- `ycmd` property in your `package.json`

> INFO: In all the custom files you can export the options either as `ycmd`, `default` or `module.exports =`

You can also specify a custom filename using the `--config` flag, or passing `--no-config` to disable config files.

#### Package.json

```json
{
  "ycmd": {
    "concurrency": 20,
    "scripts": [
      "./scripts",
      "./node_modules/ycmd/scripts"
    ]
  }
}
```

#### TypeScript / JavaScript

```js
export default {
  concurrency: 20,
  scripts: [
    "./scripts",
    "./node_modules/ycmd/scripts"
  ]
}
```

## ✨ Features

### 🎯 Ycmd Core

- **Command Discovery** - Automatically discovers commands from multiple directories
- **Type-safe** - Full TypeScript support with type checking
- **Flexible** - Works with JavaScript, TypeScript, and shell scripts
- **Configurable** - Multiple configuration options (file-based, package.json, CLI flags)

### 📝 Commands

- **Build Commands** - TypeScript, Babel, SWC, Docker, NestJS, and more
- **Development Commands** - Watch mode, hot reload, development server
- **Testing Commands** - Jest, ESLint, Uvu, Size Limit
- **Release Commands** - Version bumping, changelog generation, publishing

### 🔐 Creds

- **GitHub Integration** - Manage GitHub secrets and variables
- **GitLab Integration** - Manage GitLab secrets and variables
- **Encryption** - Secure credential storage with libsodium
- **Recursive Mode** - Manage credentials across monorepo packages

### 📊 Spreadsheet

- **Google Sheets** - Download and convert Google Spreadsheets
- **Multiple Formats** - CSV, JSON, YAML, and more
- **Data Transformation** - Transform data with custom schemas
- **Type Safety** - Full TypeScript support with Zod validation

### 🏃 Run

- **Command Execution** - Execute commands with proper error handling
- **Monorepo Support** - Run commands across monorepo packages
- **Parallel Execution** - Run multiple commands in parallel
- **Shell Integration** - Execute shell commands with proper logging

### 🔧 Spawn

- **Enhanced Spawning** - Improved child process spawning
- **Logging** - Built-in logging for stdout and stderr
- **Error Handling** - Proper error handling and reporting
- **Silent Mode** - Support for silent execution

### 🛠 Helpers

- **CLI Creation** - Utilities for creating CLI applications
- **Option Loading** - Load and parse CLI options
- **Error Handling** - Standardized error handling
- **Info Printing** - Print formatted information and logos

### 📦 Utils

- **Path Utilities** - File and directory path utilities
- **File System** - File system operations
- **Project Information** - Get project metadata and information
- **Configuration** - Load and parse configuration files
- **Environment** - Environment variable utilities
- **Logging** - Logging utilities

## 🛠 Development

```bash
# Install dependencies
pnpm install

# Build all packages
pnpm run build

# Run tests
pnpm run test

# Start development mode
pnpm run dev

# Release packages
pnpm run release
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork it (<https://github.com/ycmds/ycmd/fork>)
2. Create your feature branch (`git checkout -b features/fooBar`)
3. Commit your changes (`git commit -am 'feat: Add some fooBar'`)
4. Push to the branch (`git push origin features/fooBar`)
5. Create a new Pull Request

## 📝 License

MIT © Igor Suvorov

## 🔗 Links

* [GitHub Repository](https://github.com/ycmds/ycmd)
* [Issues](https://github.com/ycmds/ycmd/issues)
* [Telegram](https://t.me/lskjschat)

---

**@ycmd** – _Framework for distributed commands on Yargs_ 🎯
