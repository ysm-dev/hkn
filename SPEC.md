# hkn - Hacker News CLI for Agents

> Agent-first CLI for interacting with Hacker News

## Overview

`hkn` is a cross-platform CLI tool that enables AI agents to interact with Hacker News programmatically. It supports **all operations available through the browser** (feature parity), including reading posts/comments, authentication, posting, commenting, upvoting, and more.

**Key Principles:**
- Zero-config, great defaults
- Agent-first UX (no interactive mode)
- Verb-first command interface
- JSON output by default (minified for agents)
- Secure credential handling (agents never see plaintext credentials)
- Feature parity: if user can do it in browser, CLI can do it

---

## Technology Stack

| Component | Technology |
|-----------|------------|
| Language | TypeScript (`@typescript/native-preview`) |
| Runtime | Bun |
| CLI Framework | [citty](https://github.com/unjs/citty) |
| HTTP Client | [ofetch](https://github.com/unjs/ofetch) v2.0.0-alpha.3 |
| Validation | Zod + zod-validation-error |
| Logger | consola |
| Config Paths | env-paths (XDG-compliant) |
| Linting | Biome v2 |
| Dead Code | knip |
| Testing | Bun native test (E2E with real HN API) |

---

## Project Structure

### Monorepo Layout (Biome-style)

```
hkn/
├── packages/
│   ├── hkn/                      # Core package (main entry)
│   │   ├── src/
│   │   │   ├── commands/         # CLI commands
│   │   │   │   ├── auth/
│   │   │   │   ├── read/
│   │   │   │   ├── create/
│   │   │   │   ├── actions/
│   │   │   │   ├── search/
│   │   │   │   ├── settings/
│   │   │   │   ├── profile/
│   │   │   │   └── config/
│   │   │   ├── api/              # API clients
│   │   │   │   ├── firebase.ts   # HN Firebase API (read)
│   │   │   │   ├── algolia.ts    # Algolia search API
│   │   │   │   └── browser.ts    # Browser-mimic API (mutations)
│   │   │   ├── auth/             # Authentication logic
│   │   │   │   ├── encryption.ts
│   │   │   │   ├── session.ts
│   │   │   │   └── credentials.ts
│   │   │   ├── utils/            # Utilities
│   │   │   └── index.ts
│   │   └── package.json
│   ├── @hkn/cli-darwin-arm64/    # macOS ARM64 binary
│   ├── @hkn/cli-darwin-x64/      # macOS x64 binary
│   ├── @hkn/cli-linux-arm64/     # Linux ARM64 binary
│   ├── @hkn/cli-linux-x64/       # Linux x64 binary
│   └── @hkn/cli-win-x64/         # Windows x64 binary
├── bun.lockb
├── bunfig.toml
├── biome.json
├── package.json
├── tsconfig.json
└── CHANGELOG.md
```

### Package Manager
- **bun workspaces** for monorepo management
- Platform binaries as `optionalDependencies` in main `hkn` package

---

## CLI Command Reference

### Command Syntax

```
hkn <verb> [noun] [arguments] [flags]
```

### Global Flags

| Flag | Short | Description | Env Var |
|------|-------|-------------|---------|
| `--json` | `-j` | Force JSON output (default) | - |
| `--pretty` | `-p` | Pretty-print JSON output | `HKN_PRETTY` |
| `--quiet` | `-q` | Suppress non-essential output | `HKN_QUIET` |
| `--verbose` | `-v` | Show debug information | `HKN_VERBOSE` |
| `--config` | `-c` | Config file path | `HKN_CONFIG` |
| `--session` | `-s` | Session handle to use | `HKN_SESSION` |
| `--profile` | `-P` | Account profile name | `HKN_PROFILE` |
| `--timeout` | `-t` | Request timeout (seconds) | `HKN_TIMEOUT` |
| `--no-color` | - | Disable colored output | `NO_COLOR` |
| `--dry-run` | `-n` | Show what would happen without executing | - |
| `--version` | `-V` | Show version | - |
| `--help` | `-h` | Show help | - |

---

## Authentication Commands

### `hkn auth setup`
Interactive setup for storing credentials (user-only, not for agents).

```bash
hkn auth setup [--profile=<name>]
# Prompts for: username, password, master password
# Stores encrypted credentials in XDG config directory
```

### `hkn auth signup`
Create a new Hacker News account (interactive, user-only).

```bash
hkn auth signup
# Prompts for: username, password
# Creates account on HN, then runs auth setup flow
```

### `hkn auth change-password`
Change HN account password (requires authentication).

```bash
hkn auth change-password
# Prompts for: current password, new password
# Updates password on HN and in local encrypted storage
```

### `hkn login`
Non-interactive login using stored credentials.

```bash
hkn login [--profile=<name>]
```

**Output:**
```json
{"sessionId":"abc123","expiresAt":1234567890}
```

### `hkn logout`
Clear current session.

```bash
hkn logout [--clear-credentials]
```

| Flag | Short | Description |
|------|-------|-------------|
| `--clear-credentials` | `-C` | Also remove stored encrypted credentials |

### `hkn whoami`
Show current logged-in user profile.

```bash
hkn whoami
```

**Output:**
```json
{"id":"username","karma":1234,"created":1234567890,"about":"Bio text"}
```

---

## Read Commands

### `hkn read posts`
List stories by category.

```bash
hkn read posts [--type=<type>] [--limit=<n>]
```

| Flag | Short | Default | Description |
|------|-------|---------|-------------|
| `--type` | `-T` | `top` | Category: `top`, `new`, `best`, `ask`, `show`, `job` |
| `--limit` | `-l` | `30` | Number of items to return |

**Output:**
```json
{
  "data": [
    {"id":123,"title":"...","url":"...","by":"user","score":100,"time":1234567890,"descendants":50}
  ],
  "cursor": "abc123",
  "hasMore": true
}
```

### `hkn read item`
Get a single item by ID.

```bash
hkn read item <id> [--with-parents]
```

| Flag | Short | Description |
|------|-------|-------------|
| `--with-parents` | `-W` | Include parent chain for comments |

### `hkn read comments`
Get comments for a story (flattened array with parent references).

```bash
hkn read comments <story-id> [--limit=<n>]
```

**Output:**
```json
{
  "data": [
    {"id":456,"parentId":123,"by":"user","text":"Comment text (plain text)","time":1234567890,"kids":[789]}
  ],
  "cursor": "def456",
  "hasMore": true
}
```

### `hkn read user`
Get user profile.

```bash
hkn read user <username>
```

### `hkn read submissions`
Get user's submitted stories.

```bash
hkn read submissions <username> [--limit=<n>]
```

### `hkn read threads`
Get user's comment threads.

```bash
hkn read threads <username> [--limit=<n>]
```

### `hkn read favorites`
Get user's favorited items (requires authentication for own favorites).

```bash
hkn read favorites <username> [--limit=<n>]
```

---

## Create Commands

### `hkn create post`
Create a new post/story.

```bash
hkn create post --type=<type> --title="<title>" [--url="<url>"] [--text="<text>"]
```

| Flag | Short | Required | Description |
|------|-------|----------|-------------|
| `--type` | `-T` | Yes | Post type: `story`, `ask`, `show` |
| `--title` | `-t` | Yes | Post title |
| `--url` | `-u` | story/show | URL for link posts (validated format) |
| `--text` | `-x` | ask | Text content for Ask HN |

### `hkn create poll`
Create a new poll.

```bash
hkn create poll --title="<title>" --option="<opt1>" --option="<opt2>" [--option="<optN>"]
```

| Flag | Short | Required | Description |
|------|-------|----------|-------------|
| `--title` | `-t` | Yes | Poll title |
| `--option` | `-o` | Yes (2+) | Poll option (repeatable) |

### `hkn reply`
Reply to an item (comment).

```bash
hkn reply <parent-id> --text="<text>"
```

| Flag | Short | Required | Description |
|------|-------|----------|-------------|
| `--text` | `-x` | Yes | Comment text |

---

## Edit/Delete Commands

### `hkn edit`
Edit a post or comment (within HN's time window).

```bash
hkn edit <item-id> --text="<new-text>"
```

| Flag | Short | Required | Description |
|------|-------|----------|-------------|
| `--text` | `-x` | Yes | New text content |
| `--title` | `-t` | No | New title (for posts only) |

**Note:** HN allows editing within a limited time window after posting.

### `hkn delete`
Delete a post or comment (within HN's time window).

```bash
hkn delete <item-id>
```

**Note:** HN allows deletion within a limited time window. Deletion is for things that shouldn't have been submitted in the first place.

---

## Action Commands

### `hkn upvote`
Upvote an item.

```bash
hkn upvote <item-id>
```

### `hkn downvote`
Downvote a comment (requires karma threshold, not available on direct replies).

```bash
hkn downvote <item-id>
```

**Note:** HN rules apply - downvotes only work on comments (not stories), require sufficient karma, and are not allowed on direct replies to your own comments. The CLI lets HN enforce these rules.

### `hkn unvote`
Remove vote from an item.

```bash
hkn unvote <item-id>
```

### `hkn favorite`
Add item to favorites.

```bash
hkn favorite <item-id>
```

### `hkn unfavorite`
Remove item from favorites.

```bash
hkn unfavorite <item-id>
```

### `hkn hide`
Hide a story from your view.

```bash
hkn hide <item-id>
```

### `hkn unhide`
Unhide a previously hidden story.

```bash
hkn unhide <item-id>
```

### `hkn flag`
Flag an item as inappropriate.

```bash
hkn flag <item-id>
```

### `hkn unflag`
Remove flag from an item.

```bash
hkn unflag <item-id>
```

### `hkn vouch`
Vouch for a dead post to help restore it.

```bash
hkn vouch <item-id>
```

**Note:** Requires karma threshold. When enough users vouch for a dead post, it gets restored.

---

## Search Command

### `hkn search`
Search HN via Algolia API.

```bash
hkn search "<query>" [options]
```

| Flag | Short | Default | Description |
|------|-------|---------|-------------|
| `--type` | `-T` | `all` | Filter: `all`, `story`, `comment` |
| `--by` | `-b` | - | Filter by author username |
| `--date-from` | `-f` | - | Start date (ISO 8601 or Unix timestamp) |
| `--date-to` | `-e` | - | End date (ISO 8601 or Unix timestamp) |
| `--points-min` | `-m` | - | Minimum points/score |
| `--sort` | `-S` | `relevance` | Sort: `relevance`, `date` |
| `--limit` | `-l` | `30` | Number of results |

---

## Settings Commands

### `hkn settings`
Manage HN user settings (showdead, noprocrast, delay, etc.).

```bash
hkn settings list                    # List all HN user settings
hkn settings get <key>               # Get a setting value
hkn settings set <key> <value>       # Set a setting value
```

**Available Settings:**

| Setting | Type | Description |
|---------|------|-------------|
| `showdead` | boolean | Show dead/killed posts |
| `noprocrast` | boolean | Enable procrastination protection |
| `maxvisit` | number | Max minutes per visit (with noprocrast) |
| `minaway` | number | Min minutes between visits (with noprocrast) |
| `delay` | number | Minutes before comments appear (0-10) |

---

## Profile Commands

### `hkn profile update`
Update your HN profile (about/bio).

```bash
hkn profile update --about="<bio>"
```

| Flag | Short | Required | Description |
|------|-------|----------|-------------|
| `--about` | `-a` | Yes | New about/bio text |

---

## Utility Commands

### `hkn status`
Show session status, config paths, version, and HN API connectivity.

```bash
hkn status
```

**Output:**
```json
{
  "version": "1.0.0",
  "authenticated": true,
  "user": "username",
  "profile": "default",
  "sessionValid": true,
  "configPath": "/home/user/.config/hkn",
  "hnApiStatus": "ok",
  "updateAvailable": "1.1.0"
}
```

### `hkn config`
Manage CLI configuration.

```bash
hkn config list              # List all config values
hkn config get <key>         # Get a config value
hkn config set <key> <value> # Set a config value
hkn config path              # Show config file path
```

### `hkn completions`
Generate shell completions.

```bash
hkn completions <shell>      # bash, zsh, or fish
```

### `hkn update`
Check for and install updates.

```bash
hkn update [--check]
```

| Flag | Short | Description |
|------|-------|-------------|
| `--check` | `-c` | Only check for updates, don't install |

---

## Output Format

### Success Response

```json
{
  "data": [...],
  "cursor": "next_page_cursor",
  "hasMore": true
}
```

For single items, `data` contains the item object directly (not wrapped in array).

### Error Response (to stderr)

Errors follow best practices: include what went wrong, where, why, and how to fix it.

```json
{
  "error": "Human-readable error message",
  "code": "ERROR_CODE",
  "hint": "How to fix this issue",
  "originalError": "Original error from HN if available"
}
```

### Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | General error |
| 2 | Authentication error |
| 3 | Rate limited |
| 4 | Not found |
| 5 | Validation error |
| 6 | Service unavailable (HN down) |

### Data Formats

- **Timestamps**: Unix timestamp (seconds since epoch)
- **Text Content**: HTML stripped to plain text (JSON-first output)
- **Comments**: Flattened array with `parentId` field (not nested tree)
- **Deleted Items**: Included with `deleted: true` or `dead: true` flags
- **Polls**: Returned with `options` array embedded (auto-assembled from parts)

---

## Authentication & Security

### Credential Storage

- **Encryption**: AES-256-GCM with PBKDF2 key derivation
- **Salt**: Per-profile (each profile has its own salt for isolation)
- **Master Password**: Minimum 8 characters
- **Storage Location**: XDG-compliant directory via env-paths
- **Config Directory**: Auto-created silently on first use

### Security Model

1. **User runs `hkn auth setup`** (interactive)
   - Prompts for HN username/password
   - Prompts for master password
   - Encrypts and stores credentials with per-profile salt

2. **Agent runs `hkn login`** (non-interactive)
   - Requires `HKN_MASTER_PASSWORD` env var
   - Decrypts credentials, logs into HN
   - Returns opaque session handle (not raw cookie)

3. **Agent uses session handle** for subsequent operations
   - Agent never sees plaintext credentials or raw cookies
   - Session auto-refreshes on expiry using stored credentials

### Multi-Profile Support

```bash
hkn auth setup --profile=work
hkn login --profile=work
hkn read posts --profile=work
```

---

## API Implementation

### HTTP Client Configuration

- **Base Instance**: Configured ofetch instance with defaults (timeout, retry, headers)
- **User-Agent**: Fixed modern Chrome user-agent string for browser mimicry
- **Timeout**: Configurable, default 30 seconds
- **Retry**: 3 attempts with exponential backoff for network errors

### Read Operations (HN Firebase API)

Base URL: `https://hacker-news.firebaseio.com/v0/`

| Endpoint | CLI Command |
|----------|-------------|
| `/item/<id>.json` | `hkn read item <id>` |
| `/user/<id>.json` | `hkn read user <username>` |
| `/topstories.json` | `hkn read posts --type=top` |
| `/newstories.json` | `hkn read posts --type=new` |
| `/beststories.json` | `hkn read posts --type=best` |
| `/askstories.json` | `hkn read posts --type=ask` |
| `/showstories.json` | `hkn read posts --type=show` |
| `/jobstories.json` | `hkn read posts --type=job` |

- Auto-fetch full item details (batch parallel requests)
- Default concurrency: 10 parallel requests (configurable via `HKN_CONCURRENCY`)

### Search Operations (Algolia API)

Base URL: `https://hn.algolia.com/api/v1/`

- Regular search endpoint (not instant)
- Full filter support

### Mutation Operations (Browser Mimic)

For operations without official API (post, comment, upvote, etc.):

1. Fetch page to obtain CSRF token (auto-fetch before each mutation)
2. Apply smart delay (1-3 seconds random between mutations)
3. Submit form data mimicking browser
4. Use browser-like User-Agent header (fixed modern Chrome UA)

### Error Handling

- **Network Errors**: Retry up to 3 times with exponential backoff
- **Rate Limiting**: Return error with `retryAfter` hint (code: `RATE_LIMITED`)
- **Session Expiry**: Auto-relogin using stored credentials, then retry
- **HN Down**: Return `SERVICE_UNAVAILABLE` error with retry suggestion

---

## Configuration

### Config File (`config.json`)

Location: `~/.config/hkn/config.json` (Linux/macOS) or `%APPDATA%\hkn\config.json` (Windows)

```json
{
  "defaultProfile": "default",
  "timeout": 30,
  "concurrency": 10,
  "defaultLimit": 30,
  "checkUpdates": true
}
```

### Environment Variables

All flags can be configured via `HKN_*` environment variables:

| Variable | Description |
|----------|-------------|
| `HKN_MASTER_PASSWORD` | Master password for credential decryption |
| `HKN_PROFILE` | Default profile to use |
| `HKN_TIMEOUT` | Request timeout in seconds |
| `HKN_CONCURRENCY` | Max parallel requests |
| `HKN_PRETTY` | Enable pretty-print (`1` or `true`) |
| `HKN_QUIET` | Suppress non-essential output |
| `HKN_VERBOSE` | Enable debug output |

---

## Distribution

### npm

```bash
# Package name: hkn
bun add -g hkn
# or
npm install -g hkn
```

Platform binaries are installed automatically via `optionalDependencies`.

### Homebrew

```bash
brew tap <org>/hkn
brew install hkn
```

Custom tap repository: `homebrew-hkn`

### Binary Downloads

Pre-compiled binaries via GitHub Releases:
- `hkn-darwin-arm64` (macOS Apple Silicon)
- `hkn-darwin-x64` (macOS Intel)
- `hkn-linux-arm64` (Linux ARM64)
- `hkn-linux-x64` (Linux x64)
- `hkn-win-x64.exe` (Windows x64)

Built with `bun compile`.

---

## Development

### TypeScript Configuration

```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true
  }
}
```

### Code Style

- Follow TypeScript best practices
- camelCase for variables/functions
- PascalCase for types/interfaces
- kebab-case for file names
- Biome v2 for formatting and linting
- knip for dead code detection

### Code Conventions

- **1 function = 1 file**: Each function gets its own file
- **Max 200 lines per file**: Strict rule, no exceptions
- **Co-location**: Place functions/variables as close to where they're used as possible
- **Package installation**: Always use `bun i <package>`, never manually edit package.json

### Testing

- **Framework**: Bun native test
- **Strategy**: E2E with real HN API
- **Test Account**: Dedicated HN test account (kept permanently)
- **Cleanup**: Delete test posts/comments after tests (account persists)

### CI/CD (GitHub Actions)

- **On PR**: Test, lint, type check
- **On Release**: Build binaries, publish to npm, update Homebrew tap

---

## Versioning

- **Scheme**: Semantic Versioning (SemVer)
- **Changelog**: `CHANGELOG.md` following Keep a Changelog format
- **Update Check**: CLI checks for updates weekly, shows notice if outdated

---

## STDIN Support

Support NDJSON input for batch operations (auto-detected, no flag required):

```bash
echo '{"id":123}' | hkn upvote
cat item-ids.ndjson | hkn read item
```

When stdin has data, CLI automatically reads from it.

---

## Default Behavior (`hkn` with no args)

Shows help with common examples:

```
hkn - Hacker News CLI for Agents

Usage: hkn <command> [options]

Commands:
  auth      Authentication (setup, signup, login, logout)
  read      Read posts, comments, users
  create    Create posts, polls
  reply     Reply to an item
  edit      Edit a post or comment
  delete    Delete a post or comment
  upvote    Upvote an item
  downvote  Downvote a comment
  favorite  Add to favorites
  hide      Hide a story
  flag      Flag an item
  vouch     Vouch for a dead post
  search    Search HN via Algolia
  settings  Manage HN user settings
  profile   Update profile
  config    Manage CLI configuration
  status    Show status and connectivity

Examples:
  hkn read posts --type=top --limit=10
  hkn read item 12345
  hkn search "TypeScript" --type=story --sort=date
  hkn reply 12345 --text="Great post!"
  hkn upvote 12345

Run 'hkn <command> --help' for more information.
```

---

## Complete Command Reference

| Command | Description | Auth Required |
|---------|-------------|---------------|
| `hkn auth setup` | Store credentials (interactive) | No |
| `hkn auth signup` | Create HN account (interactive) | No |
| `hkn auth change-password` | Change password | Yes |
| `hkn login` | Login with stored credentials | No |
| `hkn logout` | Clear session | No |
| `hkn whoami` | Show current user | Yes |
| `hkn read posts` | List stories | No |
| `hkn read item <id>` | Get single item | No |
| `hkn read comments <id>` | Get comment tree | No |
| `hkn read user <name>` | Get user profile | No |
| `hkn read submissions <name>` | Get user's posts | No |
| `hkn read threads <name>` | Get user's comments | No |
| `hkn read favorites <name>` | Get user's favorites | Partial |
| `hkn create post` | Create post | Yes |
| `hkn create poll` | Create poll | Yes |
| `hkn reply <id>` | Reply to item | Yes |
| `hkn edit <id>` | Edit post/comment | Yes |
| `hkn delete <id>` | Delete post/comment | Yes |
| `hkn upvote <id>` | Upvote | Yes |
| `hkn downvote <id>` | Downvote comment | Yes |
| `hkn unvote <id>` | Remove vote | Yes |
| `hkn favorite <id>` | Add to favorites | Yes |
| `hkn unfavorite <id>` | Remove from favorites | Yes |
| `hkn hide <id>` | Hide story | Yes |
| `hkn unhide <id>` | Unhide story | Yes |
| `hkn flag <id>` | Flag item | Yes |
| `hkn unflag <id>` | Unflag item | Yes |
| `hkn vouch <id>` | Vouch for dead post | Yes |
| `hkn search` | Search HN | No |
| `hkn settings list/get/set` | HN user settings | Yes |
| `hkn profile update` | Update profile | Yes |
| `hkn config list/get/set/path` | CLI configuration | No |
| `hkn status` | Show status | No |
| `hkn completions` | Shell completions | No |
| `hkn update` | Check/install updates | No |

---

## License

MIT
