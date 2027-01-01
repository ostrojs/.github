# Security Policy

## Supported Versions

Only the latest **2.x** release line of OstroJS packages receives active security fixes.

| Version | Supported |
| :--- | :---: |
| `2.x` | ✅ |
| `< 2.0` | ❌ |

## Automated PR Security Audit

Every Pull Request across all `ostrojs` packages automatically runs the **`Automated Security Audit`** workflow (`reusable-ci.yml`) in a least-privilege (`contents: read`) sandbox alongside **Socket Security**:

1. **Secret & Credential Leak Scan** *(hard-fail)* — Blocks leaked AWS keys, GitHub tokens, npm tokens, Slack tokens, or private key blocks in PR diffs.
2. **Supply-Chain Lifecycle Guard** *(hard-fail)* — Blocks untrusted `preinstall` / `install` / `postinstall` / `prepare` scripts added to `package.json` from fork PRs.
3. **Production Dependency Audit (`npm audit --omit=dev`)** *(hard-fail on Critical, warning on High)* — Runs with `--ignore-scripts` so untrusted install scripts never execute during audit.
4. **Sensitive File & Static Sink Review** *(warning)* — Flags fork changes to `.github/workflows/*`, `.npmrc`, `LICENSE*`, and risky runtime sinks (`eval`, `new Function`, `rejectUnauthorized: false`, shell `exec`) for explicit Owner review.
5. **First-Time Contributor Gate & Branch Protection** — Fork PRs require maintainer approval before CI runs, direct pushes to `dev` and `master` are blocked, and npm releases use signed GitHub Actions OIDC (`--provenance`).

## Reporting a Vulnerability

Please **do not** report security vulnerabilities through public GitHub issues or Discussions.

Instead, email **security@ostrojs.com** with:
- Affected `@ostro/*` package(s) and version(s)
- Reproduction steps or proof-of-concept
- Potential impact and any suggested remediation

We will acknowledge receipt within **48 hours** and coordinate a responsible fix and disclosure.
