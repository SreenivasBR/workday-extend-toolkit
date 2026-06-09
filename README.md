# workday-extend-toolkit

Personal reference notes, cheat-sheets, and playbooks for building on the
**Workday Extend** platform — collected from day-to-day work as a Staff SWE
building HR and talent apps on top of Workday.

Shared in the hope that some of it saves another developer an afternoon.

## Contents

- **[`wdcli_reference.md`](./wdcli_reference.md)** — Workday Developer CLI
  (`wdcli`) cheat-sheet: auth, tenant management, app lifecycle, agent &
  skill registration, common workflows, and gotchas.

*(More to come: PMD patterns, WQL recipes, batch protocol, agent definitions, etc.)*

## Caveats

- These are personal working notes, not official Workday documentation. The
  authoritative source is always <https://developer.workday.com/>.
- Subcommand names and flags evolve quickly (especially the post-DevCon 2026
  agent / skill / MCP surface). When something looks off, `wdcli --help` wins.
- Nothing here contains tenant-specific secrets, customer data, or internal
  Intuit IP — pure platform knowledge only.

## Contributing / Feedback

Found something wrong, outdated, or missing? Open an issue or send a PR.

## License

MIT — use it however you like.

---

*Maintained by [Sreenivas Raman](https://github.com/<your-github-handle>)*
