<div align="center">

# OstroJS 2.x

**A modern, TypeScript-first MVC framework for Node.js.**

[![Node.js >= 22](https://img.shields.io/badge/node-%3E%3D22.0.0-339933?logo=node.js&logoColor=white)](https://nodejs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-First-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/ostrojs/ostro/blob/master/LICENSE.md)
[![Docs](https://img.shields.io/badge/docs-ostrojs.com-000000)](https://ostrojs.com/docs)
[![Discussions](https://img.shields.io/badge/GitHub-Discussions-8957e5?logo=github)](https://github.com/ostrojs/ostro/discussions)
[![Good First Issues](https://img.shields.io/badge/good%20first%20issues-welcome-2ea44f)](https://github.com/search?q=org%3Aostrojs+label%3A%22good+first+issue%22+is%3Aopen&type=issues)

[Documentation](https://ostrojs.com/docs) · [AI Context (`llms.txt`)](https://ostrojs.com/llms.txt) · [Discussions](https://github.com/ostrojs/ostro/discussions) · [Apply to Join a Team](https://github.com/ostrojs/ostro/issues/new?template=team_onboarding.yml) · [Architecture](https://github.com/ostrojs/.github/blob/main/ARCHITECTURE.md) · [Contributing](https://github.com/ostrojs/.github/blob/main/CONTRIBUTING.md)

</div>

---

## Why OstroJS 2.x?

OstroJS brings expressive, batteries-included MVC architecture to **Node.js >= 22** with strict end-to-end **TypeScript** ergonomics, a modular IoC service container, and first-class tooling for both traditional servers and serverless deployments.

- **TypeScript-First MVC**: Clean controllers, dependency injection (`@ostro/container`), typed contracts (`@ostro/contracts`), and structured validation (`@ostro/validation`).
- **Authorization & RBAC**: Built-in Gates & Policies (`@ostro/auth`) plus Spatie-style Roles & Permissions ([`@ostro/permission`](https://github.com/ostrojs/permission)).
- **Modern Frontend & Asset Tooling**: Seamless Vite integration via [`@ostro/vite`](https://github.com/ostrojs/vite) alongside unified compilation with **Ostro Builder** ([`@ostro/builder`](https://github.com/ostrojs/builder)).
- **Serverless Ready**: Deploy OstroJS apps directly to AWS Lambda and serverless runtimes with [`@ostro/serverless`](https://github.com/ostrojs/serverless).
- **Full-Stack Batteries Included**: SQL ORM (`@ostro/database`), sessions, caching, logging, filesystem storage (`@ostro/filesystem`), and an extensible CLI (`@ostro/console`).

---

## Quickstart

Scaffold a new OstroJS 2.x application in seconds (requires **Node.js >= 22**):

```bash
npx @ostro/installer new my-app
cd my-app
npm run server:start
```

---

## Contribute & Join the OstroJS Team

We love first-time and seasoned open-source contributors!

1. **Pick an issue**: Browse open [`good first issue`](https://github.com/search?q=org%3Aostrojs+label%3A%22good+first+issue%22+is%3Aopen&type=issues) or [`help wanted`](https://github.com/search?q=org%3Aostrojs+label%3A%22help+wanted%22+is%3Aopen&type=issues) tickets across the organization.
2. **Fork & branch from `dev`**: All external PRs target the **`dev`** branch of the target repository.
3. **Run tests & open a PR**: Run `npm test && npm run build`, then open your PR against `dev` — automated CI checks will verify your changes immediately.
4. **Join a Team (Automated Onboarding)**:
   - **1+ merged PR** → Join **`@ostrojs/contributors`** (Org Member / Read).
   - **3+ merged PRs** → Become a **Shadow Code Reviewer** in **`@ostrojs/triage`** on 1–2 packages.
   - **5+ calibrated shadow reviews** → Graduate to **`@ostrojs/maintainers`** (scoped `dev` merge rights, zero settings access).
   - 👉 **[Apply in 1 click via the Team Onboarding Form](https://github.com/ostrojs/ostro/issues/new?template=team_onboarding.yml)** (an automated bot verifies your merged PRs & reviews immediately!).

- Read our [Architecture & Design Standards](https://github.com/ostrojs/.github/blob/main/ARCHITECTURE.md) and [Human Code Reviewer Guide](https://github.com/ostrojs/.github/blob/main/REVIEWER_GUIDE.md)
- Read the full [Contributing Guide & Repository Map](https://github.com/ostrojs/.github/blob/main/CONTRIBUTING.md) and [Governance](https://github.com/ostrojs/.github/blob/main/GOVERNANCE.md)
- Join [GitHub Discussions](https://github.com/ostrojs/ostro/discussions) to introduce yourself, share ideas, and shape the roadmap
- Review our [Code of Conduct](https://github.com/ostrojs/.github/blob/main/CODE_OF_CONDUCT.md) and [Security Policy](https://github.com/ostrojs/.github/blob/main/SECURITY.md)

---

## Documentation & AI Context

- **Official Documentation**: [https://ostrojs.com/docs](https://ostrojs.com/docs) — open-source Markdown at **[`ostrojs/docs`](https://github.com/ostrojs/docs)** (live preview URL on every PR, auto-deploys on merge to `2.x`).
- **LLM / AI Coding Assistant Context**: [https://ostrojs.com/llms.txt](https://ostrojs.com/llms.txt) — feed this directly to your AI editor or agent for accurate OstroJS 2.x APIs and conventions.
- **Package `README.md` Policy**: Package `README.md` files across `@ostro/*` stay intentionally minimal so docs never drift — please open all documentation PRs on **[`ostrojs/docs`](https://github.com/ostrojs/docs)** (targeting `dev`).

---

## Contributors

Thank you to every developer helping build OstroJS!

<a href="https://github.com/ostrojs/ostro/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=ostrojs/ostro" alt="OstroJS Contributors" />
</a>
