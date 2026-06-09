# `wdcli` — Workday Developer CLI Reference

A practical, day-to-day cheat-sheet for the Workday Developer CLI (`wdcli`).
Covers authentication, tenant management, app lifecycle, agent/skill registration,
and the common workflows we use across Promotions Solution, Check-Ins, and Talent
Architecture.

> **Note:** `wdcli` is evolving quickly post-DevCon 2026 — new subcommands for
> agents, skills, and the Developer Agent have landed on the 1.8.x line. When in
> doubt, `wdcli --help` and `wdcli <subcommand> --help` are authoritative.

---

## Table of Contents

1. [Install & First-Time Setup](#install--first-time-setup)
2. [Authentication](#authentication)
3. [Tenant Management](#tenant-management)
4. [Version & Diagnostics](#version--diagnostics)
5. [App Lifecycle](#app-lifecycle)
6. [Agents & Skills (DevCon 2026)](#agents--skills-devcon-2026)
7. [Developer Agent](#developer-agent)
8. [Common Workflows](#common-workflows)
9. [Tips & Gotchas](#tips--gotchas)

---

## Install & First-Time Setup

```bash
# macOS (Homebrew)
brew install workday/tap/wdcli

# Or download the binary from the Workday Developer site and place on PATH:
#   https://developer.workday.com/
mv ~/Downloads/wdcli /usr/local/bin/
chmod +x /usr/local/bin/wdcli

# Verify
wdcli --version
```

---

## Authentication

```bash
# Browser-based login (opens default browser, returns to terminal on success)
wdcli auth login

# Login to a specific tenant
wdcli auth login --tenant intuit_wcpdev1
wdcli auth login --tenant developermvp_wcpdev4

# Show who you're currently logged in as
wdcli auth whoami
wdcli auth status

# List all stored sessions / accounts
wdcli auth list

# Switch between accounts
wdcli auth use <email-or-session-id>

# Logout (clears stored token/session)
wdcli auth logout

# Logout from a specific tenant only
wdcli auth logout --tenant intuit_wcpdev1
```

**Token expiry:** Workday API tokens expire hourly. If a `wdcli` call fails with a
401, just re-run `wdcli auth login` rather than fighting with token refresh.

---

## Tenant Management

```bash
# List configured tenants
wdcli tenant list

# Set the active/default tenant for subsequent commands
wdcli tenant use intuit_wcpdev1

# Inspect the active tenant
wdcli tenant current

# Add a new tenant configuration
wdcli tenant add <tenant-name> --url <tenant-url>

# Remove a tenant
wdcli tenant remove <tenant-name>
```

The active tenant is sticky — once you `wdcli tenant use <name>`, you don't need
to pass `--tenant` on every command.

---

## Version & Diagnostics

```bash
# CLI version
wdcli --version
wdcli version

# Help — top-level and per-command
wdcli --help
wdcli app --help
wdcli auth --help
wdcli agent --help

# Environment / config diagnostic dump (useful for support tickets)
wdcli doctor

# Show config file location and contents
wdcli config show
wdcli config path
```

---

## App Lifecycle

### Create / Scaffold

```bash
# Scaffold a new Extend app
wdcli app create my-new-app

# Scaffold with a template
wdcli app create my-new-app --template hello-world
```

### Develop

```bash
# Move into the app directory first
cd ~/IdeaProjects/WorkdayExtendApps/apps/promotionsSolution_zgqxhk

# Run the app locally with App Preview (the DevCon demo flow)
wdcli app preview                 # serves at http://localhost:<port>
wdcli app preview --port 9329     # pin a specific port
wdcli app preview --mock-data     # use mock data instead of a live tenant
```

### Validate & Build

```bash
# Validate before uploading (lint + schema checks, runs Arcane Auditor rules)
wdcli app validate

# Build / package into an uploadable bundle
wdcli app build
```

### Deploy

```bash
# Upload to App Hub
wdcli app upload
wdcli app upload --tenant intuit_wcpdev1

# Deploy to a tenant from App Hub
wdcli app deploy --tenant intuit_wcpdev1

# Save & Deploy in one shot
wdcli app save-and-deploy
```

### Sync with Tenant

```bash
# Pull the current app down from tenant (sync local with remote)
wdcli app pull

# Diff local vs tenant
wdcli app diff

# Resolve App Hub merge conflicts (DevCon 2026 feature)
wdcli app resolve
```

### Inspect

```bash
# List apps in the active tenant
wdcli app list

# Show metadata for the current app
wdcli app info

# Show build/deploy history for the app
wdcli app history
```

---

## Agents & Skills (DevCon 2026)

### Skills

```bash
# List skills available in your tenant
wdcli skill list

# Inspect a specific skill
wdcli skill show my-open-goals

# Validate a skill file before registering
wdcli skill validate ./skills/my-open-goals.skill.md

# Register / upload a skill
wdcli skill register ./skills/my-open-goals.skill.md

# Run a skill locally for testing
wdcli skill run my-open-goals
wdcli skill run my-open-goals --input '{"worker":"me"}'
```

### Agents (ASOR)

```bash
# Validate an agent definition locally
wdcli agent validate ./agentDefinition.json

# Register an agent with ASOR
wdcli agent register --file ./agentDefinition.json

# List registered agents
wdcli agent list

# Inspect a registered agent
wdcli agent show <agent-id>

# Apply an Agent Passport stamp
wdcli agent stamp <agent-id> --stamp prompt-injection-resistance

# Deregister an agent
wdcli agent deregister <agent-id>
```

---

## Developer Agent

The Workday Developer Agent runs through your IDE (Claude, Cursor, Cline, Codex,
Antigravity) via MCP. `wdcli` provides the auth bridge.

```bash
# Print MCP endpoint configuration for your IDE
wdcli mcp info

# Test the MCP connection
wdcli mcp test

# List Workday MCP tools currently exposed
wdcli mcp tools
```

---

## Common Workflows

### Deploy Promotions Solution to wcpdev1

```bash
cd ~/IdeaProjects/WorkdayExtendApps/apps/promotionsSolution_zgqxhk
wdcli auth login --tenant intuit_wcpdev1
wdcli tenant use intuit_wcpdev1
wdcli app validate
wdcli app upload
wdcli app deploy --tenant intuit_wcpdev1
```

### Local Dev Loop with App Preview

```bash
cd ~/IdeaProjects/WorkdayExtendApps/apps/<app-name>
wdcli auth login
wdcli app preview            # iterate; auto-reloads on file change
# Ctrl-C to stop, then validate + deploy when ready
wdcli app validate
wdcli app upload
```

### Register a New Agent

```bash
# 1. Build/edit your agent definition
vim ./agentDefinition.json

# 2. Validate the schema
wdcli agent validate ./agentDefinition.json

# 3. Register with ASOR
wdcli agent register --file ./agentDefinition.json

# 4. (Optional) Apply compliance stamps
wdcli agent stamp <agent-id> --stamp prompt-injection-resistance
```

### Pull from One Tenant, Push to Another

```bash
# Pull from impl
wdcli auth login --tenant intuit_wcpdev1
wdcli tenant use intuit_wcpdev1
wdcli app pull

# Push to MVP
wdcli auth login --tenant developermvp_wcpdev4
wdcli tenant use developermvp_wcpdev4
wdcli app upload
wdcli app deploy --tenant developermvp_wcpdev4
```

---

## Tips & Gotchas

- **Token expiry is hourly.** A 401 from any subcommand means re-login, not a bug.
- **`tenant use` is sticky.** Set it once per session and skip `--tenant` flags.
- **Always `wdcli app validate` before upload.** It runs the same lint and schema
  checks as the server-side check and saves a round-trip.
- **App Preview uses mock data unless you connect to a tenant.** If your PMD calls
  a live endpoint, pass `--connect-tenant` (or just deploy + test).
- **Merge conflicts vs App Hub** — when "Updates Available in App Hub" appears,
  use `wdcli app pull` or `wdcli app resolve` rather than overwriting blindly.
- **`wdcli doctor` is your friend** when something looks wrong in your environment
  — it surfaces missing config, expired tokens, and PATH issues at once.
- **Logs** — `~/.wdcli/logs/` contains command logs; useful for support tickets.
- **Config** — `~/.wdcli/config.yaml` stores tenant configs and active session.
  Safe to back up, but contains no plaintext secrets.

---

## Related References

- Official Workday Developer site: <https://developer.workday.com/>
- DevCon 2026 keynote recap (internal): `Workday DevCon 2026 Presentation/`
- Workday Developer Agent docs (via `wdcli mcp info` for the live URL)

---

*Maintained by Sreenivas Raman · t4i People & Places Tech · Intuit*
