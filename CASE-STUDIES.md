# Case Studies — Bruno Pueyo

Sanitized public showcases. Honest framing: products built end to end, pre-launch, no invented users or revenue. Code stays private; these pages + landing pages + demos are the public proof.

---

## CalibraPro — Multi-tenant B2B SaaS for calibration labs
calibrapro.com.br

**Problem.** Weighing-instrument service shops run on paper, WhatsApp and spreadsheets. Generic ERPs don't understand calibration: certificates expire unnoticed, service orders get lost, parts/warranty/billing disconnect.

**What I built.** A multi-tenant SaaS where the service order is the axis of the operation: customers, equipment, calibration certificates (PDF with public QR), technical reports, inventory, finance, fiscal documents (NFS-e), WhatsApp integration, Telegram AI bot, PWA/offline, public customer portal and SaaS superadmin.

**Engineering decisions that matter**
- Tenant isolation in the database: Supabase/PostgreSQL Row Level Security per company, not just UI filtering.
- AI legacy import designed for production: heuristics first to cut cost, LLM fallback (OpenAI Responses API, strict JSON Schema), staging with preview and 24h rollback, admin-only.
- Billing (Asaas), fiscal integration, rate limiting (Redis), analytics (PostHog), CI with Vitest + Playwright test suites.

**Stack.** Next.js, React, TypeScript, Supabase/PostgreSQL, Tailwind, Redis, Vercel.

**Status.** Built end to end, pre-launch. Landing page with interactive dashboard demo and pricing is live.

---

## Torch Orchestrator — Desktop command center for AI coding agents
torchorchestrator.com

**Problem.** Running several AI coding agents means fragmented windows, lost context and no answer to: who was allowed to do what, and what actually happened?

**What I built.** A local-first Windows desktop app (Electron) that unifies agents, terminals (ConPTY), notes, files and devices on a spatial canvas, with workspaces, a conductor that distributes work, and an Android Device Portal.

**Engineering decisions that matter**
- Agent Bridge with ephemeral capability tokens: narrow, short-lived permissions instead of open access.
- Auditable task receipts and a task lifecycle with session recovery — agents crash and lose context; the system survives it.
- Destructive actions require confirmation; local-first by design.
- Gateway/licensing with Cloudflare Workers; MSIX packaging and Microsoft Store distribution (Torch Free).

**Stack.** Electron, React, TypeScript, Vite, xterm.js, Monaco, Zustand, SQLite, Cloudflare Workers.

**Status.** Core working, Free version on the Microsoft Store, beta by invite. Landing page in PT-BR with FAQ and honest limits.

---

## Supercell-AG — WhatsApp AI agent with RAG and queues

**Problem.** Small businesses live on WhatsApp but can't staff it 24/7; generic chatbots break on real documents, bookings and payments.

**What I built.** A multi-tenant WhatsApp AI agent and automation dashboard: customer service, bookings, RAG over business documents, audio transcription, async job queues and billing.

**Engineering decisions that matter**
- Async worker architecture (RabbitMQ + Redis) so message spikes don't block replies.
- Document ingestion pipeline (PDF/DOCX/XLSX) feeding RAG answers grounded in the business's own material.
- Evolution API for WhatsApp, Asaas billing, Turnstile protection.

**Stack.** Next.js, TypeScript, OpenAI API, RabbitMQ, Redis, PostgreSQL, Docker.

**Status.** Built and operated in 2026; currently paused. Showcase is architecture + demo; code remains private pending cleanup.
