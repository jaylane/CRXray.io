# CRXray

> A free, open-source extension-risk-scoring layer — built to outlive its contributors and to hold up against the wave of AI-generated browser-extension malware that's already arriving.

**Status:** project planning. No production code yet. The full design lives in [`docs/PROPOSAL.md`](docs/PROPOSAL.md).

**Origin:** CRXray was conceived during the [LinkedIn extension-fingerprinting audit](https://github.com/jaylane/linkedin-spyware-analysis), after every existing public extension-risk-scoring service was found to be either retired (CRXcavator) or migrated behind enterprise paywalls (ExtensionTotal → Koidex, Spin.AI, Chrome-Stats free tier). A working Phase-1 enrichment pipeline already exists in that repo and will graduate here once the design is firm.

---

## The problem

In late 2024 - early 2026 every notable public extension-risk-scoring service either shut down or migrated behind enterprise paywalls:

| service | what it was | status |
|---|---|---|
| [**CRXcavator**](https://crxcavator.io/) (Duo / Cisco) | Free public API + web UI for permission-risk scoring | ELB returns HTTP 502/504; backend silent. No formal sunset announcement. **Effectively dead.** |
| [**ExtensionTotal**](https://extensiontotal.com/) | Free per-ID lookup | Acquired by Koi Security; rebranded as [Koidex](https://koi.security/). B2B enterprise product. |
| [**Spin.AI**](https://spin.ai/) extension risk assessment | Free public lookup | Tool URL returns 404. SaaS-only now. |
| [**Chrome-Stats**](https://chrome-stats.com/) | Free public web UI | Live, but the free public tier is web-bot-walled (HTTP 403). Machine access starts at $X/month. |

The community-curated [`toborrm9/malicious_extension_sentry`](https://github.com/toborrm9/malicious_extension_sentry) repo remains the only freely-machine-readable curated dataset — and its ~1,465 IDs cover only the most flagrant cases that have already been removed or written about. **There is no real-time, free, public risk-scoring service for individual users, security researchers, journalists, or small open-source projects.**

Meanwhile:

1. **AI-assisted malware authorship** has collapsed the cost of producing a credible-looking malicious extension to near zero.
2. **Acquisition-then-poisoning** attacks are routine: buy a popular legitimate extension, ship a "minor update" that exfiltrates user data. (Cyberhaven, the [Socket.dev 108-extension cluster](https://socket.dev/blog/108-chrome-ext-linked-to-data-exfil-session-theft-shared-c2), the LayerX "40 malicious extensions" cluster, etc.)
3. **Manifest V3** does not fix the underlying threat model.
4. **Google's published response** is "trust the Chrome Web Store review process". The review process is opaque, slow, and clearly permeable: every malicious extension we've ever heard about passed it.

There is a real and growing public-good gap. CRXray is the proposal to fill it.

## What CRXray is

CRXray is **not a from-scratch CRXcavator clone**. Several upstream providers (notably Chrome-Stats Premium) already do the continuous-CWS-crawl-and-score work well. CRXray is the **open-data + community + AI-augmented analysis layer on top** of one or more upstream providers, plus the parts no commercial vendor will prioritise:

- **Open-data publishing.** Aggregated per-extension risk verdicts, published under CC0 / ODbL, so researchers and downstream tools can build on them without paying anyone.
- **Multi-source aggregation.** Risk signals from Chrome-Stats, [`toborrm9`](https://github.com/toborrm9/malicious_extension_sentry), CWS removal status, security research blogs (Wladimir Palant, Socket, LayerX, eSentire, Secure Annex), CVE matches, and community submissions — all fused into a single auditable score with itemised reasons.
- **LLM-augmented behaviour audit.** "Does this extension's code do what its description claims?" The single most valuable check against AI-generated malware specifically, and the one no signature-based or permission-weighted scorer catches.
- **Provenance tracking.** Surface ownership transfers, sudden permission additions, author-email changes — the modern attack surface.
- **A free public API.** Anonymous, rate-limited, no-key-required tier for individual users; key-based abuse-control for high-volume consumers.
- **Designed to survive its founders.** AGPL-3.0 / GPL-3.0 for the analyser code (prevents SaaS rugpull), CC0 / ODbL for the data tables, foundation-friendly governance, no VC.

See [`docs/PROPOSAL.md`](docs/PROPOSAL.md) for the full architecture, scoring model, sub-score breakdown, adversarial-resilience considerations, roadmap, and sustainability plan.

## Status

| phase | what | where |
|---|---|---|
| 0. Design | Proposal, naming, domains, license, architecture | This repo (`docs/PROPOSAL.md`) — **complete** |
| 1. Data plumbing | Chrome-Stats client + bulk enrichment + cross-reference + report generator | [`jaylane/linkedin-spyware-analysis`](https://github.com/jaylane/linkedin-spyware-analysis) — **complete**; will graduate here |
| 2. Core scoring | Aggregator that fuses upstream signals into a CRXray score with reasons | not started |
| 3. LLM behaviour-audit | "Code matches description?" tier; novel-pattern detection | not started |
| 4. Public surface | API at `api.crxray.io`, web UI at `crxray.io`, browser extension that warns *before* you install | not started |

## How to help

This is the planning phase. The most useful contributions right now are:

- **Read [`docs/PROPOSAL.md`](docs/PROPOSAL.md) and open issues** with disagreements, gaps, sharper framings, or alternative architectures.
- **Real-world test corpora.** Lists of extensions with known verdicts (good or bad) that any future scorer should reproduce. The [LinkedIn audit's 6,222-entry probe list](https://github.com/jaylane/linkedin-spyware-analysis/blob/main/probed-extension-ids.txt) is the first such corpus; we want more.
- **Pointers to other live extension-risk services we haven't found.** If something free and public still exists, this proposal should know about it before duplicating effort.
- **Design contributions** for the scoring model and the LLM-augmented analyser. Specifically: how to make the LLM tier robust against prompt-injection from malicious extensions.
- **Foundation / grant contacts.** The hardest unsolved problem is sustainability. If you have a path to a Mozilla / OTF / Sloan / Linux Foundation conversation, please get in touch.

## License

- **Code:** GPL-3.0 (this repo's `LICENSE`). Architectural intent: AGPL-3.0 for any future server-side components to prevent SaaS rugpulls; revisit when there's code to rugpull.
- **Data tables / risk verdicts** (when published): CC0 or ODbL. Decision deferred until the first dataset ships.

## Domains

- Primary: [`crxray.io`](https://crxray.io)
- Mirror: [`crxray.net`](https://crxray.net) (defensive registration; redirects to `.io`)

## Related

- **[jaylane/linkedin-spyware-analysis](https://github.com/jaylane/linkedin-spyware-analysis)** — the LinkedIn extension-fingerprinting audit that surfaced the need for CRXray. Working Phase-1 scripts and the 6,222-extension corpus live there for now.
- **[Chrome-Stats](https://chrome-stats.com/)** — the upstream data provider CRXray plans to build on. Not the enemy; they correctly priced their data. CRXray fills the gap their pricing creates for individuals.
- **[toborrm9/malicious_extension_sentry](https://github.com/toborrm9/malicious_extension_sentry)** — community-curated malicious-extension list. Will be a core threat-intel feed for CRXray.
- **[browsergate.eu](https://browsergate.eu/how-it-works/)** — independent writeup that helped frame the problem.
