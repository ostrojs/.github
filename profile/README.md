<div align="center">

# OstroJS 2.x

**A modern, TypeScript-first MVC framework for Node.js.**

[![Node.js >= 22](https://img.shields.io/badge/node-%3E%3D22.0.0-339933?logo=node.js&logoColor=white)](https://nodejs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-First-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/ostrojs/ostro/blob/master/LICENSE.md)
[![Docs](https://img.shields.io/badge/docs-ostrojs.com-000000)](https://ostrojs.com/docs)

[Documentation](https://ostrojs.com/docs) · [AI Context (`llms.txt`)](https://ostrojs.com/llms.txt) · [Starter App](https://github.com/ostrojs/ostro) · [Contributing](https://github.com/ostrojs/.github/blob/main/CONTRIBUTING.md)

</div>

---

## Why OstroJS 2.x?

OstroJS brings expressive, batteries-included MVC architecture to **Node.js >= 22** with strict end-to-end **TypeScript** ergonomics, a modular IoC service container, and first-class tooling for both traditional servers and serverless deployments.

- **TypeScript-First MVC**: Clean controllers, dependency injection (`@ostro/container`), typed contracts (`@ostro/contracts`), and structured validation (`@ostro/validation`).
- **Modern Frontend & Asset Tooling**: Seamless Vite integration via [`@ostro/vite`](https://github.com/ostrojs/vite) alongside unified compilation with **Ostro Builder** ([`@ostro/builder`](https://github.com/ostrojs/builder)).
- **Serverless Ready**: Deploy OstroJS apps directly to AWS Lambda and serverless runtimes with [`@ostro/serverless`](https://github.com/ostrojs/serverless).
- **Full-Stack Batteries Included**: SQL ORM (`@ostro/database`), multi-guard authentication (`@ostro/auth`), sessions, caching, logging, filesystem storage, and an extensible CLI (`@ostro/console`).

---

## Quickstart

Scaffold a new OstroJS 2.x application in seconds (requires **Node.js >= 22**):

```bash
npx @ostro/installer new my-app
cd my-app
npm run dev
```

---

## Core Packages

| Package | Description | Repository |
| :--- | :--- | :--- |
| **`ostro`** | Application starter template for OstroJS 2.x | [ostrojs/ostro](https://github.com/ostrojs/ostro) |
| **`@ostro/installer`** | CLI project scaffolder (`npx @ostro/installer new`) | [ostrojs/installer](https://github.com/ostrojs/installer) |
| **`@ostro/framework`** | Core MVC framework & service providers | [ostrojs/framework](https://github.com/ostrojs/framework) |
| **`@ostro/foundation`** | Application bootstrap & lifecycle foundation | [ostrojs/foundation](https://github.com/ostrojs/foundation) |
| **`@ostro/contracts`** | Shared TypeScript interfaces & contracts | [ostrojs/contracts](https://github.com/ostrojs/contracts) |
| **`@ostro/container`** | IoC dependency injection container | [ostrojs/container](https://github.com/ostrojs/container) |
| **`@ostro/http`** | HTTP kernel, request/response & middleware | [ostrojs/http](https://github.com/ostrojs/http) |
| **`@ostro/router`** | Expressive HTTP routing engine | [ostrojs/router](https://github.com/ostrojs/router) |
| **`@ostro/server`** | Node.js HTTP server adapter | [ostrojs/server](https://github.com/ostrojs/server) |
| **`@ostro/database`** | SQL ORM & relationship query builder (Postgres, MySQL, MSSQL, SQLite) | [ostrojs/database](https://github.com/ostrojs/database) |
| **`@ostro/auth`** | Authentication guards (Session, JWT, Passport) | [ostrojs/auth](https://github.com/ostrojs/auth) |
| **`@ostro/validation`** | Schema & request input validation | [ostrojs/validation](https://github.com/ostrojs/validation) |
| **`@ostro/view`** | Multi-engine template rendering | [ostrojs/view](https://github.com/ostrojs/view) |
| **`@ostro/vite`** | Official Vite plugin & asset helper for OstroJS | [ostrojs/vite](https://github.com/ostrojs/vite) |
| **`@ostro/builder`** | Unified build & asset compiler for the OstroJS ecosystem | [ostrojs/builder](https://github.com/ostrojs/builder) |
| **`@ostro/serverless`** | Serverless adapter for deploying OstroJS to AWS Lambda & cloud functions | [ostrojs/serverless](https://github.com/ostrojs/serverless) |
| **`@ostro/console`** | Assistant CLI command runner | [ostrojs/console](https://github.com/ostrojs/console) |
| **`@ostro/cache`** | Caching layer (Memory, Database, File, Redis) | [ostrojs/cache](https://github.com/ostrojs/cache) |
| **`@ostro/session`** | Pluggable session management | [ostrojs/session](https://github.com/ostrojs/session) |
| **`@ostro/filesystem`** | Unified storage & filesystem driver | [ostrojs/filesystem](https://github.com/ostrojs/filesystem) |
| **`@ostro/encryption`** | Hashing & encryption utilities | [ostrojs/encryption](https://github.com/ostrojs/encryption) |
| **`@ostro/config`** | Environment-aware configuration loader | [ostrojs/config](https://github.com/ostrojs/config) |
| **`@ostro/cookie`** | Signed & encrypted cookie handling | [ostrojs/cookie](https://github.com/ostrojs/cookie) |
| **`@ostro/logger`** | Structured application logging | [ostrojs/logger](https://github.com/ostrojs/logger) |
| **`@ostro/pagination`** | Database & collection pagination | [ostrojs/pagination](https://github.com/ostrojs/pagination) |
| **`@ostro/support`** | Shared helpers & support utilities | [ostrojs/support](https://github.com/ostrojs/support) |

---

## Documentation & AI Context

- **Official Documentation**: [https://ostrojs.com/docs](https://ostrojs.com/docs)
- **LLM / AI Coding Assistant Context**: [https://ostrojs.com/llms.txt](https://ostrojs.com/llms.txt) — feed this directly to your AI editor or agent for accurate OstroJS 2.x APIs and conventions.

---

## Contributing

We welcome contributions of all kinds—bug reports, documentation improvements, tests, and pull requests!

- Read our [Contributing Guide](https://github.com/ostrojs/.github/blob/main/CONTRIBUTING.md) and [Code of Conduct](https://github.com/ostrojs/.github/blob/main/CODE_OF_CONDUCT.md).
- Browse [`good first issue`](https://github.com/search?q=org%3Aostrojs+label%3A%22good+first+issue%22+is%3Aopen&type=issues) tickets across the organization to get started.
- Found a security vulnerability? Please review our [Security Policy](https://github.com/ostrojs/.github/blob/main/SECURITY.md) and report it privately to **security@ostrojs.com**.
