# Contributing to OstroJS

Thank you for your interest in contributing to **OstroJS**! Whether you are fixing a bug, adding a feature, writing tests, adding JSDoc comments, or answering questions in Discussions, every contribution matters.

> [!IMPORTANT]
> 1. **Always target `dev`** (never `master`) for all pull requests.
> 2. **Do not modify or expand package `README.md` files.** Official docs live exclusively at **[https://ostrojs.com/docs](https://ostrojs.com/docs)** and are open-sourced at **[`ostrojs/docs`](https://github.com/ostrojs/docs)** — open documentation PRs there (targeting `dev`)!

## Code of Conduct

This project and everyone participating in it is governed by our [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you agree to uphold it.

---

## Quick Start (3 Steps)

> **Important Branch Rule:** All external pull requests **must target the `dev` branch from your fork** (`your-fork:feature-branch` → `ostrojs/<repo>:dev`). The `master` branch is reserved exclusively for upstream releases from `dev`.

1. **Fork & clone** the repository you want to contribute to:
   ```bash
   git clone https://github.com/<your-username>/<repo>.git
   cd <repo>
   git remote add upstream https://github.com/ostrojs/<repo>.git
   ```
2. **Branch from `dev`** (not `master`):
   ```bash
   git fetch upstream
   git checkout -b feat/my-change upstream/dev
   ```
3. **Install, test, and build** (requires **Node.js >= 22**):
   ```bash
   npm install
   npm test
   npm run build
   ```

---

## Where to Contribute (Repository Map)

OstroJS is modular — each concern lives in its own focused package under `github.com/ostrojs`:

| Area | Repository | Description |
| :--- | :--- | :--- |
| **Documentation** | [`ostrojs/docs`](https://github.com/ostrojs/docs) | Official Markdown docs powering `ostrojs.com/docs` (with live PR previews & auto-deploy) |
| **Website (`ostrojs.com`)** | [`ostrojs/ostrojs.com`](https://github.com/ostrojs/ostrojs.com) | Static site builder, templates, styles, and search powering `https://ostrojs.com` |
| **Starter Application** | [`ostrojs/ostro`](https://github.com/ostrojs/ostro) | Default MVC app skeleton, config files, and GitHub Discussions |
| **CLI Installer** | [`ostrojs/installer`](https://github.com/ostrojs/installer) | `ostro new <app>` project scaffolder (TS & JS) |
| **Core Framework** | [`ostrojs/framework`](https://github.com/ostrojs/framework) | Meta-package bundling all core `@ostro/*` modules |
| **Foundation & Console** | [`ostrojs/foundation`](https://github.com/ostrojs/foundation) · [`ostrojs/console`](https://github.com/ostrojs/console) | App bootstrap, `assistant` CLI, `package:publish`, generators |
| **Database & ORM** | [`ostrojs/database`](https://github.com/ostrojs/database) | Query Builder, Eloquent ORM, Migrations, Seeders |
| **Auth & Permissions** | [`ostrojs/auth`](https://github.com/ostrojs/auth) · [`ostrojs/permission`](https://github.com/ostrojs/permission) | Guards, Gates, Policies, Spatie-style RBAC Roles & Permissions |
| **HTTP & Routing** | [`ostrojs/http`](https://github.com/ostrojs/http) · [`ostrojs/router`](https://github.com/ostrojs/router) | Request/Response, Middleware, Routing |
| **Storage & Cache** | [`ostrojs/filesystem`](https://github.com/ostrojs/filesystem) · [`ostrojs/cache`](https://github.com/ostrojs/cache) | Local/S3/Azure storage adapters & caching |
| **Views & Validation** | [`ostrojs/view`](https://github.com/ostrojs/view) · [`ostrojs/validation`](https://github.com/ostrojs/validation) | Template engine & input validation |
| **Build & Serverless** | [`ostrojs/builder`](https://github.com/ostrojs/builder) · [`ostrojs/vite`](https://github.com/ostrojs/vite) · [`ostrojs/serverless`](https://github.com/ostrojs/serverless) | TypeScript build tooling, Vite integration, AWS Lambda |

Looking for a starter task? Browse open [`good first issue`](https://github.com/search?q=org%3Aostrojs+label%3A%22good+first+issue%22+is%3Aopen&type=issues) and [`help wanted`](https://github.com/search?q=org%3Aostrojs+label%3A%22help+wanted%22+is%3Aopen&type=issues) tickets across the org.

---

## Testing Changes Across Packages Locally

If you are editing a package (e.g., `@ostro/filesystem` or `@ostro/permission`) and want to test it inside an OstroJS app:

```bash
# 1. Build the package you modified
cd <package-repo>
npm run build

# 2. Link the built output into your test app
cd build
npm link

# 3. In your OstroJS test app
cd /path/to/my-ostro-app
npm link @ostro/<package-name>
```

---

## Coding & Quality Standards

- Follow **[`ARCHITECTURE.md`](ARCHITECTURE.md)** for OstroJS design patterns (`Manager`/Driver, Strategy, `ServiceProvider`, Contracts), SOLID principles, branching conventions, and published `build/` path safety.
- Write clean, strict **TypeScript** matching the existing style in the repository (4-space indentation, explicit return types and JSDoc on public APIs).
- Add or update unit tests for every bug fix or new feature — OstroJS packages target **100% test coverage** (statements, branches, functions, and lines) on new and modified code.
- Ensure both `npm test` and `npm run build` (`tsc --noEmit` + `ostro-build --prepare`) pass before opening a PR.
- Use [Conventional Commits](https://www.conventionalcommits.org/) for PR titles (e.g., `feat: add S3 custom endpoint support`, `fix: resolve guard fallback in HasRoles`, `test: cover LengthAwarePaginator edge cases`).
- Interested in reviewing PRs? See our **[`REVIEWER_GUIDE.md`](REVIEWER_GUIDE.md)** and **[`GOVERNANCE.md`](GOVERNANCE.md)**.

---

## Pull Request Checklist

1. Branch created from `upstream/dev` in your **fork**.
2. Pull Request base branch set to **`dev`** (PRs to `dev` are squash-merged).
3. Clear description of the change and linked issue (e.g., `Closes #42`).
4. All CI checks (`Check PR Source`, `CI` tests & build) pass.

---

## Need Help?

- Ask questions or pitch ideas in [OstroJS Discussions](https://github.com/ostrojs/ostro/discussions).
- Read the official docs at [https://ostrojs.com/docs](https://ostrojs.com/docs) (or feed [https://ostrojs.com/llms.txt](https://ostrojs.com/llms.txt) to your AI coding assistant).
- Report security issues privately per our [Security Policy](SECURITY.md).

## License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

## Joining the OstroJS Team

Contributors with **1+ merged Pull Request** are eligible to join the **`@ostrojs/contributors`** GitHub organization team (and grow into `@ostrojs/triage` and `@ostrojs/maintainers`). See [GOVERNANCE.md](GOVERNANCE.md) and introduce yourself in [OstroJS Discussions](https://github.com/ostrojs/ostro/discussions) once your PR is merged!

---

## Claiming an Issue (Prevent Duplicate Work)

Before writing code for an open issue, please comment on the issue (or comment `/claim` where enabled) to let others know you are working on it. Claims without activity for 7 days may be released so other contributors can step in.

---

## Documentation & README Policy

- **Official Documentation (`https://ostrojs.com/docs`)** is the single source of truth for full guides, tutorials, and API references. Its open-source Markdown source lives in **[`ostrojs/docs`](https://github.com/ostrojs/docs)**.
- **Package `README.md` files** are intentionally kept concise (~30–50 lines: badges, short overview, install + minimal quickstart snippet, and a link to `https://ostrojs.com/docs`) so documentation never drifts out of sync across repositories.
- To improve or fix documentation, open a PR directly on **[`ostrojs/docs`](https://github.com/ostrojs/docs)** targeting **`dev`** — every PR gets a live Cloudflare preview URL, and merges to `2.x` automatically rebuild `https://ostrojs.com`. Please do **not** open README expansion PRs on individual `@ostro/*` package repositories.
