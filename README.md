<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/dark_mode_logo.png">
  <source media="(prefers-color-scheme: light)" srcset="img/light_mode_logo.png">
  <img alt="Pixee Logo" src="https://github.com/pixee/pixee-cli/raw/main/img/light_mode_logo.png">
</picture>

# Pixee CLI

**Meet your autonomous product security engineer.** Pixee is the agentic AppSec platform that turns
scanner noise into validated, prioritized risk and writes fixes as your developers would — ending the
security backlog instead of growing it. Learn more at [pixee.ai](https://pixee.ai).

This repository distributes `pixee`, the official command-line interface for the Pixee platform. It
is intended for Pixee customers and gives authenticated access to the Pixee REST API through dedicated
subcommands and a generic `pixee api` passthrough, and ships as an installable coding-agent plugin so
tools like GitHub Copilot, VS Code, Cursor, Claude Code, OpenAI Codex, and Devin can drive it natively.

## Install

### Homebrew (macOS and Linux)

```bash
brew install pixee/tap/pixee
```

### Direct download

Pre-compiled binaries for `linux-x64`, `darwin-arm64`, and `windows-x64` are published as
assets on each [GitHub Release](https://github.com/pixee/pixee-cli/releases/latest). Download the archive
for your platform, extract the `pixee` binary, and place it on your `PATH`.

### Verifying your download

Each release publishes a `SHA256SUMS` manifest listing the checksum of every archive. Download it into the
same directory as your archive, then confirm the archive matches its published checksum:

```bash
# Linux
sha256sum --ignore-missing -c SHA256SUMS

# macOS
shasum -a 256 --ignore-missing -c SHA256SUMS
```

`--ignore-missing` checks only the archives you actually downloaded; a line ending in `OK` confirms a match.

## Getting started

```bash
# Log in as yourself; opens your browser to sign in through your identity provider
pixee auth login --server https://pixee.example.com

# Send an authenticated request to any Pixee REST API endpoint
pixee api /api/v1/repositories --paginate

# List workflows configured for a repository
pixee workflow list --repo my-repo
```

Logging in this way gives you a short-lived token that identifies **you**, so your
actions are attributable and your permissions come from your identity provider.

For CI and other unattended contexts, where nobody can approve a browser prompt,
use your deployment's shared API key instead. Read it from stdin rather than
passing it inline, so it stays out of your shell history:

```bash
echo -n "$PIXEE_TOKEN" | pixee auth login --server https://pixee.example.com --token -
```

Working with more than one deployment? `pixee auth use <server>` sets the one
later commands target, and `pixee auth status` shows every session you hold.

Run `pixee --help` to see every subcommand.

## TLS configuration

To point `pixee` at a Pixee Enterprise Server with a privately signed certificate, configure trust through one of the
options below. `pixee` verifies certificates against its bundled Mozilla CA list, not the operating system's trust
store, so installing the CA in your OS keychain alone won't make the connection succeed.

### Add the internal CA to `pixee`'s trust set (recommended)

Set `NODE_EXTRA_CA_CERTS` to a PEM file containing the chain. Verification still happens; only your specific CA is
added to the trust set, so the bearer token stays protected from passive eavesdroppers and on-path attackers.

```sh
NODE_EXTRA_CA_CERTS=/etc/ssl/internal-ca.pem pixee --server https://pixee.internal scan list
```

For a persistent setup, export the variable from your shell profile or set it in your deployment environment (CI
variable, container env, Kubernetes secret, etc.).

### Disable verification (last resort)

If you genuinely cannot obtain the CA chain (short-lived sandbox, one-off connectivity check, ephemeral CI container
with no way to mount a PEM), pass `--insecure` or set `PIXEE_INSECURE_TLS=true` to skip certificate verification
entirely. A warning prints to stderr on every invocation so the choice stays visible in CI logs.

```sh
pixee --insecure --server https://pixee.internal scan list
PIXEE_INSECURE_TLS=true pixee --server https://pixee.internal scan list
```

Avoid this in production: with verification off, anyone who can intercept the connection can read your bearer token
and act as you against the API. Treat any persistent CI usage as a bug to come back and fix once the CA is available.

### Reference

See [Bun's `tls.getCACertificates`](https://bun.com/reference/node/tls/getCACertificates) for the full chain loading
order (bundled Mozilla CAs → system keychain when `NODE_USE_SYSTEM_CA=1` → `NODE_EXTRA_CA_CERTS` extras) and
[Node's `NODE_EXTRA_CA_CERTS` docs](https://nodejs.org/api/cli.html#node_extra_ca_certsfile) for the env-var contract
Bun inherits.

## Coding agent plugin

The Pixee CLI ships as an installable plugin bundling the skills under [`skills/`](./skills/), which
teach coding agents how to drive the CLI and are licensed separately under the Apache License, Version
2.0. Two manifests describe the same plugin, since the ecosystem hasn't converged on one format yet:

- [`plugin.json`](./plugin.json) at the repo root — the [Agent Plugins](https://agent-plugins.org)
  standard, read by VS Code and Cursor.
- [`.claude-plugin/`](./.claude-plugin/) — Claude Code's plugin format, also read by GitHub Copilot CLI,
  OpenAI Codex CLI, and Devin. Its marketplace is named `pixee`, not `pixee-cli`, so future Pixee plugins can
  join the same marketplace without a naming collision.

Pick the section for your agent below. All of them install the same 15 skills.

### GitHub Copilot CLI

```bash
copilot plugin marketplace add pixee/pixee-cli
copilot plugin install pixee-cli@pixee
```

### VS Code (GitHub Copilot Chat)

Register this repo as a plugin marketplace in your `settings.json`:

```jsonc
"chat.plugins.enabled": true,
"chat.plugins.marketplaces": ["pixee/pixee-cli"]
```

Then search `@agentPlugins` in the Extensions view and install `pixee-cli`.

### Cursor

From the Cursor dashboard: **Plugins → Team Marketplaces → Add Marketplace → Import from Repo**, pointing
at `pixee/pixee-cli`. Cursor loads Agent Plugins-spec plugins without changes.

### Claude Code

```bash
claude plugin marketplace add pixee/pixee-cli
claude plugin install pixee-cli@pixee
```

### OpenAI Codex CLI

```bash
codex plugin marketplace add pixee/pixee-cli
codex plugin add pixee-cli@pixee
```

Requires Codex CLI 0.147.0 or later — earlier versions don't support portable Agent Plugin installs.

### Devin

```bash
devin plugins install pixee/pixee-cli
```

Or from the Devin web app: **Customize → Plugins → Add plugin → From repository**, entering
`pixee/pixee-cli`. Devin reads the Claude Code manifest without changes and exposes the skills as
`/pixee-cli:<skill>`. Cloud sessions also need the `pixee` binary and your deployment's API key in the
Devin environment, so install the `linux-x64` release in your environment setup and log in with
`--token -` from a Devin secret.

### `npx skills` (fallback)

Tools that don't yet support either plugin format can install the underlying
[skills.sh](https://skills.sh)-formatted skills directly. This method only installs `SKILL.md` files — it
skips whatever else a plugin bundles (agents, hooks, MCP servers) and won't stay in sync with the
marketplace listings above, so prefer a plugin install method when your agent supports one.

Install every skill at once:

```bash
npx skills add pixee/pixee-cli --all
```

Omitting `--all` opens an interactive picker so you can choose which skills to install. Or add
individual skills directly with `npx skills add pixee/pixee-cli --skill <name>`:

- [`pixee-shared`](./skills/pixee-shared/SKILL.md) — global flags, exit codes, error handling.
  Prerequisite for the others.
- [`pixee-auth`](./skills/pixee-auth/SKILL.md): `pixee auth login/use/token/status/logout`,
  per-user device-flow login or the deployment's shared API key, bearer tokens for the REST API
  and the observability endpoints, credential precedence, and fixing exit-code-2 failures.
- [`pixee-api`](./skills/pixee-api/SKILL.md) — the `pixee api` escape hatch and HAL discovery.
- [`pixee-preferences`](./skills/pixee-preferences/SKILL.md) — read and write Pixee preferences at
  the organization, project, and repository levels, preview the effective preferences a
  repository's analysis receives, and choose when short policy belongs in preferences rather than
  coding guidelines.
- [`pixee-coding-guidelines`](./skills/pixee-coding-guidelines/SKILL.md) — list Pixee organization
  coding-guidelines documents, and choose when long standards belong there rather than in
  preferences.
- [`pixee-repo`](./skills/pixee-repo/SKILL.md) — `pixee repo list`, `view`, `create`, `delete`,
  `integration create` and `delete` for repository integration mappings, and the shared `--repo`
  resolution protocol.
- [`pixee-scan`](./skills/pixee-scan/SKILL.md) — `pixee scan list`, `view`, `analyze`, `cancel`,
  `create`, and `delete`, with filters for repository, branch, detector tool, and analysis state.
- [`pixee-scale`](./skills/pixee-scale/SKILL.md) — `pixee scale list` and `view` for the
  per-detector severity scales scans are normalized against.
- [`pixee-integration`](./skills/pixee-integration/SKILL.md) — `pixee integration list`, `view`,
  `create`, `update`, and `delete` to discover and manage the scanner connections consumed by
  `pixee scan create --integration-id`.
- [`pixee-migrate-repo-integrations`](./skills/pixee-migrate-repo-integrations/SKILL.md) — migrate
  repositories from one scanner integration to another by re-pointing their mappings, with an
  approval gate, per-repository verification, rollback, and a final audit.
- [`pixee-analysis`](./skills/pixee-analysis/SKILL.md) — `pixee analysis list` (with filters for
  repo, branch, state, tool, and updated-at window), `pixee analysis view` with `--watch`
  polling until terminal state, and `pixee analysis delete`.
- [`pixee-finding`](./skills/pixee-finding/SKILL.md) — `pixee finding list` (with `--stats` and
  filters across triage, fix, sca) and `pixee finding view`, scoped to a scan with per-finding
  analysis results inlined.
- [`pixee-patch`](./skills/pixee-patch/SKILL.md) — `pixee patch list` and `view` for the patches
  Pixee generates from fix results, filterable by scan, finding, repository, and state.
- [`pixee-workflow`](./skills/pixee-workflow/SKILL.md) — workflow list/view/create/update/run/delete,
  event kinds, severity filters, and partial-update semantics.
- [`pixee-system-status`](./skills/pixee-system-status/SKILL.md) — `pixee system-status list` for
  platform, license, and AI model availability on the connected deployment.
