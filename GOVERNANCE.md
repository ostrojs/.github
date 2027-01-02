# OstroJS Governance & Community Team

OstroJS is an open-source ecosystem led by its Project Owner (`@amarksingh`) and built together with our global developer community. We use a transparent, least-privilege contributor ladder so anyone can join the team while keeping releases, security, and repository administration strictly protected.

---

## Community Roles & Ladder

| Role / Team | Access Level | How to Join | What You Can Do |
| :--- | :--- | :--- | :--- |
| **Community Member** | Public | Open an issue, PR, or Discussion | Report bugs, propose features, answer questions, submit PRs to `dev` |
| **`@ostrojs/contributors`** | Read (Org Member) | **1+ merged PR** in any `ostrojs/*` repo | Join the OstroJS GitHub org, display the OstroJS badge on your profile, collaborate in Discussions & RFCs |
| **`@ostrojs/triage`** | Triage (Zero Settings Control) | **3+ merged PRs** or consistent issue/PR help | Label, organize, and triage issues; perform shadow PR reviews per [`REVIEWER_GUIDE.md`](REVIEWER_GUIDE.md) (no push/merge/settings access) |
| **`@ostrojs/maintainers`** | Write — scoped to 1–2 repos, `dev` only (Zero Settings Control) | **5+ calibrated shadow reviews** & consistent contributions | Scoped package code reviews, CI run approvals, and `dev` squash-merges (no access to repo Settings, Secrets, `master`, or npm releases) |
| **`@ostrojs/rfcs`** | Read (Org Member) | Active contributor or architect | Collaborate on OstroJS architecture RFCs and long-term design proposals |
| **Organization Owner** | Admin (`@amarksingh`) | Project Owner | Sole control over repo/org Settings, branch rulesets, security policies, secrets, and releases (`master` / `2.x` & npm OIDC publishing) |

---

## Code Review & Architecture Standards

All code contributors and human reviewers align on two shared references:
- **[`ARCHITECTURE.md`](ARCHITECTURE.md)** — Canonical OstroJS design patterns (`Manager`/Driver, Strategy, `ServiceProvider`, Contracts), SOLID principles, branching decision matrix, and `build/` packaging rules.
- **[`REVIEWER_GUIDE.md`](REVIEWER_GUIDE.md)** — 5-step PR review rubric, `blocker:` / `suggestion:` / `nit:` severity prefixes, anti-frustration review guidelines, and the shadow-reviewer onboarding ladder.

---

## How to Apply (Self-Service Automated Onboarding)

1. Have at least **1 merged Pull Request** for `@ostrojs/contributors`, or **3+ merged PRs** to apply as a Shadow Code Reviewer (`@ostrojs/triage`) — browse [`good first issue`](https://github.com/search?q=org%3Aostrojs+label%3A%22good+first+issue%22+is%3Aopen&type=issues) tickets to get started.
2. Submit the **[1-Click Team Onboarding Form](https://github.com/ostrojs/ostro/issues/new?template=team_onboarding.yml)** in `ostrojs/ostro`.
3. Our automated bot verifies your merged PRs & reviews across `github.com/ostrojs` right away, and `@amarksingh` (Organization Owner) sends your GitHub team invite!

---

## Security & Release Safeguards

- All external contributions enter via fork Pull Requests targeting **`dev`** with automated CI (`npm test` + `npm run build`) and `Check PR Source` branch policy verification.
- Direct pushes to `dev` and `master` are blocked by organization rulesets.
- Production releases to `master` and public npm (`--provenance` via OIDC) remain strictly Owner-controlled.
