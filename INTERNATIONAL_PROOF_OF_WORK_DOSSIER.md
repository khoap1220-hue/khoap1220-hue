# Proof-of-Work Dossier — Khoa Phan (`@khoap1220-hue` · `khoaphan.dev`)

> **Updated:** `2026-12-25` (re-verified live against GitHub API, PyPI, Official MCP Registry & `a2acards.com`)  
> **Role:** Independent AI/MCP, A2A & Systems Security Engineer (`Rust` · `Go` · `TypeScript` · `Python` · `Solidity / Vyper / Soroban`)  
> **Prior Experience:** Former Head of R&D at **APECGLOBAL Economic Group** (`2020–2023`)  
> **Operating Mode:** 100% written async engineering (`UTC+7`, Ho Chi Minh City) — GitHub Issues/PRs, GPG-signed commits, silent reproducible CI PoCs, zero live video/voice calls. Full policy: [`https://khoaphan.dev/policy/`](https://khoaphan.dev/policy/).  
> **Contact:** [`khoa@khoaphan.dev`](mailto:khoa@khoaphan.dev) · **Portfolio:** [`https://khoaphan.dev`](https://khoaphan.dev) · **Resume PDF:** [`https://khoaphan.dev/assets/Khoa_Phan_Senior_Engineer_Resume.pdf`](https://khoaphan.dev/assets/Khoa_Phan_Senior_Engineer_Resume.pdf)

---

## 1. Verified Security Advisory & Paid Outcomes

| Category | Scope & Verified Outcome | Direct Proof |
|---|---|---|
| **Published Security Advisory (`CWE-863`, Medium)** | `Lelu-ai/lelu` — session taint verification, MCP tool schema key scanning, HTTP gateway session ownership & review-approval error handling (`engine 0.4.11`, `lelu-mcp 0.1.11`; follow-up releases through `v0.4.14` / `v0.1.13`) | [GHSA-6ghm-pvrh-jwrp](https://github.com/Lelu-ai/lelu/security/advisories/GHSA-6ghm-pvrh-jwrp) |
| **Paid Bug Bounties (`20 USDC` on-chain)** | `paraspell/xcm-tools` — `#2548` (`15 USDC`, execute-path swap chain asset resolution) & `#2549` (`5 USDC`, non-native fee decimal/balance mismatch) | [#2548](https://github.com/paraspell/xcm-tools/issues/2548) · [#2549](https://github.com/paraspell/xcm-tools/issues/2549) |
| **Co-Authored Mainline Fix** | `StaysUp/agentbus-cockpit#216` (`a293abd`) — stop polling on HTTP `401` and prompt re-auth on revoked API keys (incorporating `#108`) | [PR #216](https://github.com/StaysUp/agentbus-cockpit/pull/216) |
| **Live A2A `v1.0.1` Node** | `a2a-live-node` — `18/18` consecutive daily schema crawls passing cleanly (`v1.0`), hybrid Ed25519 + NIST FIPS 205 `SLH-DSA` AgentCard & live `x402 v2` testnet endpoint (`HTTP 402` challenge, `PASS 100/100`) | [a2acards.com](https://a2acards.com/cards/khoa-phan-a2a-engineering-security-practice/) · [AgentCard](https://a2a-live-node.khoap1220.workers.dev/.well-known/agent-card.json) |

---

## 2. External Merged Open-Source PRs (`59` across `33` Organizations)

Count excludes self-owned repositories (`62` total before excluding personal sandbox org).

| Ecosystem / Area | Verified Merged PRs & Repos |
|---|---|
| **AI Security & Autonomous Agents** | [`Lelu-ai/lelu`](https://github.com/Lelu-ai/lelu) (3 merged PRs + `GHSA-6ghm-pvrh-jwrp`), [`SakanaAI/ShinkaEvolve#249`](https://github.com/SakanaAI/ShinkaEvolve/pull/249), [`datalayer/fasta2a`](https://github.com/datalayer/fasta2a) (4), [`hybroai/hybro`](https://github.com/hybroai/hybro) (4), [`hybroai/a2a-adapter`](https://github.com/hybroai/a2a-adapter) (3), [`ai-boost/awesome-a2a`](https://github.com/ai-boost/awesome-a2a) (4) |
| **MCP Servers & Developer Tooling** | [`Softeria/ms-365-mcp-server`](https://github.com/Softeria/ms-365-mcp-server) (2), [`Sagargupta16/awesome-mcp-servers`](https://github.com/Sagargupta16/awesome-mcp-servers) (2), [`TensorBlock/awesome-mcp-servers`](https://github.com/TensorBlock/awesome-mcp-servers) (2), [`LLMSecurity/awesome-agent-skills-security`](https://github.com/LLMSecurity/awesome-agent-skills-security), [`taskade`](https://github.com/taskade), [`tldr-pages`](https://github.com/tldr-pages) |
| **Rust, Solana, Soroban & Systems** | [`solana-foundation/program-examples#760`](https://github.com/solana-foundation/program-examples/pull/760), [`anza-xyz/cargo-build-sbf#116`](https://github.com/anza-xyz/cargo-build-sbf/pull/116), [`Externalize-Labs/externalize`](https://github.com/Externalize-Labs/externalize), [`Farm-credit/stellar-app-os`](https://github.com/Farm-credit/stellar-app-os) (3), [`ritik4ever/stellar-goal-vault`](https://github.com/ritik4ever/stellar-goal-vault) (3), [`Altacon-Labs/RevMarket`](https://github.com/Altacon-Labs/RevMarket) (3) |

Live query: [`is:pr is:merged author:khoap1220-hue -user:khoap1220-hue`](https://github.com/pulls?q=is%3Apr+author%3Akhoap1220-hue+is%3Amerged+-user%3Akhoap1220-hue)

---

## 3. ArgonMesh Open-Source Suite (`Guard · Index · Shield`)

Zero-dependency, MIT-licensed open-source tools under [`github.com/argonmesh`](https://github.com/argonmesh):

| Product | Repository & Release | Verified Check (`2026-12-25`) |
|---|---|---|
| **Guard** | [`argonmesh/mcp-tool-guard`](https://github.com/argonmesh/mcp-tool-guard) (`PyPI argonmesh-mcp-guard==1.0.0`) | Synthetic poisoned `mcp.json` → `rc=3` in `12.7ms` (`0B` uploaded): caught `CRITICAL MCP-LOCAL-001` & `HIGH MCP-LOCAL-002` (`Score 55/100, D`) |
| **Index** | [`argonmesh/security-index`](https://github.com/argonmesh/security-index) (`Rubric v2.0.0`, [argonmesh.com/index/](https://argonmesh.com/index/)) | `523` endpoints in `data/security-index.json` (`500` MCP + `23` A2A, avg `85.0`) & `717` live report cards; zero pay-to-score |
| **Shield** | [`argonmesh/argonmesh-proxy`](https://github.com/argonmesh/argonmesh-proxy) (`v1.3.0`) · [`argonmesh/argonmesh-gate`](https://github.com/argonmesh/argonmesh-gate) (`PyPI 1.5.1`) | Live `probe-x402` on `a2a-live-node` → `rc=0` in `3.1s`: `PASS 100/100`, `HTTP 402 x402_version=2`, `HSTS`, `SPEC_CLASS_09` & `well-known` |

---

## 4. Official Anthropic MCP Registry Ecosystem (`12` Servers)

Published under `io.github.khoap1220-hue/*` (`1,788` total release downloads, `1,513` `.mcpb` desktop bundle downloads as of `2026-12-25`):

- **Security & A2A:** `mcp-tool-guard`, `caido-mcp`, `a2a-iq-mcp`, `a2a-x402-guard-mcp`, `a2a-registry-bridge-mcp`, `a2a-task-orchestrator-mcp`, `a2a-wiki`
- **Dev & Productivity:** `blender-mcp-suite`, `anythingllm-mcp`, `shopnex-mcp`, `wakatime-mcp`, `trefle-mcp`
- Browse: [`registry.modelcontextprotocol.io/v0/servers?search=io.github.khoap1220-hue`](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.khoap1220-hue) · [`khoaphan.dev/mcp/`](https://khoaphan.dev/mcp/)

---

## 5. Public Reality Lock & Disclosure Policy

- **Revenue honesty:** ArgonMesh org currently records **zero realized org revenue** (open R&D). Personal OSS track record and on-chain bug bounty payouts listed above are independently verifiable on GitHub and chain.
- **Responsible disclosure only:** No unpatched exploit PoCs or private audit targets are published on GitHub.
