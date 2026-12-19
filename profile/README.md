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

## Documentation & AI Context

- **Official Documentation**: [https://ostrojs.com/docs](https://ostrojs.com/docs)
- **LLM / AI Coding Assistant Context**: [https://ostrojs.com/llms.txt](https://ostrojs.com/llms.txt) — feed this directly to your AI editor or agent for accurate OstroJS 2.x APIs and conventions.

---

## Contributing

We welcome contributions of all kinds—bug reports, documentation improvements, tests, and pull requests!

- Read our [Contributing Guide](https://github.com/ostrojs/.github/blob/main/CONTRIBUTING.md) and [Code of Conduct](https://github.com/ostrojs/.github/blob/main/CODE_OF_CONDUCT.md).
- Browse [`good first issue`](https://github.com/search?q=org%3Aostrojs+label%3A%22good+first+issue%22+is%3Aopen&type=issues) tickets across the organization to get started.
- Found a security vulnerability? Please review our [Security Policy](https://github.com/ostrojs/.github/blob/main/SECURITY.md) and report it privately to **security@ostrojs.com**.
