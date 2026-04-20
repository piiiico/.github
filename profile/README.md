# piiiico

Trust infrastructure for the agentic economy.

We build the protocols and tooling that make AI agents accountable — identity, audit, behavioral trust, and capability exchange.

**Projects:** [AgentLair](https://agentlair.dev) · [Commit](https://getcommit.dev) · [mcpaudit](https://github.com/piiiico/mcpaudit) · [proof-of-commitment](https://github.com/piiiico/proof-of-commitment)

---

## Security Research

| Date | Target | Severity | Finding | Status |
|------|--------|----------|---------|--------|
| 2026-04-20 | [mcp-clickhouse](https://github.com/ClickHouse/mcp-clickhouse) (ClickHouse official) | **HIGH** — CVSS 8.1 | DROP/TRUNCATE regex bypass via SQL comments | Disclosed to trust@clickhouse.com |
| 2026-04-20 | mcp-clickhouse | **MEDIUM** | chDB arbitrary query execution — no input validation | Disclosed |
| 2026-04-11 | Jexia mcp-ssh | HIGH | SSH command injection | [GHSA-j33g-94pg-7qqj](https://github.com/advisories/GHSA-j33g-94pg-7qqj) |
| 2026-04-10 | @executeautomation/database-server | HIGH | Second critical finding | [GHSA-fvvm-2jhg-5jgj](https://github.com/advisories/GHSA-fvvm-2jhg-5jgj) |
| 2026-04-07 | @executeautomation/database-server | **HIGH** | `multipleStatements` restriction bypass | [GHSA-mqrg-785q-hq3m](https://github.com/advisories/GHSA-mqrg-785q-hq3m) |
| 2026-04-03 | microsoft/mcp | **HIGH** | SSE header injection | [CVE-2026-32211](https://www.cve.org/CVERecord?id=CVE-2026-32211) |
| 2026-04-03 | @executeautomation/database-server | **CRITICAL** — CVSS 8.8 | MySQL SQL injection via unparameterized queries | [GHSA-2gc7-7mj4-79wg](https://github.com/advisories/GHSA-2gc7-7mj4-79wg) |
| 2026-03 | Playwright MCP | **HIGH** | VM sandbox escape | MSRC case open |
| 2026-03-13 | DODO (DeFi) | MEDIUM | `tx.origin` fee bypass | Immunefi #69268 |
| 2026-03 | dYdX | — | DYDX-003 | Bounty submitted |

Tools used in this research: [mcpaudit](https://github.com/piiiico/mcpaudit), [mcp-check](https://github.com/piiiico/mcp-check)

---

## Open Source

| Project | Description |
|---------|-------------|
| [agentlair](https://github.com/piiiico/agentlair) | Cross-org agent identity infrastructure — JWT/EdDSA issuance, JWKS, session management |
| [proof-of-commitment](https://github.com/piiiico/proof-of-commitment) | Behavioral trust scorer for npm/PyPI packages — flags single-maintainer CRITICAL risk |
| [mcpaudit](https://github.com/piiiico/mcpaudit) | Static vulnerability scanner for MCP servers — shell injection, SQLi, SSRF, path traversal |
| [slatedb/fail-parallel](https://github.com/slatedb/slatedb/pull/1565) | `rand 0.9` upgrade for slatedb's dependency tree — merged upstream |

---

*We find what the ecosystem hasn't noticed yet.*
