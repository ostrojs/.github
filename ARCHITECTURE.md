# OstroJS Architecture & Code Design Standards

This document is the single source of truth for **design patterns, SOLID principles, branching conventions, and packaging rules** across all `github.com/ostrojs` packages.

Contributors and code reviewers use this guide together so every package stays consistent, testable, and idiomatic — without relying on undocumented personal preferences.

---

## 1. Core Architectural Patterns in OstroJS

OstroJS is a modular, Laravel-inspired TypeScript ecosystem. New features should fit the existing pattern already used by the target package:

| Pattern | When to Use | Real OstroJS Examples |
| :--- | :--- | :--- |
| **Manager + Driver / Adapter** | Extensible engines or pluggable backends (storage, cache, auth guards, views, sessions, loggers, hashers, handlers) | `@ostro/support/manager` → `CacheManager`, `FilesystemManager`, `ViewManager`, `SessionManager`, `AuthManager`, `HashManager`, `LogManager`, `HandlerManager` |
| **Abstract Factory + Dialect Subclasses** | Multi-dialect protocol/SQL engines sharing a common base lifecycle | `@ostro/database`: `ConnectionFactory` → `*Connection`, `*Connector`, `*Grammar`, `*Processor`, `*Builder` |
| **Strategy Pattern** | Interchangeable execution or formatting algorithms selected at runtime | `@ostro/server`: `serverless/strategies/{forkStrategy,processStrategy,threadStrategy,vmStrategy}` + `LambdaWorker.create()` |
| **ServiceProvider + IoC Container** | Bootstrapping a package, binding singletons/aliases into `$app`, registering CLI commands, and publishing stubs | `*ServiceProvider.ts` (`register()` for bindings, `boot()` for listeners/gates/publishables via `publishes()`) |
| **Contracts (`@ostro/contracts`)** | Shared public interfaces decoupled from concrete implementations | `@ostro/contracts/src/<domain>/*.ts` |
| **Facades, Macroable & Concerns** | Ergonomic static container proxies, runtime extensibility, and shared behavior composition | `@ostro/support/facades/*`, `Macroable`, `implement()` with `concerns/` or `traits/` |
| **CLI Commands & Dual Stubs** | Console & scaffolder commands | Extend `Command` or `GeneratorCommand` (`@ostro/console`) with paired `.stub` (JS) and `.ts.stub` (TS) templates |
| **Middleware & Domain Exceptions** | HTTP/request pipeline interceptors and explicit failure modes | `src/middleware/*` and typed classes in `src/exceptions/` (never throw raw strings) |

---

## 2. Branching & Dispatch Decision Matrix

To avoid mixing incompatible styles across contributors (giant `switch` vs nested `if/else` vs adapters), follow this decision table:

| Situation | Preferred OstroJS Pattern | Avoid |
| :--- | :--- | :--- |
| **Extensible / pluggable drivers or backends** | **Manager + Driver** (`extends Manager`, `create<PascalName>Driver()`, `extend()`) | Adding new `case` or `else if` branches inside a central dispatcher |
| **Pluggable runtime algorithms** | **Strategy classes** under `strategies/` + thin factory | Monolithic multi-mode functions with mode flags |
| **Fixed finite lookup** (3–8 static keys, status/format maps) | **Typed lookup map** (`Record<Key, HandlerOrValue>`) or a compact `switch` whose `default` throws `InvalidArgumentException` | Long `if / else if / else if` chains |
| **Simple preconditions / validation** (1–2 checks) | **Guard clauses with early return** (keep nesting depth ≤ 3) | Deeply nested `if { if { if { ... } } }` pyramids |

### Good vs. Bad Example (Adding a New Backend Driver)

**Avoid** adding branching directly into core methods:
```ts
// ❌ Violates Open/Closed — grows forever and cannot be extended by users
public resolve(driver: string, config: Record<string, any>) {
    if (driver === 'memory') return new MemoryStore();
    else if (driver === 'file') return new FileStore(config);
    else if (driver === 'redis') return new RedisStore(config);
    else if (driver === 'memcached') return new MemcachedStore(config);
    throw new Error('Unknown driver');
}
```

**Prefer** OstroJS's `Manager` convention (`@ostro/support/manager`):
```ts
// ✅ Open/Closed — Manager dynamically invokes create<PascalName>Driver() and supports extend()
class CacheManager extends Manager {
    public $type: string = 'cache';

    public createRedisDriver($config: Record<string, any>): CacheAdapter {
        return this.adapt(new RedisStore(new RedisClient($config), $config, this.getPrefix() || ''));
    }
}
```

