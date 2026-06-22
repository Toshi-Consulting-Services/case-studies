# Cyber Security — Continuous, automated black-box penetration testing with on-demand reports

## Overview

Cyber Security is a scheduled, automated penetration-testing pipeline with a login-protected web report viewer, deployed live at https://pentest.sentinal-ai.in. It runs a multi-stage black-box audit against a configured set of web targets, diffs each run against the previous baseline, and renders a polished HTML and PDF report for every scan.

The service is a single FastAPI application (`Toshi Pentest Scanner`, v2.1) packaged as a hardened Docker container. The stack is:

- **FastAPI + Uvicorn** (Python 3.12) for the API and web viewer.
- **httpx** as the async HTTP engine for every probe; **Jinja2** for report templating; **WeasyPrint** to render the HTML report into a paginated A4 PDF.
- **Docker Compose** for deployment, with the container bound to the internal Docker bridge (`172.17.0.1:8089`) so an external scheduler (n8n) can call the scan endpoints from inside the host while the public dashboard sits behind a reverse proxy.
- **Cookie-based auth** using an env-driven HMAC token.

Scans persist to a mounted `/data/reports/` volume, so report history survives container restarts. A scheduled run fires on a recurring cadence (the dashboard advertises "every 12 hours"), and an operator can also trigger an immediate scan from the dashboard or via the API.

## Problem Statement

Traditional penetration tests are point-in-time engagements: expensive, scheduled quarterly or annually, and stale the moment infrastructure changes. Between engagements, infrastructure drifts — a new deploy reintroduces a missing security header, a TLS certificate slides toward expiry, a debug `/.env` route gets shipped, or a freshly built JS bundle leaks an API key.

Cyber Security was built to close that gap with *continuous* automated scanning: cheap to run, repeatable, and producing reports a non-specialist can read. [NEEDS CONFIRMATION] The motivation was to give a small portfolio of production sites ongoing, low-cost security regression coverage rather than relying on one-off audits. The diff-against-baseline model means each report highlights what is *new* since the last run, turning a scanner into a security-regression tripwire rather than a wall of repeated noise.

## Case Study

**The scan pipeline.** The audit is composed of ten stages, each exposed as its own `POST /scan/{stage}` endpoint and also runnable together via the composite `POST /scan`:

1. `recon` — DNS A-record resolution plus subdomain enumeration via Certificate Transparency logs (crt.sh).
2. `tls` — TLS protocol version and certificate-expiry checks (flags expired, <14-day, and weak TLS 1.0/1.1).
3. `headers` — security-header audit (HSTS, CSP, X-Frame-Options, etc.) and `Server`/`X-Powered-By` fingerprint leaks.
4. `cookies` — `Set-Cookie` flag analysis for missing `Secure` / `HttpOnly` / `SameSite`.
5. `methods` — HTTP method enumeration, flagging TRACE (XST risk) and other dangerous verbs.
6. `js-secrets` — fetches `/_next/static/` JS chunks and regex-sweeps them for hard-coded credentials and live API keys (OpenAI, Groq, Stripe, AWS, Slack, GitHub, Google).
7. `api-docs` — detection of exposed Swagger/OpenAPI/Redoc schemas.
8. `paths` — sensitive-path disclosure probes (`.env`, `.git/config`, SQL dumps, `server-status`, etc.).
9. `auth-probes` — login-endpoint rate-limit and user-enumeration sanity checks.
10. `cves` — tech-stack fingerprinting (e.g. Next.js build-ID disclosure).

Every stage is pure async Python over `httpx` — there is no external `nmap`/`nuclei` dependency; the scanner implements its own probes. The composite `/scan` runs all ten stages concurrently with `asyncio.gather`, then aggregates.

**Scheduling.** Targets default to a configurable `DEFAULT_TARGETS` env list. A recurring scheduled run drives the pipeline (advertised as every 12 hours on the dashboard), and `POST /scan/run-now` lets an operator kick off a scan against the default targets directly from the dashboard. A `/scan-and-email` alias is retained for back-compat with the original n8n workflow — the email-digest path has since been dropped in favour of the persisted report viewer.

**Auth model.** UI routes are gated by an HTTP middleware. Login compares submitted credentials with `hmac.compare_digest` against env-supplied `AUTH_USER`/`AUTH_PASS`, then issues an HMAC-SHA256 token (`HMAC(AUTH_SECRET, "user:pass")`) as a 30-day cookie set `HttpOnly`, `Secure`, `SameSite=Lax`. The scan API, health probe, and raw findings JSON are deliberately bypassed so the internal scheduler can reach them without a session.

**Report generation.** Each aggregate diffs current findings against a persisted `last-findings.json` baseline (stable per-finding hash keys) to compute *new* and *resolved* counts. `write_report` renders `report.html` via Jinja2 and converts it to PDF with WeasyPrint, persisting `{id}.html`, `{id}.pdf`, and `{id}.meta.json` under `/data/reports/`. Reports group findings by target and severity (CRITICAL→INFO).

**The dashboard.** `GET /reports` lists every stored report with date, target count, a colour-coded severity breakdown, and a new/resolved delta. `GET /reports/{filename}` serves the HTML or PDF with strict filename validation against path traversal.

**Hardening.** Following an earlier incident, the container runs as a non-root user with `cap_drop: ALL`, `no-new-privileges`, `noexec` tmpfs, and strict memory/PID limits.

## Screenshots

![Secure login](screenshots/01-login.png)

![Scan dashboard — report history](screenshots/02-scan-dashboard.png)

![Generated pentest report](screenshots/03-report.png)
