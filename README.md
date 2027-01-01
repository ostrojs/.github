# OstroJS `.github`

Organization-wide community health files, issue/PR templates, and reusable GitHub Actions workflows shared across **`github.com/ostrojs`**.

> Looking for OstroJS itself? Visit **[ostrojs.com](https://ostrojs.com)**, read the **[2.x docs](https://ostrojs.com/docs)**, or contribute docs in **[`ostrojs/docs`](https://github.com/ostrojs/docs)**.

## Organization Files

| File | Purpose |
| :--- | :--- |
| [`profile/README.md`](profile/README.md) | Public overview rendered on [`github.com/ostrojs`](https://github.com/ostrojs) |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Contribution workflow, branch rules (`dev`), and repository map |
| [`GOVERNANCE.md`](GOVERNANCE.md) | Maintainer ladder (`contributors` → `triage` → `maintainers`) |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | Community standards and behavior guidelines |
| [`SECURITY.md`](SECURITY.md) | Private vulnerability reporting policy |
| [`SUPPORT.md`](SUPPORT.md) | Where to ask questions and get help |
| [`PULL_REQUEST_TEMPLATE.md`](PULL_REQUEST_TEMPLATE.md) | Default PR checklist inherited across repositories |

## Reusable Workflows (`.github/workflows/`)

- `reusable-ci.yml` — Lint, test, build (Node 22), and Automated Security Audit
- `reusable-pr-policy.yml` — Enforces fork → `dev` and `dev` → `master` branch rules
- `reusable-welcome.yml` — Greets first-time issue and PR contributors
- `reusable-claim.yml` — Single-contributor `/claim` and `/unclaim` command handler
- `reusable-stale-claims.yml` — Day-5 reminder and day-7 release for inactive `claimed` issues
- `reusable-labeler.yml` — Automated issue/PR labeling