---

## 3. SOLID Principles in OstroJS

1. **Single Responsibility (S):**
   - Keep classes, controllers, middleware, and CLI commands focused on one responsibility.
   - Extract parsing, validation, formatting, or filesystem helpers into focused methods/modules instead of growing 150-line functions.
2. **Open/Closed (O):**
   - Extend behavior via `Manager.extend()`, `create<Name>Driver()`, Strategy classes, `Macroable`, or `ServiceProvider` bindings instead of editing unrelated core conditionals.
3. **Liskov Substitution (L):**
   - Every driver/adapter must strictly uphold its `@ostro/contracts` interface (return shapes, async/sync semantics, and error types).
4. **Interface Segregation (I):**
   - Keep `@ostro/contracts` interfaces lean and role-specific. Do not force unrelated methods onto existing contracts.
5. **Dependency Inversion (D):**
   - Inject dependencies through constructors or resolve them from `$app` (`this.$app.make(...)`) instead of hardcoding global concrete singletons inside business logic. This keeps every package testable offline with mocks/stubs.

---

## 4. Code Style, Structure & Packaging Rules

These rules apply to **new and modified code** (do not refactor untouched legacy files in unrelated PRs):

- **File Naming:** Use `camelCase.ts` for new TypeScript source files (match existing file casing only when editing legacy files).
- **Indentation & Formatting:** 4 spaces for TypeScript source files; avoid unrelated whitespace churn.
- **Strict Types & JSDoc:** Provide explicit return types on public methods and concise JSDoc comments on exported classes/methods. Avoid introducing unnecessary `any` on new public APIs.
- **Error Handling:** Throw typed `Error` or domain exception subclasses (e.g., `InvalidArgumentException` from `@ostro/support/exceptions/invalidArgumentException`), never raw strings.
- **Logging:** Avoid leaving stray `console.log` calls in library `src/` modules (CLI packages `@ostro/installer` and `@ostro/console` are expected to write to stdout/stderr).
- **Cross-Platform Safety:** Any filesystem or CLI execution logic must work on both POSIX (Linux/macOS) and Windows (`path.join`, `os.tmpdir()`, quoted arguments, no unescaped user input in shell commands).
- **Published `build/` Layout Safety:** Core packages run `npm run build` (`tsc --noEmit && rm -rf build && ostro-build --prepare`) and publish from `cd build && npm publish` (except `@ostro/mix` and `@ostro/vite`, which publish from repo root). Inside `build/`, compiled `index.js` and `package.json` live in the **same directory** — never hardcode `join(__dirname, '..', 'package.json')` without checking `join(__dirname, 'package.json')` first.

---

## 5. Testing & Coverage Expectations

- Every bug fix or feature must include unit tests covering **both happy paths and error/fallback branches**.
- Target **100% coverage** (`Statements`, `Branches`, `Functions`, `Lines`) on all new and modified code.
- Tests must run **offline and deterministically** (mock external databases, HTTP/GitHub endpoints, and cloud SDKs; use `os.tmpdir()` and clean up in `finally` blocks).
- Never break existing public APIs or exports without an approved breaking-change discussion.

---

## 6. Automated CI vs. Human Review

OstroJS splits quality checks into two tiers so contributors are **protected from regressions without being frustrated by noisy failures**:

- **Hard-Fail CI Checks (Block Merge):**
  - `npm test` (unit test suite)
  - `npm run build` (`tsc --noEmit` + `ostro-build --prepare`)
  - `Check PR Source` (PR must target `dev` from a fork/branch)
  - Security Audit hard-fails (leaked secrets/tokens, untrusted fork npm lifecycle hooks, `critical` production vulnerabilities)
- **Advisory Diff-Only Checks (Warnings + Job Summary — Never Block Legacy Code):**
  - Inspects **only files/lines added or modified in the PR** for missing accompanying tests, large `switch` blocks (5+ cases), deep nesting (≥ 4 levels), oversized new files (> 350 lines), `../package.json` build-path gotchas, raw string throws, stray `console.log` in library code, and package `README.md` edits.
  - Human reviewers use these advisories alongside [`REVIEWER_GUIDE.md`](REVIEWER_GUIDE.md) to give helpful, proportional feedback.
