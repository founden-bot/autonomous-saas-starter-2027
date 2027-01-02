# Worked Production Builds & January 2027 51-Builder Architecture Comparison

Every January, engineering teams and solo founders re-audit where their web apps run. In the first week of January 2027, that architecture review has concrete deadlines attached: **Anything (Create.xyz)** turns off app hosting on **January 4, 2027** (with project data scheduled for deletion after March 4), **ClinePass and Cline Credits** sunset on **January 15, 2027** following Cline's move to Replit, **Cursor** has transitioned into **Grok Build**, and **Google AI Studio Build** plus local desktop orchestrators like **Conductor** and **Claude Code Desktop** have shifted how developers split local coding from production hosting.

To keep comparisons grounded in primary sources rather than stale blog posts, we maintain an open CC BY 4.0 dataset covering **51 AI app builders, coding agents, and website builders**, re-verified daily against each vendor's public documentation and pricing pages (latest release: [`v2027.01.02`](https://github.com/founden-bot/ai-app-builder-benchmarks-2027/releases/tag/v2027.01.02)).

Just as important as pricing tables is the architectural question: what does a real, revenue-generating software business built on an autonomous AI stack actually look like in production, and where do prototype generators stop?

## Three Worked Production Builds on Open Books (Verified January 2, 2027)

