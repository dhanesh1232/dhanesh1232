![header](https://capsule-render.vercel.app/api?type=waving&color=0:0052CC,100:6D28D9&height=180&section=header&text=Dhanesh%20M&fontSize=50&fontAlignY=32&desc=Solo%20Founder%20%40%20ECODrIx&descSize=16&descAlignY=55&fontColor=FFFFFF)

<div align="center">

### I build WhatsApp + Voice + CRM software for Indian clinics and real-estate businesses.
**ERIX** runs the business · **Trishar** runs it by voice, in Telugu.

[![Portfolio](https://img.shields.io/badge/Portfolio-0052CC?style=for-the-badge&logo=googlechrome&logoColor=white)](https://portfolio.ecodrix.com/)
[![ECODrIx](https://img.shields.io/badge/ecodrix.com-6D28D9?style=for-the-badge&logo=rocket&logoColor=white)](https://ecodrix.com/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dhanesh-mekalthuru-5baa9323b/)
[![npm](https://img.shields.io/badge/@ecodrix-CB3837?style=for-the-badge&logo=npm&logoColor=white)](https://www.npmjs.com/~ecodrix)

</div>

---

## 👋 About

- Self-taught engineer from **Tirupati, India** 🇮🇳
- Founder of **ECODrIx** — *Cosmic Eagle Driven Integration Xchange*
- Building SaaS for Indian SMBs: WhatsApp, Indic voice agents, multi-tenant Postgres
- Bootstrapped. Ship daily. Build in public.

**Ask me about:** WhatsApp Cloud API · Indic voice agents (Pipecat, Sarvam, Plivo) · Telugu / Tenglish speech · multi-tenant Postgres + Drizzle · npm SDKs from OpenAPI · multi-agent orchestration

---

## 🔥 Currently Shipping

```diff
+ 🎙️ Trishar — memory + brain layer, Telugu dialects (Kadapa, Nellore, Madanapalle)
+ 🏁 Trishar demo — Scaler × Wispr Flow hackathon, Round 2
+ 📱 ERIX core — WhatsApp + Voice + CRM, hardened for Clinics & Real estate
+ 🔁 ERIX Flow — n8n-style automation builder
+ 🔐 Meta app review — WhatsApp approved, Instagram in progress
! 🎯 Next: Trishar's own decision model — no cloud-LLM lock-in
```

---

## 🏗️ ERIX — Business OS for Indian SMBs

> One dashboard for WhatsApp, voice, CRM and automation. Niche-first: **Clinics** and **Real estate**.

| Module | What it does |
|--------|--------------|
| 📇 **CRM** | Leads, pipelines, custom fields. Every channel feeds it. |
| 💬 **Connect** | WhatsApp Cloud API (embedded signup), Instagram DMs + comments, Razorpay |
| 🔁 **Flow** | Visual automation — triggers, conditions, delays, sequences |
| 🎙️ **Voice Agent** | Indic-language calls — reminders, follow-ups, lead qualification |

**The clinic loop:** voice agent books → CRM tracks → payment link on WhatsApp → patient pays → 30-day follow-ups run themselves.

<details>
<summary><b>🧬 How ERIX is built</b></summary>
<br/>

```mermaid
graph LR
A[Dashboard · Next.js 15] --> B[API · Express + Hono<br/>multi-tenant]
W[Client sites · @ecodrix/chatbot] --> B
B --> C[Flow engine]
B --> D[Connect · WhatsApp · Instagram]
B --> E[Voice agent · Python]
B --> F[Booking · Payments · Email]
B --> G[(Postgres + Drizzle)]
C --> H[(erix-store · KV on Postgres)]
```

- **Tenant isolation** — every query and key scoped per tenant
- **API-first** — frontend talks only through `@ecodrix/erix-api`
- **No third-party queue** — own Postgres-backed store and jobs
- **Signed + idempotent webhooks** — no double sends, no double charges
- **Hosted in India** — GCP Mumbai

</details>

<details>
<summary><b>💡 Code: Flow engine — event-driven actions</b></summary>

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
<summary><b>💡 Code: Variable resolver — template rendering</b></summary>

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

## 🦅 Trishar — Voice-First Business Agent

> Owners hand control to one trusted manager. People break trust. Systems don't.
> **Trishar does that manager's job — by voice, in the owner's dialect, inside limits the owner sets.**

```
"Hey Trishar, what are the updates today?"
"Hey Trishar, follow up every lead who didn't pay yesterday."
"Boss, Ramesh is calling. Pick up?"
```

- **Voice in, action out** — Telugu, Tamil, Hindi, English, Tenglish
- **Connect any app once** — HTTPS/OpenAPI or MCP
- **Core agent + short-lived sub-agents** — one task each, killed when done
- **Tiered approvals** — low risk runs, high risk asks, silence means stop
- **Voice ID + device 2FA** — voices can be cloned, so approval goes to your phone
- **Morning briefings + long-term memory** — learns your people, tone and patterns
- **Self-hosted open models** — no API lock-in

```mermaid
graph LR
V[🎙️ Voice] --> ID[Voice ID + 2FA]
ID --> CORE[Trishar Core<br/>Memory + Decision]
CORE -->|low risk| SUB[Sub-agents]
CORE -->|high risk| ASK[Ask owner]
ASK --> SUB
SUB --> APPS[ERIX · WhatsApp · Calendar · any HTTPS/MCP]
SUB --> LOG[(Activity log)] --> BRIEF[Morning briefing]

style CORE fill:#6D28D9,stroke:#A78BFA,color:#fff
style ASK fill:#DC2626,stroke:#fca5a5,color:#fff
style SUB fill:#0052CC,stroke:#7aa2f7,color:#fff
```

**▶ Try the demo:** [`trishar-demo`](https://github.com/dhanesh1232/trishar-demo) — Telugu-English follow-up and reminder assistant for shop owners.

---

## 📦 Open Source & npm

| Package | Version | What it is |
|---------|---------|------------|
| [`@ecodrix/erix-api`](https://www.npmjs.com/package/@ecodrix/erix-api) | ![npm](https://img.shields.io/npm/v/@ecodrix/erix-api?style=flat-square&color=CB3837&label=) | Isomorphic SDK — WhatsApp, CRM, Storage, Meetings. Generated from OpenAPI. |
| [`@ecodrix/erix-react`](https://www.npmjs.com/package/@ecodrix/erix-react) | ![npm](https://img.shields.io/npm/v/@ecodrix/erix-react?style=flat-square&color=CB3837&label=) | React components — Editor, CRM, Analytics, WhatsApp, Dashboard |
| [`@ecodrix/chatbot`](https://www.npmjs.com/package/@ecodrix/chatbot) | ![npm](https://img.shields.io/npm/v/@ecodrix/chatbot?style=flat-square&color=CB3837&label=) | Embeddable chatbot widget — iframe, zero deps |
| [`erix`](https://www.npmjs.com/package/erix) · [repo](https://github.com/dhanesh1232/erix) | ![npm](https://img.shields.io/npm/v/erix?style=flat-square&color=CB3837&label=) | One-command Git CLI — commit, push, repo management |

**Internal tools I built instead of renting:** `erix-store` (Redis-like KV on Postgres) · **LAIE** (lead scraping + waterfall enrichment) · **ERIX Buddy** (AI code reviewer) · **ECODrIx Studio** (local video studio)

---

## 🛠️ Stack

![Next.js](https://img.shields.io/badge/Next.js_15-000?style=flat-square&logo=next.js)
![React](https://img.shields.io/badge/React_19-20232a?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Hono](https://img.shields.io/badge/Hono-E36002?style=flat-square&logo=hono&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Drizzle](https://img.shields.io/badge/Drizzle-C5F74F?style=flat-square&logo=drizzle&logoColor=black)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![WhatsApp](https://img.shields.io/badge/WhatsApp_Cloud_API-25D366?style=flat-square&logo=whatsapp&logoColor=white)
![Razorpay](https://img.shields.io/badge/Razorpay-0052CC?style=flat-square&logo=razorpay&logoColor=white)
![Pipecat](https://img.shields.io/badge/Pipecat-111?style=flat-square&logo=python&logoColor=white)
![Sarvam](https://img.shields.io/badge/Sarvam_AI-FF6B00?style=flat-square)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)

---

## 🗺️ Roadmap

| When | Milestone |
|------|-----------|
| **2025** | Multi-tenant core · WhatsApp CRM · Booking + Payments · npm packages |
| **2026 H1** | ERIX Connect + Flow · Google OAuth verified · Meta WhatsApp approved |
| **2026 H2** | Voice agent in ERIX core · Clinics + Real estate focus · Trishar born |
| **2027** | Trishar decision model · Telugu dialect packs · niche ERIX releases · Instagram automation |

---

## 🤝 Work With Me

| | |
|---|---|
| 🏥 **ERIX Early Access** | Clinics and real-estate teams wanting WhatsApp + Voice + CRM on autopilot |
| 🦅 **Trishar Pilots** | Owners who want a voice agent in their own language, inside their own limits |
| 🛠️ **Custom Builds** | Websites, ERP and automation for businesses still on paper and Excel |
| 🧑‍💼 **Tech Advisory** | Founders building on WhatsApp Cloud API, Indic voice or multi-tenant Postgres |

<div align="center">

**→ Reach out on [LinkedIn](https://www.linkedin.com/in/dhanesh-mekalthuru-5baa9323b/) or via [ecodrix.com](https://ecodrix.com/)**

[![Instagram](https://img.shields.io/badge/Behind_the_Scenes-E4405F?style=flat-square&logo=instagram&logoColor=white)](https://www.instagram.com/erix.__.after17_59/)
[![Coffee](https://img.shields.io/badge/Buy_Me_A_Coffee-FFDD00?style=flat-square&logo=buy-me-a-coffee&logoColor=black)](https://www.buymeacoffee.com/dhanesh1232)

<br/>

<img src="https://streak-stats.demolab.com/?user=dhanesh1232&theme=tokyonight&hide_border=true" width="60%" alt="GitHub streak" />

<sub>ECODrIx · Tirupati 🇮🇳 · Built solo · Shipped daily</sub>

</div>
