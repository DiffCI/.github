# DiffCI

**Verification for AI coding agents.**

DiffCI tells Claude Code, Codex, Cursor (or you) which tests and checks a change affects, runs them
before the push instead of letting them fail at the full CI gate afterwards, and leaves a receipt of
what ran and what was skipped. Whenever the evidence is incomplete, it falls back to the full suite.

```sh
npx "@diffci.com/diffci@latest" check
```

DiffCI has two parts:

- **[DiffCI Core](https://github.com/DiffCI/core):** the MIT-licensed engine, CLI, MCP server,
  GitHub Action and GitLab component. It runs locally and needs no account. It never uploads your
  code or reports unless you configure it; it does count runs by default
  ([usage counting](https://github.com/DiffCI/core/blob/main/docs/telemetry.md)).
- **[DiffCI Cloud](https://diffci.com/pricing):** the hosted team layer: merge gate, skip audit
  trail, shared graph cache and SSO across a team's repositories. Public open-source organisations
  get it free.

Nothing already in Core moves into a paid tier, and correctness never lives only in Cloud.

[Website](https://diffci.com) · [Core README](https://github.com/DiffCI/core#readme) ·
[Open evidence study](https://diffci.com/research/diffci-open-evidence-2026) ·
[Blog](https://diffci.hashnode.dev/) · [Discussions](https://github.com/DiffCI/core/discussions) · [Discord](https://discord.gg/vAftSVeYgk) ·
[Sponsor](https://github.com/sponsors/DiffCI)
