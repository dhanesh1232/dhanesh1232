<!-- Banner -->
![header](https://capsule-render.vercel.app/api?type=waving&color=0:0052CC,100:6D28D9&height=230&section=header&text=Dhanesh%20M&fontSize=55&fontAlignY=28&desc=Solo%20Founder%20%40%20ECODrIx%20%E2%80%A2%20Builder%20of%20ERIX%20%26%20Trishar&descSize=16&descAlignY=52&fontColor=FFFFFF)

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&duration=3000&pause=1200&color=A78BFA&center=true&vCenter=true&multiline=true&width=680&height=80&lines=ERIX+%E2%80%94+WhatsApp+%2B+Voice+%2B+CRM+for+Indian+SMBs;Trishar+%E2%80%94+a+voice-first+J.A.R.V.I.S.+that+speaks+Telugu" alt="Typing SVG" />

<br/>

[![Portfolio](https://img.shields.io/badge/portfolio.ecodrix.com-0052CC?style=for-the-badge&logo=googlechrome&logoColor=white)](https://portfolio.ecodrix.com/)
[![ECODrIx](https://img.shields.io/badge/ecodrix.com-6D28D9?style=for-the-badge&logo=rocket&logoColor=white)](https://ecodrix.com/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dhanesh-mekalthuru-5baa9323b/)
[![npm](https://img.shields.io/badge/@ecodrix-CB3837?style=for-the-badge&logo=npm&logoColor=white)](https://www.npmjs.com/~ecodrix)

<br/>

![Profile Views](https://komarev.com/ghpvc/?username=dhanesh1232&color=6D28D9&style=flat-square&label=Profile+Views)
&nbsp;
![GitHub followers](https://img.shields.io/github/followers/dhanesh1232?style=flat-square&color=0052CC&label=Followers)
&nbsp;
![GitHub stars](https://img.shields.io/github/stars/dhanesh1232?style=flat-square&color=FFDD00&label=Total+Stars)

</div>

---

## 👋 Who I Am

Self-taught engineer from **Tirupati, India 🇮🇳**. Solo founder of **ECODrIx** — *Cosmic Eagle Driven Integration Xchange*.

I build two things:

- **ERIX** — the business OS for Indian SMBs. WhatsApp, voice, CRM and automation in one place.
- **Trishar** — a voice-first agent that does what an owner's trusted manager does. In their own dialect.

No team. No investors. Bootstrapped on startup credits and daily shipping.

<details>
<summary>💬 <b>Ask me about</b></summary>
<br/>

- Multi-tenant SaaS on Postgres (tenant isolation, Drizzle, Cloud SQL)
- WhatsApp Cloud API — embedded signup, webhooks, templates, bulk sends
- Voice agents in Indic languages (Pipecat, Sarvam, Plivo)
- Multi-agent orchestration — core agent + short-lived sub-agents
- Telugu / Tenglish speech — dialects, slang, code-mixing
- Publishing npm SDKs generated from OpenAPI
- Running a SaaS solo on GCP + AWS credits

</details>

---

## 🔥 Currently Shipping

```diff
+ 🎙️ Trishar — memory + brain layer, Telugu dialect support (Kadapa, Nellore, Madanapalle)
+ 🏁 Trishar demo — Scaler × Wispr Flow hackathon, Round 2 entry
+ 📱 ERIX core — WhatsApp + Voice + CRM, hardened for Clinics & Real estate
+ 🔁 ERIX Flow — n8n-style automation builder, node + UI refinement
+ 🔐 Meta app review — WhatsApp approved, Instagram in progress
! 🎯 Next: Trishar own decision model — no cloud-LLM lock-in
```

---

## 🦅 Trishar — Voice-First Business Agent

> **T.R.I.S.H.A.R.** — from Sanskrit *Tri-Sara*: one central thread tying many systems together.
> Named after Barbarika's three arrows — **target execution, without missing.**

Business owners hand control to one trusted person. People break trust. Systems don't.
Trishar replaces that person — inside limits **the owner sets**.

```
"Hey Trishar, what are the updates today?"
"Hey Trishar, follow up every lead who didn't pay yesterday."
"Boss, Ramesh is calling. Pick up?"
```

<table>
<tr>
<td width="50%" valign="top">

### What it does
- **Voice in, action out** — Telugu, Tamil, Hindi, English, Tenglish
- **Connect once** — HTTPS/OpenAPI or MCP, then drive any app by voice
- **Core agent + sub-agents** — spawns single-task agents, kills them when done
- **Tiered approvals** — low risk runs, high risk asks, silence means stop
- **Hard limits** — spend and access caps in one file the owner controls
- **Morning briefings** — reports what happened while you were away
- **Long-term memory** — learns your tone, people and patterns

</td>
<td width="50%" valign="top">

### How it's built
- **Python** agents · **TypeScript** server calls them over API
- **Own Postgres** on local / VM — isolated from ERIX
- **Own decision model** — typed, deterministic decisions
- **Voice auth + 2FA** — voice can be cloned, so approval goes to your device
- **Self-hosted open models** — no recurring API lock-in
- **UI only for tracking** — plans, tasks, connections. Work happens by voice.

</td>
</tr>
</table>

```mermaid
graph LR
V[🎙️ Voice<br/>Telugu · Tenglish · EN] --> ID[Voice ID + 2FA]
ID --> CORE[Trishar Core<br/>Memory + Decision]
CORE -->|low risk| SUB[Sub-agents<br/>single task · auto-killed]
CORE -->|high risk| ASK[Ask owner<br/>yes / no / undo]
ASK --> SUB
SUB --> APPS[Linked apps<br/>ERIX · WhatsApp · Instagram · Calendar · any HTTPS/MCP]
SUB --> LOG[(Activity log<br/>every action recorded)]
LOG --> BRIEF[Morning briefing]

style CORE fill:#6D28D9,stroke:#A78BFA,color:#fff
style ASK fill:#DC2626,stroke:#fca5a5,color:#fff
style SUB fill:#0052CC,stroke:#7aa2f7,color:#fff
```

**Try the demo →** [`trishar-demo`](https://github.com/dhanesh1232/trishar-demo) — Telugu-English follow-up & reminder assistant for shop owners. Built for the *Livelihoods & Small Business* track.

---

## 🏗️ ERIX — Business OS for Indian SMBs

> **One dashboard. WhatsApp, voice, CRM and automation.** Niche-first: Clinics and Real estate.

| Core | What It Does |
|------|-------------|
| 📇 **CRM** | Leads, pipelines, custom fields. The loop hub every channel feeds. |
| 💬 **Connect** | WhatsApp Cloud API (embedded signup), Instagram DMs + comments, Razorpay connect |
| 🔁 **Flow** | n8n-style visual automation — triggers, conditions, delayed actions, sequences |
| 🎙️ **Voice Agent** | Indic-language calls — reminders, follow-ups, qualification. Pipecat + Sarvam + Plivo |

**The clinic loop:** voice agent books → CRM tracks → payment link on WhatsApp → patient pays → 30-day follow-ups run themselves.

### 🧬 System Architecture

```mermaid
graph TB
subgraph Clients["Client Apps"]
A1[ERIX Dashboard<br/>Next.js 15]
A2[Admin Panel<br/>Next.js]
A3[Client Websites<br/>@ecodrix/chatbot]
end

subgraph API["API Layer — GCP Mumbai"]
B1[Express + Hono<br/>Multi-tenant Auth]
B2[OpenAPI Spec<br/>→ @ecodrix/erix-api]
B3[Rate Limiter<br/>Per-tenant + IP]
end

subgraph Core["Core Services"]
C1[Flow Engine<br/>Rules + Sequences]
C2[Connect<br/>WhatsApp · Instagram]
C3[Voice Agent<br/>Python · Pipecat]
C4[Booking<br/>Google Calendar + Meet]
C5[Payments<br/>Razorpay Connect]
C6[Email<br/>AWS SES + SNS]
end

subgraph Data["Data Layer"]
E1[(Cloud SQL<br/>Postgres + Drizzle)]
E2[(erix-store<br/>KV on Postgres)]
end

A1 & A2 & A3 --> B1
B1 --> B2 & B3
B1 --> C1 & C2 & C3 & C4 & C5 & C6
C1 --> E2
B1 --> E1

style Clients fill:#1a1b26,stroke:#7aa2f7,color:#c0caf5
style API fill:#1a1b26,stroke:#bb9af7,color:#c0caf5
style Core fill:#1a1b26,stroke:#9ece6a,color:#c0caf5
style Data fill:#1a1b26,stroke:#f7768e,color:#c0caf5
```

<table>
<tr>
<td width="50%" valign="top">

### Architecture Highlights
- **Tenant isolation** — every query scoped, every key per tenant
- **No third-party queue** — own Postgres-backed store + jobs
- **Event-driven Flow** — Trigger → Match → Resolve → Execute
- **API-first** — frontend talks only through the SDK
- **HMAC everywhere** — inbound webhooks verified, outbound signed
- **Idempotent webhooks** — no double sends, no double charges

</td>
<td width="50%" valign="top">

### Built to be Bootstrapped
- **2 GCP VMs** in Mumbai + Cloud SQL
- **AWS SES + SNS** for email and bounces
- **Startup credits** — GCP, AWS, Claude
- **Own tools over SaaS** — store, queue, CLI, code review
- **Meta + Google verified** — WhatsApp perms, Calendar OAuth
- **Version-based releases** — ship small, raise the bar each time

</td>
</tr>
</table>

---

### 💡 Code Showcase

<details>
<summary><b>🤖 Flow Engine — event-driven action execution</b></summary>

```typescript
// When a trigger fires, match tenant rules and enqueue actions

export async function runFlows(tenantId: string, trigger: string, ctx: TriggerContext) {
  const rules = await db
    .select()
    .from(flowRules)
    .where(and(eq(flowRules.tenantId, tenantId), eq(flowRules.trigger, trigger), eq(flowRules.isActive, true)));

  for (const rule of rules) {
    if (!evaluateCondition(rule.condition, ctx)) continue;

    if (rule.isSequence) {
      await enrollInSequence(tenantId, rule, ctx.lead);
      continue;
    }

    for (const action of rule.actions) {
      await enqueueAction({ tenantId, action, ctx, delay: action.delaySeconds ?? 0 });
    }
  }
}
```

</details>

<details>
<summary><b>📨 Variable Resolution — dynamic template rendering</b></summary>

```typescript
// Resolves {{lead.firstName}}, {{event.amount}}, {{resolved.paymentLink}}

export class VariableResolver {
  private layers: Map<string, Record<string, unknown>>;

  constructor(lead: Lead, event: TriggerPayload, derived: DerivedContext) {
    this.layers = new Map([
      ["lead", lead],
      ["event", event.variables ?? {}],
      ["resolved", derived],
    ]);
  }

  resolve(template: string): string {
    return template.replace(/\{\{(\w+)\.(\w+)\}\}/g, (_, layer, key) =>
      String(this.layers.get(layer)?.[key] ?? "")
    );
  }
}

// "Hi {{lead.firstName}}, pay here: {{resolved.paymentLink}}"
// → "Hi Ravi, pay here: https://rzp.io/l/abc123"
```

</details>

---

### 📚 Published npm Packages

| Package | Version | Downloads | Description |
|---------|---------|-----------|-------------|
| [`@ecodrix/erix-api`](https://www.npmjs.com/package/@ecodrix/erix-api) | ![npm](https://img.shields.io/npm/v/@ecodrix/erix-api?style=flat-square&color=CB3837) | ![downloads](https://img.shields.io/npm/dm/@ecodrix/erix-api?style=flat-square&color=0052CC) | Isomorphic SDK — WhatsApp, CRM, Storage, Meetings. Generated from OpenAPI. |
| [`@ecodrix/erix-react`](https://www.npmjs.com/package/@ecodrix/erix-react) | ![npm](https://img.shields.io/npm/v/@ecodrix/erix-react?style=flat-square&color=CB3837) | ![downloads](https://img.shields.io/npm/dm/@ecodrix/erix-react?style=flat-square&color=0052CC) | React components — Editor, CRM, Analytics, WhatsApp, Dashboard |
| [`@ecodrix/chatbot`](https://www.npmjs.com/package/@ecodrix/chatbot) | ![npm](https://img.shields.io/npm/v/@ecodrix/chatbot?style=flat-square&color=CB3837) | ![downloads](https://img.shields.io/npm/dm/@ecodrix/chatbot?style=flat-square&color=0052CC) | Embeddable chatbot widget — iframe-based, zero deps |
| [`erix`](https://www.npmjs.com/package/erix) | ![npm](https://img.shields.io/npm/v/erix?style=flat-square&color=CB3837) | ![downloads](https://img.shields.io/npm/dm/erix?style=flat-square&color=0052CC) | Git automation CLI — one-command commit, push, repo management |

```bash
npm install @ecodrix/erix-api     # SDK
npm install @ecodrix/erix-react   # React components
npm install -g erix               # Git CLI
```

---

## 🧰 The ECODrIx Toolbox

Things I built because I didn't want to rent them.

| Project | What It Is | Stack |
|---------|-----------|-------|
| 🦅 **[Trishar](https://github.com/dhanesh1232/trishar-demo)** | Voice-first multi-agent orchestrator. Telugu-native. | Python, Postgres, open models |
| 🧲 **LAIE** | Lead Acquisition Intelligence Engine — scraping + waterfall enrichment | Next.js, Playwright, Postgres, Drizzle |
| 🗄️ **erix-store** | Redis-like KV store on Postgres. No extra infra. | TypeScript, Postgres |
| 🐰 **ERIX Buddy** | AI code reviewer for our own PRs | TypeScript, Claude |
| 🎬 **ECODrIx Studio** | Local video studio — edit, caption, publish | Local-first |
| ⌨️ **[Erix CLI](https://github.com/dhanesh1232/erix)** | One-command Git automation | Node.js, Octokit, Zod |
| 🌐 **[Portfolio](https://portfolio.ecodrix.com)** | Personal site & blog | Next.js, Tailwind |

---

## 🛠️ Tech Stack

| Layer | Technologies |
|-------|-------------|
| **Frontend** | ![Next.js](https://img.shields.io/badge/Next.js_15-000?style=flat-square&logo=next.js) ![React](https://img.shields.io/badge/React_19-20232a?style=flat-square&logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![TailwindCSS](https://img.shields.io/badge/Tailwind_4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![Radix UI](https://img.shields.io/badge/Radix_UI-161618?style=flat-square&logo=radixui&logoColor=white) |
| **Backend** | ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white) ![Express](https://img.shields.io/badge/Express_5-000?style=flat-square&logo=express) ![Hono](https://img.shields.io/badge/Hono-E36002?style=flat-square&logo=hono&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white) |
| **Data** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Drizzle](https://img.shields.io/badge/Drizzle_ORM-C5F74F?style=flat-square&logo=drizzle&logoColor=black) ![Cloud SQL](https://img.shields.io/badge/Cloud_SQL-4285F4?style=flat-square&logo=googlecloud&logoColor=white) |
| **Voice & AI** | ![Pipecat](https://img.shields.io/badge/Pipecat-111?style=flat-square&logo=python&logoColor=white) ![Sarvam](https://img.shields.io/badge/Sarvam_AI-FF6B00?style=flat-square) ![Plivo](https://img.shields.io/badge/Plivo-2A9D8F?style=flat-square) ![Anthropic](https://img.shields.io/badge/Claude-191919?style=flat-square&logo=anthropic&logoColor=white) ![Gemini](https://img.shields.io/badge/Gemini-4285F4?style=flat-square&logo=google&logoColor=white) |
| **Cloud** | ![GCP](https://img.shields.io/badge/GCP_(Mumbai)-4285F4?style=flat-square&logo=googlecloud&logoColor=white) ![AWS](https://img.shields.io/badge/AWS_(SES,_SNS,_S3)-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white) ![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white) |
| **DevOps** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white) ![PM2](https://img.shields.io/badge/PM2-2B037A?style=flat-square&logo=pm2&logoColor=white) |
| **APIs** | ![WhatsApp](https://img.shields.io/badge/WhatsApp_Cloud_API-25D366?style=flat-square&logo=whatsapp&logoColor=white) ![Instagram](https://img.shields.io/badge/Instagram_API-E4405F?style=flat-square&logo=instagram&logoColor=white) ![Razorpay](https://img.shields.io/badge/Razorpay-0052CC?style=flat-square&logo=razorpay&logoColor=white) ![Google Calendar](https://img.shields.io/badge/Google_Calendar-4285F4?style=flat-square&logo=googlecalendar&logoColor=white) |
| **Testing** | ![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white) ![Biome](https://img.shields.io/badge/Biome-60A5FA?style=flat-square&logo=biome&logoColor=white) |

---

## ⚙️ How I Work

| Principle | How |
|-----------|-----|
| **Own the stack** | Build the store, the queue, the reviewer. Rent nothing that locks us in. |
| **Ship in versions** | Minimal full product first. Raise the bar each release. |
| **Design before code** | Mermaid, OpenAPI and PRDs come first. |
| **Speak their language** | Telugu slang builds more trust than a perfect English UI. |
| **AI as leverage** | Agents do the grunt work. Decisions stay typed and auditable. |
| **Build in public** | Decisions, mistakes and wins — shared. |

---

## 🗺️ Roadmap

```mermaid
timeline
title ECODrIx Journey
section 2025
Foundation : Multi-tenant core
: WhatsApp CRM
: Booking + Payments
: npm packages published
section 2026
H1 : ERIX Connect + Flow
: Google OAuth verified
: Meta WhatsApp approved
H2 : Voice agent joins ERIX core
: Clinics + Real estate focus
: Trishar born — hackathon Round 1 + 2
section 2027
Next : Trishar memory + own decision model
: Telugu dialect packs
: ERIX version releases by niche
: Instagram automation live
```

---

## 📈 GitHub Stats

<div align="center">

<img width="49%" src="https://streak-stats.demolab.com/?user=dhanesh1232&theme=tokyonight&hide_border=true" />
<img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=dhanesh1232&theme=tokyonight" />

[![Activity Graph](https://github-readme-activity-graph.vercel.app/graph?username=dhanesh1232&theme=tokyo-night&hide_border=true&area=true)](https://github.com/dhanesh1232)

</div>

---

## 🤝 Work With Me

<table>
<tr><td>🏥</td><td><b>ERIX Early Access</b></td><td>Clinics and real-estate businesses wanting WhatsApp + Voice + CRM on autopilot</td></tr>
<tr><td>🦅</td><td><b>Trishar Pilots</b></td><td>Owners who want a voice agent that speaks their language and stays inside their limits</td></tr>
<tr><td>🛠️</td><td><b>Custom Builds</b></td><td>Websites, ERP and automation for businesses still running on paper and Excel</td></tr>
<tr><td>🧑‍💼</td><td><b>Tech Advisory</b></td><td>Founders building on WhatsApp Cloud API, Indic voice or multi-tenant Postgres</td></tr>
</table>

<div align="center">

[![LinkedIn](https://img.shields.io/badge/Follow_the_Journey-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dhanesh-mekalthuru-5baa9323b/)
[![Instagram](https://img.shields.io/badge/Behind_the_Scenes-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/erix.__.after17_59/)
[![Portfolio](https://img.shields.io/badge/See_Everything-0052CC?style=for-the-badge&logo=googlechrome&logoColor=white)](https://portfolio.ecodrix.com/)
[![Coffee](https://img.shields.io/badge/Buy_Me_A_Coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://www.buymeacoffee.com/dhanesh1232)

</div>

---

<div align="center">

```
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│   ECODrIx — Cosmic Eagle Driven Integration Xchange          │
│   ERIX runs the business · Trishar runs it by voice          │
│                                                              │
│   Dhanesh M · Tirupati 🇮🇳 · Built solo · Shipped daily       │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

</div>

![footer](https://capsule-render.vercel.app/api?type=waving&color=0:6D28D9,100:0052CC&height=120&section=footer)
