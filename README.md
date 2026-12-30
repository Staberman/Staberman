<div align="center">
  <img src="assets/banner.svg" alt="Lautaro Antúnez, AI Stack Engineer" width="100%">
</div>

<div align="center">

  <a href="https://staberman.com.ar"><img src="https://img.shields.io/badge/staberman.com.ar-F2B441?style=for-the-badge&logo=safari&logoColor=0B0F14" alt="Website"></a>
  <a href="mailto:lautaro@staberman.com.ar"><img src="https://img.shields.io/badge/lautaro@staberman.com.ar-161C24?style=for-the-badge&logo=maildotru&logoColor=F2B441" alt="Email"></a>

</div>

<br>

# Lautaro Antúnez, AI Stack Engineer

Co-founder of **[Staberman](https://staberman.com.ar)**, a software studio. <sub>(Lautaro Antunez, for keyboards without the accent.)</sub>

I build AI agent tooling and the products around it, and I run the infrastructure under both.

- **Security:** credited as a finder on three high-severity CVEs in Google's Agent Mesh.
- **Open source:** fixes merged in midudev's canirun.ai and better-claude, mcp-server-kubernetes and MemPalace.
- **Products:** a wallet-pass loyalty platform in production, and three iOS apps.

---

## Security

I audit open-source AI agent tooling and Model Context Protocol (MCP) servers, and report what I find through each project's coordinated-disclosure channel. The work is about security-control bypasses: a read-only flag that a crafted string slips past, a tool allow-list that a parser disagrees with, an SSRF guard that checks the wrong host. Details stay private until the maintainer publishes the advisory, so some of this isn't linkable yet. Credited advisories appear here as they go public.

What's public today:

- **[Agent Mesh](https://github.com/google/agentmesh)** (Google, Go): credited as a finder on three high-severity CVEs, all fixed in v0.3.0.
  - [CVE-2026-158226](https://www.cve.org/CVERecord?id=CVE-2026-158226) ([GHSA-qp8f-gxq7-x6h9](https://github.com/google/agentmesh/security/advisories/GHSA-qp8f-gxq7-x6h9)): MCP tool-authorization bypass through a client-supplied header the gateway trusted over the request body.
  - [CVE-2026-158227](https://www.cve.org/CVERecord?id=CVE-2026-158227) ([GHSA-g9hr-vm84-pjjr](https://github.com/google/agentmesh/security/advisories/GHSA-g9hr-vm84-pjjr)): MCP tool-authorization bypass through case-insensitive JSON keys that the gateway and the backend read differently.
  - [CVE-2026-158228](https://www.cve.org/CVERecord?id=CVE-2026-158228) ([GHSA-2g97-3v45-p9f4](https://github.com/google/agentmesh/security/advisories/GHSA-2g97-3v45-p9f4)): two public endpoints that returned the upstream credential to the caller.
- **[mcp-toolbox](https://github.com/googleapis/mcp-toolbox/pull/4540)** (Google): a fix PR, in review, closing an RDF-injection hole in the Dgraph source.

---

## Contributions

- **[canirun.ai](https://github.com/midudev/canirun.ai)** (midudev, TypeScript): checks which AI models your hardware can run. I fixed the speed estimates that dropped to 0 tok/s when the browser masks the GPU ([#62](https://github.com/midudev/canirun.ai/pull/62)).
- **[better-claude](https://github.com/midudev/better-claude)** (midudev, TypeScript): plugins for Claude Code. On Linux, image-preview could run a project's own `tkinter.py` as soon as a session started; I closed that ([#66](https://github.com/midudev/better-claude/pull/66)). The narrator's support for the Claude desktop app is [based on my PR](https://github.com/midudev/better-claude/commit/ce61e1f).
- **[mcp-server-kubernetes](https://github.com/Flux159/mcp-server-kubernetes)** (TypeScript): a single `kubectl --watch` or `logs --follow` call never returned and stalled the server for every client. Both are now refused with a clear error ([#404](https://github.com/Flux159/mcp-server-kubernetes/pull/404)).
- **[MemPalace](https://github.com/MemPalace/mempalace)** (Python): memory for AI agents. Rebuilding a palace left its journal and state folder behind; now they are copied over, with private permissions ([#3059](https://github.com/MemPalace/mempalace/pull/3059)).
- **[Tomari](https://github.com/elrincondeldev/tomari)** (macOS, Swift): Claude Code and Codex sessions as little creatures on the edge of the screen. I made it usable with plain terminal sessions and added per-project colors, a chime for sessions waiting on you, and the time in the current state on hover ([merged](https://github.com/elrincondeldev/tomari/pulls?q=is%3Apr+author%3AStaberman+is%3Amerged)).
- **[AsoBeast](https://github.com/AsoBeast/asobeast)** (TypeScript): open-source ASO and keyword rank tracking for the App Store and Google Play. I added keyword ideas from a tracked keyword, a 30-day trend, and how many five-star ratings it takes to reach a target average, and fixed failed loads that didn't say what failed ([merged](https://github.com/AsoBeast/asobeast/pulls?q=is%3Apr+author%3AStaberman+is%3Amerged)).
- **Smaller fixes merged in** [Dagu](https://github.com/dagucloud/dagu), [Concord](https://github.com/chojs23/concord), [clauth](https://github.com/uwuclxdy/clauth), [agentring](https://github.com/mutonby/agentring), [SuggestArr](https://github.com/giuseppe99barchetta/SuggestArr) and [dotenv-codegen](https://github.com/xabierlameiro/dotenv-codegen).
- **In review:** PRs to [mcp-toolbox](https://github.com/googleapis/mcp-toolbox/pull/4540), [rtk](https://github.com/rtk-ai/rtk/pull/5123) and [Tomari](https://github.com/elrincondeldev/tomari/pulls?q=is%3Apr+author%3AStaberman+is%3Aopen).

---

## AI agent tooling and open source

Pulled out of the products below. This is the part of my work you can read and run yourself.

**[allowlist-guard](https://github.com/Staberman/allowlist-guard)**: finds and removes the secrets that Claude Code's "don't ask again" saved into your permission rules, and blocks commits that would publish them. GitGuardian counted 31,088 such secrets in public repos. Zero dependencies, no network. MIT.

**[cc-memory-lint](https://github.com/Staberman/cc-memory-lint)**: a linter for Claude Code auto-memory folders. It reports an index past the size that gets loaded, dead links, orphan files and broken frontmatter. Zero dependencies. MIT.

**[dead-click](https://github.com/Staberman/dead-click)**: finds the buttons and links a real user cannot click because another element is on top of them, at every viewport you list. Built after a decorative glow layer ate a call-to-action at desktop width while every test passed. Node and Playwright. MIT.

I also audit open-source agent tooling and MCP servers (see Security above). A fix PR for one of them is open in Google's mcp-toolbox.

| Repo | What it is |
|---|---|
| [app-attest-gate](https://github.com/Staberman/app-attest-gate) | The parts of Apple App Attest people usually hand-roll wrong. Single-use challenges, atomic replay protection, per-assertion environment pinning and request-body binding, paired with StoreKit 2 entitlements and a server-metered free tier. MIT. |
| [AppAttestClient](https://github.com/Staberman/app-attest-client) | The Swift half. A Secure Enclave request signer whose concurrent registrations collapse into one, so a fresh install can't race itself into a 401. MIT. |
| [SplitFlap](https://github.com/Staberman/splitflap) | Split-flap departure board components for SwiftUI, extracted from Pomotti. Tiles flip, rows spell themselves out, and a `Canvas` fast path keeps a large board at frame rate. MIT. |
| [ntag213-ndef](https://github.com/Staberman/ntag213-ndef) | NDEF bytes that iOS background tag reading actually accepts, plus an NTAG213 lock verifier that reads page `02h` instead of the one that misleads you. Zero dependencies. MIT. |
| [claude-watch](https://github.com/Staberman/claude-watch) | Control Claude Code from an Apple Watch. My fork keeps the session controls within reach and holds the bridge connection when you lower your wrist. |
| [app-store-connect-gotchas](https://github.com/Staberman/app-store-connect-gotchas) | 41 App Store Connect traps indexed by the exact error string, each with symptom, cause, fix and a way to verify. Review, signing, TestFlight API, screenshots. MIT. |

---

## What I build

**📱 iOS and macOS.** Three apps built solo and submitted to the App Store: a Pomodoro timer styled as a split-flap departure board (SwiftUI, iOS + iPadOS + macOS), a journaling app with an AI backend (SwiftUI), and an expense tracker with native StoreKit 2 subscriptions (React Native / Expo).

**Wallet passes.** A loyalty platform where the card lives in Apple Wallet, with Google Wallet in a pilot. Customers scan a QR and get the card without installing anything; the business adds stamps and sends messages to the lock screen. Next.js 16, an append-only points ledger, and a separate Node worker that is the only process allowed to touch the signing certificate. In production.

**Multitenant SaaS.** A marketing analytics panel on Next.js 16 and self-hosted Supabase: row-level security across a five-role tenant hierarchy, batched ingestion that collapsed **9,000 API calls into 18**, cron-driven alerting, and **1,229 passing tests**.

**Commerce and automation.** Digital storefronts with paid acquisition on Meta, a WhatsApp sales bot with its own CRM, and an outbound prospecting pipeline that runs unattended on my own server and has worked through **700+ leads**.

**Client work.** An offline-first point-of-sale PWA for a restaurant that keeps taking orders when the network drops. An operations panel for a currency exchange business with live bank connections through Plaid. A dynamic QR and NFC redirect service on the client's own domain. An eyewear and watch storefront whose stock and prices sync from Tiendanube every hour.

---

## Stack

| Layer | |
|---|---|
| **AI and agents** | <img src="https://img.shields.io/badge/Claude_Code-161C24?style=flat-square&logo=anthropic&logoColor=F2B441" alt="Claude Code"> <img src="https://img.shields.io/badge/Codex_/_OpenAI-161C24?style=flat-square&logo=openai&logoColor=F2B441" alt="Codex / OpenAI"> <img src="https://img.shields.io/badge/MCP-161C24?style=flat-square&logo=modelcontextprotocol&logoColor=F2B441" alt="MCP"> <img src="https://img.shields.io/badge/Whisper-161C24?style=flat-square" alt="Whisper"> <img src="https://img.shields.io/badge/LLM_features-161C24?style=flat-square" alt="LLM features"> |
| **Apple** | <img src="https://img.shields.io/badge/Swift-161C24?style=flat-square&logo=swift&logoColor=F2B441" alt="Swift"> <img src="https://img.shields.io/badge/SwiftUI-161C24?style=flat-square&logo=swift&logoColor=F2B441" alt="SwiftUI"> <img src="https://img.shields.io/badge/StoreKit_2-161C24?style=flat-square&logo=appstore&logoColor=F2B441" alt="StoreKit 2"> <img src="https://img.shields.io/badge/App_Attest-161C24?style=flat-square&logo=apple&logoColor=F2B441" alt="App Attest"> <img src="https://img.shields.io/badge/PassKit_/_Wallet-161C24?style=flat-square&logo=applepay&logoColor=F2B441" alt="PassKit / Wallet"> |
| **Web** | <img src="https://img.shields.io/badge/Next.js-161C24?style=flat-square&logo=nextdotjs&logoColor=F2B441" alt="Next.js"> <img src="https://img.shields.io/badge/React-161C24?style=flat-square&logo=react&logoColor=F2B441" alt="React"> <img src="https://img.shields.io/badge/Astro-161C24?style=flat-square&logo=astro&logoColor=F2B441" alt="Astro"> <img src="https://img.shields.io/badge/TypeScript-161C24?style=flat-square&logo=typescript&logoColor=F2B441" alt="TypeScript"> <img src="https://img.shields.io/badge/Node.js-161C24?style=flat-square&logo=nodedotjs&logoColor=F2B441" alt="Node.js"> |
| **Data** | <img src="https://img.shields.io/badge/Supabase-161C24?style=flat-square&logo=supabase&logoColor=F2B441" alt="Supabase"> <img src="https://img.shields.io/badge/Postgres-161C24?style=flat-square&logo=postgresql&logoColor=F2B441" alt="Postgres"> |
| **Infra** | <img src="https://img.shields.io/badge/Docker-161C24?style=flat-square&logo=docker&logoColor=F2B441" alt="Docker"> <img src="https://img.shields.io/badge/Linux_VPS-161C24?style=flat-square&logo=linux&logoColor=F2B441" alt="Linux VPS"> <img src="https://img.shields.io/badge/Vercel-161C24?style=flat-square&logo=vercel&logoColor=F2B441" alt="Vercel"> <img src="https://img.shields.io/badge/GitHub_Actions-161C24?style=flat-square&logo=githubactions&logoColor=F2B441" alt="GitHub Actions"> |
| **Contributes in** | <img src="https://img.shields.io/badge/Go-161C24?style=flat-square&logo=go&logoColor=F2B441" alt="Go"> <img src="https://img.shields.io/badge/Rust-161C24?style=flat-square&logo=rust&logoColor=F2B441" alt="Rust"> <img src="https://img.shields.io/badge/Swift-161C24?style=flat-square&logo=swift&logoColor=F2B441" alt="Swift"> <img src="https://img.shields.io/badge/TypeScript-161C24?style=flat-square&logo=typescript&logoColor=F2B441" alt="TypeScript"> <img src="https://img.shields.io/badge/Python-161C24?style=flat-square&logo=python&logoColor=F2B441" alt="Python"> |

I work in **hexagonal** and **screaming architecture**, with tests that describe behavior instead of implementation. Most of what I build is meant to be maintained for years.

---

## How I work

> **Specs before code.** Larger changes start as a written spec, a design and a task list, and get checked against them before they merge.

> **Review scales with risk.** Anything touching auth, payments or infrastructure gets an adversarial review before it ships. Copy changes don't.

> **I run my own infrastructure.** When something breaks in production, I'm usually the first to know.

---

<div align="center">

<sub>Most of my repositories are private: client work, live commercial products, or personal data.<br>Happy to walk through any of it on a call.</sub>

<br><br>

<a href="mailto:lautaro@staberman.com.ar"><b>lautaro@staberman.com.ar</b></a> · <a href="https://staberman.com.ar"><b>staberman.com.ar</b></a>

</div>
