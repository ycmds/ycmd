# Ycmd – Spreadsheet

> @ycmd/spreadsheet – Ycmd – Spreadsheet – Download and convert Google Spreadsheets to various formats

[![LSK logo](https://badgen.net/badge/icon/MADE%20BY%20LSK?icon=zeit\&label\&color=red\&labelColor=red)](https://github.com/lskjs)
[![NPM version](https://badgen.net/npm/v/@ycmd/spreadsheet)](https://www.npmjs.com/package/@ycmd/spreadsheet)
[![NPM downloads](https://badgen.net/npm/dt/@ycmd/spreadsheet)](https://www.npmjs.com/package/@ycmd/spreadsheet)
[![NPM Dependency count](https://badgen.net/bundlephobia/dependency-count/@ycmd/spreadsheet)](https://bundlephobia.com/result?p=@ycmd/spreadsheet)
[![Have TypeScript types](https://badgen.net/npm/types/@ycmd/spreadsheet)](https://www.npmjs.com/package/@ycmd/spreadsheet)
[![Have tree shaking](https://badgen.net/bundlephobia/tree-shaking/@ycmd/spreadsheet)](https://bundlephobia.com/result?p=@ycmd/spreadsheet)
[![NPM Package size](https://badgen.net/bundlephobia/minzip/@ycmd/spreadsheet)](https://bundlephobia.com/result?p=@ycmd/spreadsheet)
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
    *   [Output Formats](#output-formats)
    *   [Data Types](#data-types)
    *   [Data Transformation](#data-transformation)
    *   [Configuration](#configuration)
*   [📚 API Reference](#-api-reference)
*   [🔧 Configuration](#-configuration)
*   [📖 License](#-license)
*   [👥 Contributors](#-contributors)
*   [👏 Contributing](#-contributing)
*   [📮 Any questions? Always welcome :)](#-any-questions-always-welcome-)

# ⌨️ Install

```sh
# pnpm
pnpm add @ycmd/spreadsheet

# yarn
yarn add @ycmd/spreadsheet

# npm
npm i @ycmd/spreadsheet
```

# 📖 Features

- 📊 **Google Spreadsheets integration** - Download data from Google Sheets via OAuth2
- 🔄 **Multiple output formats** - Convert to JSON, CSV, YAML, ESM, CJS, ENV, and more
- 🎯 **Flexible data types** - Support for arrays, objects, and nested structures
- 🔧 **Data transformation** - Filter, map, and reduce data with custom functions
- 📝 **Auto-format detection** - Automatically detect output format from file extension
- 🔐 **Secure authentication** - OAuth2 authentication with token caching
- 💻 **TypeScript-first** - Full type definitions included
- 🎨 **Nested field support** - Convert flat structures to nested objects

# 🚀 Usage

## Basic Usage

### Download and Save to File

```bash
# Download spreadsheet and save as JSON
ycmd spreadsheet "https://docs.google.com/spreadsheets/d/SPREADSHEET_ID/edit#gid=0" -o data.json

# Download and save as CSV
ycmd spreadsheet "https://docs.google.com/spreadsheets/d/SPREADSHEET_ID/edit" -o data.csv

# Download and save as YAML
ycmd spreadsheet "https://docs.google.com/spreadsheets/d/SPREADSHEET_ID/edit" -o data.yml

# Output to stdout
ycmd spreadsheet "https://docs.google.com/spreadsheets/d/SPREADSHEET_ID/edit"
```

### Output to Different Formats

```bash
# Explicitly specify format
ycmd spreadsheet "https://docs.google.com/spreadsheets/d/SPREADSHEET_ID/edit" -o data.ts -f esm

# Save as CommonJS module
ycmd spreadsheet "https://docs.google.com/spreadsheets/d/SPREADSHEET_ID/edit" -o data.js -f cjs

# Save as environment variables
ycmd spreadsheet "https://docs.google.com/spreadsheets/d/SPREADSHEET_ID/edit" -o .env -f env
```

## Output Formats

The package supports multiple output formats:

- `json` - JSON format (default)
- `jsonEachRow` - JSON Lines format (one JSON object per line)
- `csv` - Comma-separated values
- `yml` / `yaml` - YAML format
- `esm` - ES Module format
- `cjs` - CommonJS format
- `env` - Environment variables format
- `guess` - Auto-detect from file extension (default)

```bash
# Format is auto-detected from file extension
ycmd spreadsheet "URL" -o data.json    # JSON format
ycmd spreadsheet "URL" -o data.csv     # CSV format
ycmd spreadsheet "URL" -o data.yml     # YAML format

# Or explicitly specify format
ycmd spreadsheet "URL" -o output.txt -f json
```

## Data Types

The package supports different data structure types:

### Objects (default)

First row contains keys, subsequent rows are objects:

```bash
# Convert to array of objects
ycmd spreadsheet "URL" -o data.json -t objects
```

### Array

Raw array of strings (no header row):

```bash
# Convert to array of arrays
ycmd spreadsheet "URL" -o data.json -t array
```

### Object

First row contains keys, second row contains values (single object):

```bash
# Convert to single object
ycmd spreadsheet "URL" -o data.json -t object
```

## Data Transformation

### Filter Data

Filter rows using a custom function:

```bash
# Filter rows where status is 'active'
ycmd spreadsheet "URL" -o data.json --filter "row => row.status === 'active'"
```

### Map Data

Transform each row:

```bash
# Map rows to add computed fields
ycmd spreadsheet "URL" -o data.json --mapper "row => ({ ...row, fullName: row.firstName + ' ' + row.lastName })"
```

### Reduce Data

Aggregate data:

```bash
# Reduce to a single value
ycmd spreadsheet "URL" -o data.json --reduce "rows => rows.reduce((acc, row) => acc + row.value, 0)"
```

### Nested Fields

Convert flat structures to nested objects:

```bash
# Convert "user.name" to nested { user: { name: ... } }
ycmd spreadsheet "URL" -o data.json --nested
```

### Omit Null Fields

Remove null/undefined fields from output:

```bash
# Remove null fields
ycmd spreadsheet "URL" -o data.json --omitNull
```

## Configuration

### Google OAuth2 Setup

1. **Create OAuth2 credentials** in Google Cloud Console:
   - Go to [Google Cloud Console](https://console.cloud.google.com/)
   - Create a new project or select existing
   - Enable Google Sheets API and Google Drive API
   - Create OAuth 2.0 Client ID for Desktop application
   - Download credentials JSON

2. **Configure credentials** in `.ycmd.config.json` or `.ycmd.config.js`:

```json
{
  "ycmd": {
    "spreadsheet": {
      "app": {
        "client_id": "YOUR_CLIENT_ID",
        "project_id": "YOUR_PROJECT_ID",
        "auth_uri": "https://accounts.google.com/o/oauth2/auth",
        "token_uri": "https://oauth2.googleapis.com/token",
        "auth_provider_x509_cert_url": "https://www.googleapis.com/oauth2/v1/certs",
        "client_secret": "YOUR_CLIENT_SECRET",
        "redirect_uris": ["urn:ietf:wg:oauth:2.0:oob"]
      }
    }
  }
}
```

3. **First-time authentication**:
   - Run the command - it will prompt for authorization
   - Visit the provided URL and authorize the application
   - Copy the authorization code and paste it
   - The token will be saved automatically

### Command Options

| Option | Alias | Description | Default |
|--------|-------|-------------|---------|
| `--out` | `-o` | Path to output file (use `STDOUT` for console output) | `STDOUT` |
| `--format` | `-f` | Output format: `json`, `csv`, `yml`, `esm`, `cjs`, `env`, `guess` | `guess` |
| `--type` | `-t` | Data type: `array`, `objects`, `object` | `objects` |
| `--nested` | `-n` | Enable nested field conversion | `false` |
| `--filter` | `-l` | Filter function (JavaScript expression) | - |
| `--mapper` | `-m` | Mapper function (JavaScript expression) | - |
| `--reduce` | `-r` | Reduce function (JavaScript expression) | - |
| `--omitNull` | - | Remove null/undefined fields | `false` |
| `--footer` | - | Footer note in generated file | - |

# 📚 API Reference

The package exports functions for programmatic use:

### `downloadAndSave`

Download spreadsheet and save to file:

```typescript
import { downloadAndSave } from '@ycmd/spreadsheet';

await downloadAndSave(
  'https://docs.google.com/spreadsheets/d/SPREADSHEET_ID/edit#gid=0',
  {
    out: 'data.json',
    format: 'json',
    type: 'objects',
    nested: false,
    filter: (row) => !!row,
    mapper: (row) => row,
    reduce: (rows) => rows,
    omitNull: false,
    footer: 'Generated by ycmd spreadsheet',
  },
  { cwd: process.cwd(), log: console }
);
```

### `getSpreadsheetJson`

Get spreadsheet data as JSON:

```typescript
import { getSpreadsheetJson } from '@ycmd/spreadsheet';

const data = await getSpreadsheetJson(url, {
  columns: true,
  type: 'objects',
  nested: false,
  filter: (row) => !!row,
  mapper: (row) => row,
  reduce: (rows) => rows,
  omitNull: false,
});
```

### `auth` / `authOnce`

Authenticate with Google OAuth2:

```typescript
import { auth, authOnce } from '@ycmd/spreadsheet';

// Authenticate (may prompt for user interaction)
const oauth2Client = await auth();

// Authenticate with caching (reuses token for 1 minute)
const oauth2Client = await authOnce();
```

### `loadConfig`

Load configuration:

```typescript
import { loadConfig } from '@ycmd/spreadsheet';

const { path, config } = await loadConfig();
```

# 🔧 Configuration

Configuration can be provided through:

1. **Config files** - `.ycmd.config.json` or `.ycmd.config.js` in project root
2. **Package.json** - `ycmd.spreadsheet` section
3. **Environment variables** - `YCMD_*` prefixed variables

### Config File Structure

```json
{
  "ycmd": {
    "spreadsheet": {
      "app": {
        "client_id": "YOUR_CLIENT_ID",
        "project_id": "YOUR_PROJECT_ID",
        "auth_uri": "https://accounts.google.com/o/oauth2/auth",
        "token_uri": "https://oauth2.googleapis.com/token",
        "auth_provider_x509_cert_url": "https://www.googleapis.com/oauth2/v1/certs",
        "client_secret": "YOUR_CLIENT_SECRET",
        "redirect_uris": ["urn:ietf:wg:oauth:2.0:oob"]
      },
      "token": {
        "access_token": "YOUR_ACCESS_TOKEN",
        "refresh_token": "YOUR_REFRESH_TOKEN",
        "scope": "https://www.googleapis.com/auth/drive.readonly https://www.googleapis.com/auth/spreadsheets.readonly",
        "token_type": "Bearer",
        "expiry_date": 1234567890
      }
    }
  }
}
```

### Dependencies

The package requires:

- `@ycmd/run` - Command execution utilities
- `@ycmd/utils` - Utility functions
- `googleapis` - Google APIs client
- `google-auth-library` - Google OAuth2 authentication
- `csv-parse` - CSV parsing
- `json-2-csv` - CSV conversion
- `dot-object` - Nested object conversion
- `@lsk4/stringify` - File format conversion

### Required Google APIs

- Google Sheets API (read-only)
- Google Drive API (read-only)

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
3.  Commit your changes (`git commit -am 'feat(spreadsheet): Add some fooBar'`)
4.  Push to the branch (`git push origin feature/fooBar`)
5.  Create a new Pull Request

# 📮 Any questions? Always welcome :)

*   [Email](mailto:hi@isuvorov.com)
*   [LSK.news – Telegram channel](https://t.me/lskjs)
*   [Спроси нас в телеграме ;)](https://t.me/lskjschat)
