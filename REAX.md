# REAX — Reverse Engineer Anything, Xtreme ⚡

> **REA investigates. REAX investigates, proves, prioritizes, and rebuilds.**

REAX is a powerful fork of [REA](https://github.com/morluto/rea)
(*Reverse Engineer Anything* by morluto, MIT licensed). It keeps everything
REA does — letting your coding agent inspect native binaries, Electron/JS
apps, .NET assemblies, Android apps, firmware and websites, with evidence
behind every conclusion — and adds the **Power Engine** on top.

Maintained by **Shiboshree Roy** ([@shiboshreeroydev](https://github.com/shiboshreeroydev)).

## What's different in REAX

| | REA (upstream) | REAX (this fork) |
|---|---|---|
| Agent investigation via MCP + CLI | ✅ | ✅ (full upstream, synced by fork) |
| Evidence-backed findings | ✅ | ✅ |
| **Power score + P0–P3 priority per finding** | — | ✅ `reax-power/` |
| **Evidence-strength confidence** (unsupported claims sink) | — | ✅ |
| **Contradiction / duplicate / cycle detection** | — | ✅ |
| **Dependency graph + blocked detection** | — | ✅ |
| **Readiness score (0–100) + build roadmap** | — | ✅ |
| **Second MCP server for prioritization** (`reax_analyze`) | — | ✅ zero-dependency |
| **Markdown/JSON power reports** | — | ✅ |

## Try the Power Engine in 30 seconds

```bash
git clone https://github.com/shiboshreeroydev/reax
cd reax
node reax-power/bin/reax-power.mjs analyze reax-power/examples/findings.json
```

You get a ranked report: readiness score, P0–P3 findings, flags like
`unsupported` / `verify-urgently` / `quick-win`, and a roadmap split into
*verify first → build now → quick wins → blocked → later*.

Full docs: [`reax-power/README.md`](reax-power/README.md)

## Use the full REAX investigation stack

The upstream engine is unchanged, so the standard setup still applies
(Node.js required, run from a trusted folder outside the target project):

```bash
npx rea-agents setup
```

Then register the Power Engine MCP next to it so your agent can prioritize
what it finds:

```json
{
  "mcpServers": {
    "reax-power": { "command": "node", "args": ["reax-power/src/mcp.mjs"] }
  }
}
```

## Roadmap

- [x] Power Engine v1: scoring, evidence graph, readiness, roadmap, CLI + MCP
- [ ] Auto-import findings from REA session exports
- [ ] HTML dashboard report (single-file, offline)
- [ ] Diff two investigations (what changed between app versions)
- [ ] Bangla + English report output

## Attribution & license

REAX is a fork of [morluto/rea](https://github.com/morluto/rea). Upstream
code is MIT licensed, © 2026 morluto; third-party material keeps its own
licenses (see `LICENSE` and `THIRD_PARTY_NOTICES.md`). The REAX Power
Engine (`reax-power/`) is original work by Shiboshree Roy, also MIT.

REAX is for lawful research, education, interoperability, software
preservation, and analysis of software you own or are authorized to
examine. Commercial tools (IDA Pro, Hopper, JEB) must be legally obtained —
this project grants no tool license or activation entitlement.
