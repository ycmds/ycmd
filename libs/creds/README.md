# Ycmd – Creds

> @ycmd/creds – Ycmd – Creds – CLI tool for managing GitHub / GitLab secrets and credentials

[![LSK logo](https://badgen.net/badge/icon/MADE%20BY%20LSK?icon=zeit\&label\&color=red\&labelColor=red)](https://github.com/lskjs)
[![NPM version](https://badgen.net/npm/v/@ycmd/creds)](https://www.npmjs.com/package/@ycmd/creds)
[![NPM downloads](https://badgen.net/npm/dt/@ycmd/creds)](https://www.npmjs.com/package/@ycmd/creds)
[![NPM Dependency count](https://badgen.net/bundlephobia/dependency-count/@ycmd/creds)](https://bundlephobia.com/result?p=@ycmd/creds)
[![Have TypeScript types](https://badgen.net/npm/types/@ycmd/creds)](https://www.npmjs.com/package/@ycmd/creds)
[![Have tree shaking](https://badgen.net/bundlephobia/tree-shaking/@ycmd/creds)](https://bundlephobia.com/result?p=@ycmd/creds)
[![NPM Package size](https://badgen.net/bundlephobia/minzip/@ycmd/creds)](https://bundlephobia.com/result?p=@ycmd/creds)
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
    *   [Build Credentials](#build-credentials)
    *   [Upload Credentials](#upload-credentials)
    *   [Recursive Mode](#recursive-mode)
*   [📚 API Reference](#-api-reference)
*   [🔧 Configuration](#-configuration)
    *   [Configuration File](#configuration-file)
    *   [GitHub Configuration](#github-configuration)
    *   [GitLab Configuration](#gitlab-configuration)
    *   [Secrets and Variables](#secrets-and-variables)
    *   [Files Configuration](#files-configuration)
    *   [Hooks Configuration](#hooks-configuration)
*   [📖 License](#-license)
*   [👥 Contributors](#-contributors)
*   [👏 Contributing](#-contributing)
*   [📮 Any questions? Always welcome :)](#-any-questions-always-welcome-)

# ⌨️ Install

```sh
# pnpm
pnpm add @ycmd/creds

# yarn
yarn add @ycmd/creds

# npm
npm i @ycmd/creds
```

# 📖 Features

- 🔐 **Secure credential management** for GitHub and GitLab projects
- 🔄 **Build and upload workflow** for secrets, variables, and files
- 📁 **File-based credentials** with custom handlers and formats
- 🔗 **Webhook support** for GitLab projects
- 🔍 **Recursive mode** for processing multiple projects
- 🔒 **Encrypted secrets** using GitHub's public key encryption
- 🎯 **TypeScript-first** with full type definitions
- ⚙️ **Flexible configuration** with JavaScript config files
- 🛡️ **Force mode** for overwriting existing credentials

# 🚀 Usage

## Basic Usage

The `@ycmd/creds` package provides a CLI command for managing credentials in GitHub and GitLab projects:

```bash
# Build credentials (default)
ycmd creds <dir>

# Upload credentials
ycmd creds <dir> --upload

# Build and upload
ycmd creds <dir> --build --upload

# Force mode (overwrite existing)
ycmd creds <dir> --force

# Recursive mode (process subdirectories)
ycmd creds <dir> --recursive
```

## Build Credentials

Build credentials from source files into the `build` directory:

```bash
# Build credentials for current directory
ycmd creds .

# Build credentials for specific directory
ycmd creds ./configs/project1

# Build with force mode
ycmd creds . --force

# Build recursively
ycmd creds . --recursive
```

The build process:
1. Reads configuration from `config.js` in the target directory
2. Processes files using their handlers
3. Generates output files in the `build` directory
4. Adds metadata comments to generated files

## Upload Credentials

Upload credentials to GitHub or GitLab:

```bash
# Upload credentials
ycmd creds . --upload

# Upload with force mode
ycmd creds . --upload --force

# Upload recursively
ycmd creds . --upload --recursive
```

The upload process:
1. Reads built files from the `build` directory
2. Uploads secrets to the repository
3. Uploads variables to the repository
4. Uploads files as secrets or variables
5. Manages webhooks (GitLab only)

## Recursive Mode

Process multiple credential configurations in subdirectories:

```bash
# Build all credential configs recursively
ycmd creds . --recursive --build

# Upload all credential configs recursively
ycmd creds . --recursive --upload

# Build and upload all recursively
ycmd creds . --recursive --build --upload
```

Recursive mode finds all subdirectories containing `index.js` files and processes them.

# 📚 API Reference

The package exports functions for programmatic use:

### Core Functions

```typescript
import { build, upload, buildDeep, uploadDeep } from '@ycmd/creds';

// Build credentials for a single directory
await build(serviceDirname, {
  buildDir?: string;
  log?: ILogger;
  force?: boolean;
});

// Upload credentials for a single directory
await upload(serviceDirname, {
  buildDir?: string;
  log?: ILogger;
  force?: boolean;
});

// Build credentials recursively
await buildDeep(dirname, {
  buildDir?: string;
  log?: ILogger;
  force?: boolean;
});

// Upload credentials recursively
await uploadDeep(dirname, {
  buildDir?: string;
  log?: ILogger;
  force?: boolean;
});
```

### Service Creation

```typescript
import { createService } from '@ycmd/creds';

// Create a service instance
const service = await createService(serviceDirname, {
  force?: boolean;
});
```

### Types

```typescript
// Service configuration
type CredsService = {
  projectId?: string;
  projectName?: string;
  projectPath?: string;
  projectCredsUrl?: string;
  token: string;
  server: string;
  force: boolean;
};

// Credential file configuration
type CredsFile = {
  name: string;
  filename: string;
  credType?: 'secret' | 'variable' | 'skip';
  content?: string;
  handler: (fileOptions: any, config: any) => Record<string, any>;
  type?: string;
  format?: string;
};

// Variable configuration
type CredsVariable = string | {
  value: string;
  type?: 'env_var' | 'file';
  protected?: boolean;
  description?: string;
  masked?: boolean;
};

// Main configuration
type CredsConfig = {
  service: {
    serviceName: 'github' | 'gitlab';
    token: string;
    projectPath: string;
    projectName?: string;
    projectId?: string; // Required for GitLab
    server?: string; // Required for GitLab
    projectCredsUrl?: string;
    projectCredsOwner?: string;
  };
  secrets?: Record<string, CredsVariable>;
  variables?: Record<string, CredsVariable>;
  files?: Array<CredsFile> | Record<string, CredsFile>;
  hooks?: Array<any>;
};
```

# 🔧 Configuration

## Configuration File

Create a `config.js` file in your credentials directory:

```javascript
module.exports = {
  service: {
    serviceName: 'github', // or 'gitlab'
    token: 'YOUR_TOKEN',
    projectPath: 'owner/repo',
    // ... other service options
  },
  secrets: {
    // Secret credentials
  },
  variables: {
    // Environment variables
  },
  files: [
    // File-based credentials
  ],
  hooks: [
    // Webhooks (GitLab only)
  ],
};
```

## GitHub Configuration

For GitHub projects:

```javascript
module.exports = {
  service: {
    serviceName: 'github',
    token: process.env.GITHUB_TOKEN,
    projectPath: 'owner/repo',
    projectName: 'My Project',
    projectCredsUrl: 'https://github.com/owner/repo',
    projectCredsOwner: '@owner',
    server: 'api.github.com', // Optional, defaults to api.github.com
  },
  // ... rest of config
};
```

Required fields:
- `serviceName`: Must be `'github'`
- `token`: GitHub personal access token with `repo` and `actions:write` permissions
- `projectPath`: Repository path in format `owner/repo`
- `projectName`: Project name
- `projectCredsUrl`: URL to the repository
- `projectCredsOwner`: Owner username or organization

## GitLab Configuration

For GitLab projects:

```javascript
module.exports = {
  service: {
    serviceName: 'gitlab',
    token: process.env.GITLAB_TOKEN,
    projectId: '123', // Project ID (required)
    projectPath: 'group/project',
    projectName: 'My Project',
    projectCredsUrl: 'https://gitlab.com/group/project',
    projectCredsOwner: '@group',
    server: 'gitlab.com', // GitLab instance URL
  },
  // ... rest of config
};
```

Required fields:
- `serviceName`: Must be `'gitlab'`
- `token`: GitLab personal access token with `api` scope
- `projectId`: GitLab project ID (numeric or string)
- `projectPath`: Project path in format `group/project`
- `server`: GitLab instance URL (e.g., `gitlab.com`, `gitlab.example.com`)
- `projectName`: Project name
- `projectCredsUrl`: URL to the repository
- `projectCredsOwner`: Owner username or group

## Secrets and Variables

### Simple Secrets

```javascript
module.exports = {
  secrets: {
    DATABASE_PASSWORD: 'my-secret-password',
    API_KEY: 'secret-api-key',
  },
};
```

### Advanced Secrets with Options

```javascript
module.exports = {
  secrets: {
    DATABASE_PASSWORD: {
      value: 'my-secret-password',
      protected: true, // Protected branch only (GitLab)
      description: 'Database password',
      masked: true, // Mask in logs (GitLab)
    },
  },
};
```

### Environment Variables

```javascript
module.exports = {
  variables: {
    NODE_ENV: 'production',
    API_URL: {
      value: 'https://api.example.com',
      type: 'env_var', // or 'file' for GitLab
      protected: false,
    },
  },
};
```

## Files Configuration

Files allow you to generate credentials from source files:

```javascript
const path = require('path');

module.exports = {
  files: [
    {
      name: 'service-account',
      filename: 'service-account.json',
      credType: 'secret', // 'secret', 'variable', or 'skip'
      type: 'json', // Output format
      handler: async (fileOptions, config) => {
        // Load and process your source file
        const sourceData = require(path.join(__dirname, 'source.json'));
        return {
          // Transform data
          ...sourceData,
          // Add computed values
        };
      },
    },
    {
      name: 'config',
      filename: 'config.js',
      credType: 'variable',
      type: 'js',
      handler: (fileOptions, config) => ({
        apiUrl: 'https://api.example.com',
        environment: 'production',
      }),
    },
  ],
};
```

File options:
- `name`: Name of the credential (used as key)
- `filename`: Output filename in `build` directory
- `credType`: How to upload (`'secret'`, `'variable'`, or `'skip'`)
- `type`: Output format (`'json'`, `'js'`, `'yaml'`, etc.)
- `handler`: Function that processes the file and returns data

## Hooks Configuration

Webhooks are supported for GitLab only:

```javascript
module.exports = {
  hooks: [
    {
      url: 'https://example.com/webhook',
      push_events: true,
      tag_push_events: true,
      merge_requests_events: true,
      pipeline_events: true,
      job_events: true,
      enable_ssl_verification: true,
    },
  ],
};
```

### Environment Variables

You can use environment variables in your configuration:

```bash
# Set token via environment
GITHUB_TOKEN=your_token ycmd creds . --upload
GITLAB_TOKEN=your_token ycmd creds . --upload
```

### Dependencies

The package requires:

- `ycmd` - Core Ycmd framework
- `@ycmd/run` - Command execution utilities
- `@ycmd/utils` - Utility functions
- `axios` - HTTP client for API requests
- `libsodium-wrappers` - Encryption for GitHub secrets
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
3.  Commit your changes (`git commit -am 'feat(creds): Add some fooBar'`)
4.  Push to the branch (`git push origin feature/fooBar`)
5.  Create a new Pull Request

# 📮 Any questions? Always welcome :)

*   [Email](mailto:hi@isuvorov.com)
*   [LSK.news – Telegram channel](https://t.me/lskjs)
*   [Спроси нас в телеграме ;)](https://t.me/lskjschat)
