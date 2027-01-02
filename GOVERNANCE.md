# OstroJS Governance & Community Team

OstroJS is an open-source ecosystem led by its Project Owner (`@amarksingh`) and built together with our global developer community. We use a transparent, least-privilege contributor ladder so anyone can join the team while keeping releases, security, and repository administration strictly protected.

---

## Community Roles & Ladder

| Role / Team | Access Level | How to Join | What You Can Do |
| :--- | :--- | :--- | :--- |
| **Community Member** | Public | Open an issue, PR, or Discussion | Report bugs, propose features, answer questions, submit PRs to `dev` |
| **`@ostrojs/contributors`** | Read (Org Member) | **1+ merged PR** in any `ostrojs/*` repo | Join the OstroJS GitHub org, display the OstroJS badge on your profile, collaborate in Discussions & RFCs |
| **`@ostrojs/triage`** | Triage | **3+ merged PRs** or consistent issue/PR help | Label, organize, and triage issues; perform shadow PR reviews per [`REVIEWER_GUIDE.md`](REVIEWER_GUIDE.md) (no direct push/merge access) |
| **`@ostrojs/maintainers`** | Maintain (Owner-invited) | **5+ calibrated shadow reviews** & consistent contributions | Scoped package code reviews, CI run approvals, `dev` squash-merges, and package roadmap guidance |
| **Organization Owner** | Admin (`@amarksingh`) | Project Owner | Repository administration, branch rulesets, security policies, releases (`master` & npm OIDC publishing) |

---

## Code Review & Architecture Standards

All code contributors and human reviewers align on two shared references:
- **[`ARCHITECTURE.md`](ARCHITECTURE.md)** — Canonical OstroJS design patterns (`Manager`/Driver, Strategy, `ServiceProvider`, Contracts), SOLID principles, branching decision matrix, and `build/` packaging rules.
- **[`REVIEWER_GUIDE.md`](REVIEWER_GUIDE.md)** — 5-step PR review rubric, `blocker:` / `suggestion:` / `nit:` severity prefixes, anti-frustration review guidelines, and the shadow-reviewer onboarding ladder.

---

## How to Join `@ostrojs/contributors`

1. Have at least **1 merged Pull Request** in any `github.com/ostrojs` repository (browse [`good first issue`](https://github.com/search?q=org%3Aostrojs+label%3A%22good+first+issue%22+is%3Aopen&type=issues) tickets to get started).
2. Post a quick reply in our pinned [**Join the OstroJS Team Discussion**](https://github.com/ostrojs/ostro/discussions) with a link to your merged PR(s).
3. The Project Owner will review and send your GitHub Organization invitation to `@ostrojs/contributors`!

---

## Security & Release Safeguards

- All external contributions enter via fork Pull Requests targeting **`dev`** with automated CI (`npm test` + `npm run build`) and `Check PR Source` branch policy verification.
- Direct pushes to `dev` and `master` are blocked by organization rulesets.
- Production releases to `master` and public npm (`--provenance` via OIDC) remain strictly Owner-controlled.
