## Jean-Luc Sita Mbuya

**Full-Stack & Cloud Platform Engineer** · Business Systems Developer at Prep Doctors · North York, ON, Canada

I own systems end to end — the application code, the AWS infrastructure under it, the CI/CD that ships it, and the AI-augmented tooling that speeds all three up. Bilingual: French (native), English (fluent).

---

### What I build

Developer of the **Activity Management Platform** at Prep Doctors — a booking, scheduling and operations system running the end-to-end logistics of a multi-site educational organisation.

- **~250 REST endpoints** across two Express services and two React single-page apps — resource allocation, scheduling, evaluation rubrics, waitlists, RBAC, audit trails and bulk data operations
- A **public REST API** with checksummed keys hashed at rest, scope-based authorization, per-credential Redis rate limiting, client-supplied idempotency for safe retries, and HMAC-signed outbound webhooks with secret rotation, delivery history, replay and a publish circuit breaker
- The **entire AWS footprint as Terraform**, organised by lifecycle, with S3 remote state, pinned providers, and prefix-scoped IAM policies that make automation structurally incapable of touching legacy production
- **120+ Jest suites** behind a GitHub Actions pipeline that gates every pull request: backend and frontend tests with coverage artifacts, linting, dependency audit, `terraform fmt` and `validate`, plus a size guard that catches a deploy-breaking EC2 UserData overflow in CI rather than after the AMI is baked
- Real-time admin updates over **Server-Sent Events** on Redis pub/sub — ticket-based auth, branch-scoped fan-out, per-principal connection limits, load-balancer-safe heartbeats
- **One-command ephemeral preview environments**: a disposable Cognito-gated EC2 instance per prototype with containerised Postgres and Redis, ALB routing, DNS and a TTL self-destruct — so features get demonstrated before merge without touching shared environments

**Three live-system migrations, no rewrite:** Vercel serverless → Express on EC2 Auto Scaling behind an ALB · Supabase → AWS RDS PostgreSQL, behind a compatibility layer so no controller code changed · in-process cron → 14 Lambda jobs on EventBridge Scheduler.

That last one taught me the most: a two-and-a-half-hour total outage that produced **zero** dead-letter-queue messages. The fix wasn't code — it was making per-function CloudWatch error alarms and a written onboarding checklist mandatory for every new job.

> Most of this lives in private repositories owned by my employer, so it isn't linkable here. I'm glad to walk through the architecture and the trade-offs in a conversation.

### AI-augmented engineering

I run a governed AI development ecosystem in Claude Code: **13 role-scoped agents** whose tool permissions are deliberately withheld as a security boundary, **13 workflow commands** spanning PRD authoring through UAT to deployment, self-auditing run logs archived to S3, and MCP integrations (Playwright, Serena, ClickUp) for automated UAT and task triage. Every automated command stops short of the irreversible step.

---

### Stack

**Backend** Node.js · Express 5 · PostgreSQL (AWS RDS) · Redis / ElastiCache · REST design · JWT · role-based access control · idempotency · rate limiting · Joi · Python / Django

**Cloud & Infrastructure** AWS — EC2 · Auto Scaling · ALB · RDS · ElastiCache · Lambda · EventBridge Scheduler · S3 · SES · AppConfig · Cognito · Secrets Manager · SSM · CloudWatch · Route 53 · IAM — with **Terraform** and immutable AMI-based deployment

**Testing & CI/CD** Jest · test-gated pull requests · GitHub Actions · OIDC federated (keyless) deploys · AMI baking with Launch Template versioning and ASG instance refresh · ephemeral preview environments · CloudWatch alarms and metric filters · Docker · PM2

**Frontend** React 18 · Vite · TanStack Query · Zustand · Tailwind CSS · shadcn/ui + Radix · React Hook Form + Zod · Recharts · dnd-kit

**Integration & Data** HubSpot CRM API · Supabase · inbound and outbound webhooks · bulk CSV import/export · transactional email (SES) · S3 presigned uploads · Power BI

**Practices** npm-workspace monorepo · PRD-driven delivery · feature flags and dark launches on AppConfig · audit logging · security review · incident-driven guardrails · technical documentation

---

### Before this

**Operations Administrator, Prep Doctors** (Sep 2025 – Jan 2026) — replaced fragmented Excel workbooks with a managed AWS PostgreSQL database for 100+ users, built the first Activities Management web app with Power BI reporting, and led the Richmond Hill facility IT overhaul. Promoted to Business Systems Developer on the strength of it.

**Developer, CCS** — Kinshasa, DR Congo (Jun 2023 – Mar 2024) — a secure Django application centralising inventory and sales for 50+ concurrent users, improving stock-tracking turnaround by ~40%.

### Education

- **Graduate Certificate, Business Information Technology** — Seneca Polytechnic, Toronto · expected Fall 2026
- **Information Technology, System Developer Certificate** — Explore AI Academy, South Africa · 2022
- **National Diploma, Administrative Management** — Tshwane University of Technology, South Africa · 2022

### Elsewhere

[LinkedIn](https://linkedin.com/in/jean-luc-mbuya)
