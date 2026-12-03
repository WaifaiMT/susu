# Security tooling

**Status (2026-12-03):** written, and the GitHub settings part is on. The CI steps (Gitleaks, `npm audit`, Semgrep, ZAP), headers and rate limiting are still to do; each gets its own pull request, and this page is updated as it lands.

| Done | What |
|---|---|
| ✅ | Private vulnerability reporting (see [SECURITY.md](../SECURITY.md)) |
| ✅ | Secret scanning + push protection |
| ✅ | Dependabot alerts + security updates. The first scan found 3 alerts, all dev-only through ESLint (`cross-spawn`, `minimatch`); fixed with `npm audit fix`, `npm audit` now clean |
| ✅ | CodeQL default setup (Actions, JavaScript/TypeScript). The first scan found one medium alert: CI had no `permissions:` block, so `GITHUB_TOKEN` had default write access. Fixed with `contents: read` |

The [threat model](https://github.com/WaifaiMT/susu/wiki/Threat-Model) covers people trying to cheat a susu: a collector, a treasurer, a member, or someone outside the group. This page covers the other side: **mistakes in the code and its dependencies** that would let any of them in. The goal is that CI catches the common ones on every pull request, so security isn't a one-off review.

## The plan at a glance

| # | Layer | Tool | Runs | Blocks a merge? |
|---|---|---|---|---|
| 1 | Dependencies | Dependabot alerts + updates, `npm audit` | every PR + weekly | Yes, for high/critical in production dependencies |
| 2 | Secrets | GitHub secret scanning + push protection, Gitleaks | every push | Yes |
| 3 | Code (SAST) | CodeQL, Semgrep | every PR + weekly | Yes, for high-severity findings |
| 4 | Running app (DAST) | OWASP ZAP baseline scan | every PR, against the CI build | Warn first, then block once the baseline is clean |
| 5 | HTTP headers | Security headers in `next.config.ts`, checked by ZAP | every PR | Yes, once added |
| 6 | Manual review | OWASP ASVS Level 1, then the Level 2 parts that matter for money | before each release | Not automated |

## 1. Dependencies

**What it catches:** a package Susu uses (directly or through another package) with a published vulnerability.

- Turn on **Dependabot alerts** and **security updates** in the repo settings.
- Add `.github/dependabot.yml` for weekly version updates of `npm` and `github-actions`, grouped so it opens a few PRs, not dozens.
- Add a CI step: `npm audit --omit=dev --audit-level=high`. Only production dependencies fail the build. Dev-only advisories are reviewed but don't block, because they never ship.

**Triage rule:** fix by upgrading. If there's no fix yet and the vulnerable code path isn't reachable from Susu, record why in the PR and set a date to check again.

## 2. Secrets

**What it catches:** a payment key, database URL or token committed by mistake.

- Turn on **secret scanning** and **push protection** (free for public repos). Push protection stops a push that contains a known key format, such as a Paystack secret key.
- Add **Gitleaks** in CI as a second check that also covers generic patterns (`DATABASE_URL=postgres://user:pass@...`).
- `.env` is already git-ignored and live keys are refused at startup (see the threat model). This layer is for the mistake where a key ends up in a test, a script or a screenshot.

**If one leaks:** rotate the key at the provider first, then remove it from history. Removing it from git doesn't un-leak it.

## 3. Static analysis (SAST)

**What it catches:** risky patterns in Susu's own code: SQL built from strings, unsafe redirects, user input reaching dangerous sinks, missing checks.

- **CodeQL** (GitHub's own analyzer, free for public repos) with the `security-extended` query suite for JavaScript/TypeScript.
- **Semgrep** with the community rules for TypeScript, React and Next.js, plus a few **Susu-specific rules** that encode this codebase's invariants:
  - Every server action and page under `src/app/o/[slug]/` must call `requireOrg` (or `requireUser`) before touching data. Authorization never comes from the client.
  - No raw SQL with template-string interpolation outside `src/db/`. Queries go through Drizzle or parameters.
  - Tenant queries must go through the tenant helpers in `src/db/tenant.ts`, never a hand-built `search_path`.
  - The ledger is append-only: no `UPDATE` or `DELETE` on ledger tables anywhere in `src/`.

Custom rules are the most valuable part: generic scanners don't know what "can't reach another group's data" means here.

## 4. Dynamic scan of the running app (DAST)

**What it catches:** problems you only see over HTTP: missing headers, cookie flags, information leaks in error pages, reflected input.

- In CI, after `npm run build`, start the app against the CI Postgres with the seed data, then run the **OWASP ZAP baseline scan** (`zaproxy/action-baseline`). The baseline scan is passive: it crawls and inspects responses without attacking.
- Keep a `.zap/rules.tsv` file so accepted findings are written down with a reason, not silently ignored.
- Start in **warn-only** mode. Once the first run's findings are fixed or accepted, make it block.
- Later: an authenticated scan (signed in as the seeded collector), so ZAP sees the pages behind sign-in.

## 5. HTTP security headers

**Known gap:** `next.config.ts` sets no security headers today. Add them through `headers()`:

- `Content-Security-Policy` (start in report-only mode; Next.js needs care with inline scripts, so follow the CSP guide in `node_modules/next/dist/docs/` for this version)
- `Strict-Transport-Security`
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy` (deny camera, microphone, geolocation)
- `frame-ancestors 'none'` in the CSP, so Susu can't be framed for clickjacking

ZAP (layer 4) then checks they stay in place.

## 6. Manual review against OWASP ASVS

Tools miss logic bugs, and in a money app the logic bugs are the dangerous ones. Before each release, review against **OWASP ASVS Level 1**, plus the Level 2 sections on access control, session management and business logic. Write the results up as a wiki page (what was checked, what was found, what was fixed).

Hands-on tests to run against a local copy (and only a local copy):

| Test | What to try | Expected |
|---|---|---|
| Cross-group access | Signed in as a member of group A, request group B's pages, actions and IDs | 404 everywhere, nothing from B's schema |
| Role escalation | As a treasurer, call the collector's server actions directly (bypassing the UI) | Refused on the server |
| CSRF on server actions | Submit a server action from another origin | Refused. Next.js checks the `Origin` header on server actions; confirm this version still does |
| Open redirect | `/sign-in?next=//evil.example` and variants | Falls back to `/orgs` (`safeNext`) |
| Webhook forgery and replay | Unsigned, wrongly signed, and replayed webhooks | 401 / no change (see the threat model) |
| Race conditions | Fire two payout requests for the same round at once | Exactly one payout (database constraint) |
| Amount tampering | Change the amount or phone number in a contribution request | Server uses the cycle's locked amount and the member's own number |

## Known gaps to fix

Found while writing this page:

- [ ] **No rate limiting on sign-in.** Password guessing is only limited by bcrypt's cost. Add per-IP and per-account limits (a Postgres-backed counter is enough; no Redis needed). The threat model lists rate limiting as out of scope for the demo; this moves it in.
- [ ] **No security headers** (layer 5).
- [ ] **No `SECURITY.md` policy enabled on GitHub.** Turn on private vulnerability reporting in the repo settings so the link in `SECURITY.md` works.

## Order of work

1. Secrets and dependencies (layers 1–2): about an hour, mostly settings.
2. CodeQL, then Semgrep with the four Susu rules (layer 3).
3. Security headers, then the ZAP baseline in warn-only mode (layers 4–5).
4. Sign-in rate limiting.
5. ASVS review and the wiki write-up (layer 6).
