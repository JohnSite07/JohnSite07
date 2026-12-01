## Jean-Luc Sita Mbuya

**Full-Stack Developer · AWS Certified Solutions Architect – Associate** · Business Systems Developer at Prep Doctors · North York, ON, Canada

I build business systems on Node.js, React and PostgreSQL, run them on AWS with Terraform, and do most of my building in **Claude Code**: I write the specs, direct the agent, and review and test every change before it ships. Bilingual: French (native), English (fluent).

---

### What I work on

One of three developers on the **Activity Management Platform** at Prep Doctors: the booking, scheduling and operations system behind a multi-site medical and dental training organisation.

- Co-built a Node.js / Express and React monorepo of **300+ REST endpoints** across two backend services and two single-page apps: scheduling, resource allocation, evaluations, waitlists, role-based access control, audit trails and bulk data operations
- **Token ledger** (Nov 2026): moved every token write path onto expiring credit lots behind a feature flag, with refunds returned to their own lot, an hourly drift check on Lambda, and a scripted cutover of **885 students with zero failures**
- **Configuration Page** (Nov 2026): one settings store replacing **116 business rules hard-coded in 234 places**, read by both apps and the scheduled jobs, with change history, reset to defaults, per-location admin access, and a public API and webhooks
- **Analytics platform** (Oct 2026): a scheduled Lambda ETL from four sources into a PostgreSQL star schema with pseudonymised identifiers, and Grafana on ECS Fargate (run on demand) hosting 13 business and engineering dashboards that refresh every five minutes
- A **public REST API** with hashed, scope-based API keys, per-credential Redis rate limiting, idempotent retries, and HMAC-signed webhooks with secret rotation, delivery history and replay
- **Booking clash detection** across admin and student bookings that warns without ever blocking a booking
- Real-time admin updates over **Server-Sent Events** on Redis pub/sub, and one-command **ephemeral preview environments** for demonstrating features before merge
- Contributed to the **Terraform** that defines the AWS environment and to the **GitHub Actions** pipeline that gates every pull request (Jest and Vitest suites, linting, dependency audit, Terraform validation)

Worked on three live-system migrations completed with no rewrite: Vercel serverless to Express on EC2 behind an ALB (I prepared the AWS environment, provisioned as code with CloudFormation), Supabase to AWS RDS PostgreSQL behind a compatibility layer, and in-process cron to 14 Lambda jobs on EventBridge Scheduler.

> This work lives in private repositories owned by my employer, so it isn't linkable here. I'm glad to walk through the architecture and trade-offs in a conversation.

### Building with Claude Code

- **Team workflow (Prep Doctors):** I co-developed our Claude Code setup: project instructions and rules, 13 role-scoped agents with tool permissions withheld as a security boundary, 16 workflow commands from PRD writing through UAT to deployment, session hooks that sync the shared config and archive agent run logs, and MCP connections to Playwright, Serena and Linear. Agent-written code goes through the same review and test-gated pull requests as hand-written code, and every automated command stops short of the irreversible step.
- **How I work:** requirement → PRD with acceptance criteria → small, reviewable steps → tests and UAT → pull request. Releases ship behind feature flags and dark launches.
- **Personal:** a job-search web application on AWS, built in Claude Code with its own CLAUDE.md, commands, agents and rules: Express 5 and React, Cognito sign-in with MFA, a Claude agent on Amazon Bedrock AgentCore, CloudFront and EC2, Terraform across two AWS accounts, and keyless GitHub Actions deploys with automatic rollback.

---

### Stack

**Backend** Node.js · Express 5 · PostgreSQL (AWS RDS, functions and triggers) · Redis / ElastiCache · REST · JWT · RBAC · Joi / Zod · Python / Django

**Frontend** React 18 / 19 · Next.js 15 · TypeScript (one Next.js application) · Vite · TanStack Query · Zustand · Tailwind CSS · shadcn/ui + Radix · Recharts

**Cloud** AWS: EC2 · Auto Scaling · ALB · RDS · ElastiCache · Lambda · EventBridge · S3 · SES · AppConfig · Cognito · Secrets Manager · SSM · CloudWatch · ECS Fargate · CloudFront · Bedrock · Terraform · CloudFormation

**Testing and delivery** Jest · Vitest · Playwright · GitHub Actions (OIDC) · feature flags · Docker · PM2

**AI engineering** Claude Code (agents, commands, hooks, MCP) · Claude API · Amazon Bedrock and AgentCore

**Data** ETL into a star schema · Grafana · Power BI · HubSpot CRM API · bulk CSV import/export

---

### Before this

**Operations Administrator, Prep Doctors** (Sep 2025 – Jan 2026): replaced fragmented Excel workbooks with an AWS PostgreSQL database for 100+ users, and built and deployed the first Activities Management web application (Next.js 15, React 19, strict TypeScript on an Express API). Promoted to Business Systems Developer.

**Developer, CCS**, Kinshasa, DR Congo (Jun 2023 – Mar 2024): a secure Django application centralising inventory and sales for 50+ concurrent users, improving stock-tracking turnaround by about 40%.

### Education and certification

- **AWS Certified Solutions Architect – Associate** · 2026
- **Graduate Certificate, Business Information Technology**, Seneca Polytechnic, Toronto · completed August 2026, with Honours (GPA 3.8)
- **Information Technology: Systems Development**, Explore AI Academy, South Africa · 2022
- **National Diploma, Administrative Management**, Tshwane University of Technology, South Africa · 2022

### Elsewhere

[LinkedIn](https://linkedin.com/in/jean-luc-mbuya)