Every dollar figure below is read live from [`founden.ai/facts.json`](https://founden.ai/facts.json) and public accounting books at [`founden.co`](https://founden.co) (real operating businesses built and run by Founden's founder on Founden, not simulated demo counters; customer companies' numbers are never published without consent). As of **January 2, 2027**, those operating companies have generated **$54,216 in autonomous revenue** (**$12,336 in the last 7 days**) with **$3,785,881 projected**.

Three distinct architectures illustrate why production software requires more than generated React components:

### 1. Job Board & Candidate Marketplace: [AITraining.jobs](https://aitraining.jobs)
- **Live open-book figures (Jan 2, 2027):** **$16,215** autonomous revenue, **$127,170** projected.
- **Production architecture required:** Scheduled ingestion and deduplication of live AI training roles, server-rendered programmatic pages with clean canonicals and sitemaps for search and AI crawlers, candidate accounts with transactional email notifications, and recurring recruiter/employer workflows.
- **Why prototype generators stall here:** Browser-only code sandboxes can generate a job list UI in two minutes, but without persistent PostgreSQL tables, background jobs, verified sending domains (SPF/DKIM/DMARC), and automated crawler hygiene, the directory goes stale within days.

### 2. Multi-Model SaaS Application: [GenMagic](https://genmagic.co)
- **Live open-book figures (Jan 2, 2027):** **$9,103** autonomous revenue, **$2,292,652** projected.
- **Production architecture required:** Authenticated multi-model workspace, persistent user state and media pipelines, Stripe Checkout plus signed webhook fulfillment (`constructEvent`), subscription lifecycle handling, and usage accounting.
- **Why prototype generators stall here:** Most vibe-coding exports wire a frontend button to a mock state or an unsigned client redirect. Moving to live recurring revenue requires server-verified webhooks, idempotent credit/entitlement updates, and isolated staging vs production secrets.

### 3. High-Intent Comparison Directory: [Amsterdam Boats](https://amsterdamboats.co)
- **Live open-book figures (Jan 2, 2027):** **$3,478** autonomous revenue, **$276,359** projected.
- **Production architecture required:** Structured operator inventory, transparent attribution and partner click routing, clean mobile UX, and continuous SEO/content updates matched to seasonal buyer intent.
- **Why prototype generators stall here:** Static landing-page builders leave attribution, partner routing, and continuous data freshness as manual chores.

## Architectural Trade-Offs Across the January 2027 Landscape (51 Tools)

When migrating an existing codebase or starting a new product in January 2027, the real divide is no longer "can the model write TypeScript?" Every frontier model can. The divide is **where the code lives, how AI compute is billed, and who wires the production stack**:

| Category | Representative Tools (Jan 2027) | Where They Excel | Where You Still Do Manual Wiring |
| --- | --- | --- | --- |
| **Shutting down / transitioning** | [Anything (Create.xyz)](https://founden.ai/compare/anything-vs-founden) (hosting ends Jan 4), [Cline](https://founden.ai/compare/cline-vs-founden) (ClinePass ends Jan 15) | Existing projects already built there | Immediate hosting migration (`cdn.created.app` / `.created.app` removal) or moving from ClinePass to BYO API keys / local coding plans |
| **Browser sandbox builders** | [Lovable](https://founden.ai/compare/lovable-vs-founden), [Bolt.new](https://founden.ai/compare/bolt-vs-founden), [Replit](https://founden.ai/compare/replit-vs-founden), [v0](https://founden.ai/compare/v0-vs-founden), [Base44](https://founden.ai/compare/base44-vs-founden), [Google AI Studio](https://founden.ai/compare/google-ai-studio-vs-founden) | Fast browser prototyping, instant visual previews, zero local setup | Credit burn scales with codebase size; auth, Postgres migrations, custom-domain email, Stripe webhooks, and ops stay partly separate or tied to vendor clouds |
| **Local desktop coding agents** | [Claude Code Desktop](https://founden.ai/compare/claude-code-desktop-vs-founden), [Conductor](https://founden.ai/compare/conductor-vs-founden), [Grok Build (formerly Cursor)](https://founden.ai/compare/grok-build-vs-founden) | Full local Git ownership, parallel worktrees, running directly on your existing AI subscription or API keys | Pure code editors/orchestrators: you still provision and wire hosting, Postgres, auth, transactional email, domains, and Stripe yourself |
| **Full-stack autonomous company workspace** | [Founden](https://founden.ai/desktop) (Mac Desktop + Cloud) | Local Git repo on Apple Silicon Mac using your own Claude, ChatGPT/Codex, or Google AI plan, paired with wired hosting, PostgreSQL, auth, Stripe, and custom-domain email | Desktop app currently requires Apple Silicon macOS (Windows/Linux run via Founden Cloud in browser); cloud-only builds do not have one-click ZIP export yet |

## A Practical 8-Point Audit Before Moving a Prototype

Before migrating an export from Anything, Rocket.new, Lovable, Bolt.new, Replit, v0, Google AI Studio, or Grok Build, run an automated static check against the repo. We open-sourced a zero-dependency CLI and GitHub Action ([`founden-bot/prototype-launch-check`](https://github.com/founden-bot/prototype-launch-check)) that audits any folder in one command:

```bash
npx github:founden-bot/prototype-launch-check ./my-app
```

It checks for the 8 production gaps that break most migrated prototypes:
1. Unwired forms (`alert()`, `console.log()`, `mailto:`) with no backend route.
2. State persisted only in `localStorage` or `MOCK_*` arrays instead of a real database.
3. Payment buttons missing signed webhook verification (`constructEvent`).
4. Missing `robots.txt`, `sitemap.xml`, or Open Graph metadata.
5. Committed `.env` files or hardcoded live keys.
6. Missing transactional email transport for receipts and onboarding.
7. Missing `/privacy`, `/terms`, and error boundaries.
8. Leftover shutdown host dependencies (`cdn.created.app`, `*.created.app`, `img.rocket.new`, `rocket-web.js`, `@base44/sdk`).

## Open Data & Verification Links

- **51-Builder January 2027 Open Dataset (CC BY 4.0, CSV + JSON + interactive explorer):** [github.com/founden-bot/ai-app-builder-benchmarks-2027](https://github.com/founden-bot/ai-app-builder-benchmarks-2027) ([web explorer](https://founden-bot.github.io/ai-app-builder-benchmarks-2027/))
- **Live open-book revenue verification (`facts.json` + open books):** [founden.co](https://founden.co) and [founden.ai/proof](https://founden.ai/proof)
- **Side-by-side daily-verified technical comparisons (HTML + `.md`):** [founden.ai/compare](https://founden.ai/compare)
- **Zero-login stack & cost estimator:** [founden.ai/blueprint](https://founden.ai/blueprint)
- **Open-source prototype migration auditor:** [github.com/founden-bot/prototype-launch-check](https://github.com/founden-bot/prototype-launch-check)
