# Exam Preparation — Adaptive assessments and AI-powered insight for K-12 schools

## Overview

**Exam Preparation** (internally "ExamPrep" / the Adaptive Assessment Analyzer) is a multi-tenant, B2B2C EdTech platform for K-12 schools, deployed live at [examprep.sentinal-ai.in](https://examprep.sentinal-ai.in). It serves four roles from one backend: **students** take tests and review results, **teachers** author and assign custom tests, **school admins** manage their own school (teachers, classes, students, billing), and a **super admin** owns the central question bank, schools, and platform-wide analytics.

The product runs two assessment modes. **Adaptive tests** draw from a platform-owned question bank where difficulty auto-adjusts per answer — a correct answer pulls the next question harder, a wrong one easier. **Custom tests** are teacher-authored, fixed-question sets assigned to specific classes or sections. After every test, students receive rule-based analytics plus a Groq-LLM narrative report covering strengths, weaknesses, and recommendations.

Multi-tenancy is enforced server-side: a school admin or teacher can never read or mutate another school's data (`_assert_school_scope`).

**Tech stack:** FastAPI + SQLAlchemy on Postgres 16 (backend), Next.js 16 + React 19 App Router (web), and Expo SDK 56 + Expo Router + NativeWind v5 (mobile). Three clients, one backend. AI reports run on Groq (llama-3.3-70b); email via Resend; payments via Razorpay; the whole stack is self-hosted on a Contabo VPS behind Caddy via Docker Compose.

## Problem Statement

Indian K-12 schools largely assess students with one-size-fits-all paper tests that reveal a final score but little about *why* a student struggles or which topics to revisit. [NEEDS CONFIRMATION] Static tests also fail to calibrate to ability — strong students coast through easy items while weaker students stall on questions far above their level, so neither group gets a precise read on their gaps. [NEEDS CONFIRMATION]

Exam Preparation was built to close that gap on two fronts. First, **adaptive testing** that tunes difficulty to each student in real time, producing a sharper, faster signal of true ability. Second, **plain-English AI reports** that translate raw accuracy-by-topic numbers into guidance a student — or a parent — can act on, including the landing page's framing of an "AI report ready — plain-English summary for parents." For schools, the goal is to give admins and teachers a managed, multi-tenant assessment system with per-class analytics, rather than a generic quiz tool. [NEEDS CONFIRMATION]

## Case Study

**Architecture.** A single FastAPI backend exposes routers per concern — `auth`, `auth_mobile`, `questions`, `adaptive`, `custom`, `reports`, `analytics`, `schools`, `billing`, `plans_billing`, and `users` — over a ~30-table Postgres model spanning identity, the question bank, the assessment engine, results/AI, and two separate money domains (student attempt packs and school subscriptions).

**Adaptive engine.** The `adaptive_engine` service drives a difficulty ladder and scoring, with endpoints for `start`, `next`, `current-question`, and `submit`. An anti-cheat `_auto_flag` watches for tab-switches and implausibly fast answer times — notably, speed alone never flags a session; it only triggers when paired with tab-switching, a deliberate decision to avoid false positives on quick-but-honest students.

**Role dashboards & analytics.** The `analytics` router serves scoped views — `/student/me` (rank, by-difficulty, timing, focus areas), per-teacher performance, a `/school` aggregate with grade/section/subject/date filters, and a `/platform` view for the super admin. Teachers are limited to their own sections via `TeacherSection`.

**Billing & trial.** Students get 3 free adaptive attempts/month via an idempotent scheduled credit job (1st of month, 00:00 UTC) plus paid attempt packs through Razorpay. Schools subscribe to Starter / Pro / Enterprise plans with caps enforced server-side (a `402` when exceeded), and GST invoices are rendered as cached PDFs (WeasyPrint + Jinja). A planned 14-day trial with card capture is parked pending a Razorpay account.

**Notable engineering decisions.** Web auth uses **httpOnly cookies** (`ep_access` / `ep_refresh`) with a `proxy.ts` middleware route guard and no localStorage tokens; mobile uses Bearer tokens in `expo-secure-store`. Both share refresh-token rotation with **reuse detection** — replaying a revoked `jti` revokes the entire token family and forces re-login. There is **no Alembic**: migrations run on every startup via `main.py:_apply_pending_migrations()` using idempotent `ADD COLUMN IF NOT EXISTS` statements and marker-guarded backfills, which also seeds the super admin, the three plans, and a compact demo dataset. A strict **parity rule** ships every student/teacher feature on both web and mobile, with super-admin tooling intentionally web-only.

## Screenshots

![Landing page](screenshots/01-landing.png)
*Marketing home — cyan-brand landing with persona-switching dashboard mockups.*

![Login with one-click demo accounts](screenshots/02-login.png)
*Login screen with one-click demo accounts for each role.*

![School admin dashboard](screenshots/06-school-dashboard.png)
*School admin dashboard — manage teachers, classes, students, and billing within one tenant.*

![Super admin dashboard](screenshots/07-admin-dashboard.png)
*Super admin dashboard — central question bank, schools, users, and platform-wide analytics.*
