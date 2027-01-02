# OstroJS Human Code Reviewer Guide & Onboarding

Thank you for helping review pull requests across the OstroJS ecosystem! Great code review protects architecture and quality while making contributors excited to come back and contribute again.

Every reviewer follows this guide together with [`ARCHITECTURE.md`](ARCHITECTURE.md).

---

## 1. Reviewer Philosophy (High Standards, Zero Frustration)

1. **No Undocumented Personal Preferences:** Only request changes backed by [`ARCHITECTURE.md`](ARCHITECTURE.md), [`CONTRIBUTING.md`](CONTRIBUTING.md), real bugs, security risks, or missing test coverage. If a pattern preference is not written down yet, do not block the PR on it — open a Discussion to update `ARCHITECTURE.md` instead.
2. **Small-PR Escape Hatch:** Never ask a contributor submitting a small bug fix or `good first issue` (< 30 changed lines) to refactor surrounding legacy code. Keep feedback strictly scoped to the PR diff and open a separate follow-up issue for legacy cleanup.
3. **Always Show the Expected Pattern:** Never leave vague comments like *"not SOLID"* or *"use a better pattern."* Link the relevant section of `ARCHITECTURE.md` and give a 2–4 line concrete example.
4. **Kind, Direct, Actionable Tone:** Thank contributors for their time, acknowledge what they got right, and clearly separate blockers from optional suggestions.

---

## 2. Comment Severity Prefixes

Prefix every review comment so contributors immediately know what is required vs. optional:

- **`blocker:`** — Must be fixed before approval (bug, security issue, broken/missing test for new branch, production `build/` path bug, clear violation of `ARCHITECTURE.md` on a new feature).
- **`suggestion:`** — Meaningful clarity, SOLID, or maintainability improvement. Open to discussion; does not automatically block if the contributor has a good reason.
- **`nit:`** — Minor optional polish (naming, phrasing, small cleanup). **Never blocks approval.**

---

## 3. The 5-Step PR Review Rubric

Review every PR in this exact order (typically 5–10 minutes):

### Step 1 — Policy, Scope & CI Summary
- Does the PR target **`dev`** (never `master`)?
- Does it link and match the target issue (e.g., `Closes #123`) without unrelated file churn?
- Check the **CI Job Summary** first: review the **Security Audit**, **Architecture & Code Quality (Diff-Only)** advisories, and Jest test/coverage output.
- Confirm package `README.md` files were not expanded (full docs belong in [`ostrojs/docs`](https://github.com/ostrojs/docs); `ostrojs/installer`, `starters`, `integration-tests`, `docs`, and `ostrojs.com` are allowed to update their own READMEs where appropriate).

### Step 2 — Architecture & Pattern Fit (`ARCHITECTURE.md`)
- If adding a pluggable backend/driver/engine, does it use OstroJS's **`Manager` + `create<Name>Driver()`** or **Strategy** pattern instead of growing a core `switch` / `if-else` chain?
- Are shared interfaces placed in `@ostro/contracts` where appropriate and services wired through `*ServiceProvider.ts`?
- Does the change preserve backward compatibility for existing public APIs?

### Step 3 — SOLID & Maintainability
- Are functions focused with shallow nesting (guard clauses / early returns, depth ≤ 3)?
- Are dependencies injected or resolved via `$app` rather than hardcoded singletons?
- Is there duplicated logic that should be extracted into a small helper?

### Step 4 — Runtime, Security & Cross-Platform Edge Cases
- **Published `build/` Layout:** Does relative file/path loading work both in `src/` (tests) and in `build/` (where compiled JS sits alongside `package.json`)?
- **Security:** Are CLI/shell inputs allowlisted or safely escaped? No secrets, no unsafe `eval`/`Function`, no unvalidated path traversal?
- **Cross-Platform:** Does filesystem/process code work on Linux, macOS, and Windows?

### Step 5 — Tests & Coverage
- Do unit tests exercise both happy paths **and** error/fallback branches (`catch` blocks, invalid inputs, edge cases)?
- Does coverage stay at **100%** (or improve) on all touched files?
- Are tests deterministic and offline (no live network/DB dependencies, temp directories cleaned up in `finally`)?

---

## 4. Approval & Merge Rules

- **First-Time Contributor CI Runs:** Inspect the diff for security issues (workflow tampering, `package.json` lifecycle scripts, malicious code) **before** clicking **Approve and run** on GitHub Actions.
- **Draft PRs:** Review and leave helpful feedback (`Comment`), but wait until the author marks the PR **Ready for review** before approving/merging.
- **Merge Method:** Always **Squash and merge** into **`dev`** with a clean Conventional Commit title (`feat:`, `fix:`, `test:`, `refactor:`, `chore:`).
- **Owner-Only Boundaries:** Only the Organization Owner (`@amarksingh`) promotes `dev` → `master` / `2.x`, publishes npm releases, or approves changes to `.github/workflows/`, `package.json`, and `SECURITY.md`.

---

## 5. Human Reviewer Onboarding Ladder

OstroJS onboards human reviewers gradually through the teams defined in [`GOVERNANCE.md`](GOVERNANCE.md):

1. **Eligibility (`@ostrojs/contributors` → `@ostrojs/triage`):**
   - Have **3+ clean merged PRs** across `ostrojs/*` demonstrating strong alignment with `ARCHITECTURE.md` and testing standards.
2. **Onboarding Preparation (15 minutes):**
   - Read [`ARCHITECTURE.md`](ARCHITECTURE.md), this `REVIEWER_GUIDE.md`, and [`GOVERNANCE.md`](GOVERNANCE.md).
   - Pick **1–2 packages** you know well (e.g., `validation`, `installer`, `permission`, `cache`) rather than the entire organization at once.
3. **Shadow Review Phase (3–5 PRs as `@ostrojs/triage`):**
   - Review incoming PRs on your chosen package(s) first using the **5-Step Rubric** and post a `Comment` review with `blocker:` / `suggestion:` / `nit:` tags.
   - The Project Owner (`@amarksingh`) reviews both the PR and your review feedback to calibrate edge cases, pattern calls, and tone.
4. **Graduation to `@ostrojs/maintainers` (Scoped `Write` Access — Zero Settings Control):**
   - After **5+ accurate, constructive shadow reviews**, you are added to `@ostrojs/maintainers` with the **`Write`** role scoped to your 1–2 owned package(s) and listed in `.github/CODEOWNERS` for `/src/` and `/test/`.
   - This allows approving CI runs and squash-merging PRs into **`dev` ONLY** — repository/org **Settings, Secrets, Rulesets, `.github/workflows/`, `package.json`, `master` / `2.x` releases, and npm publishing remain strictly Owner-only (`@amarksingh`)**.

Interested in becoming a reviewer? Submit the **[1-Click Team Onboarding Form](https://github.com/ostrojs/ostro/issues/new?template=team_onboarding.yml)** once you have 3+ merged PRs (our automated bot will verify your contributions immediately)!
