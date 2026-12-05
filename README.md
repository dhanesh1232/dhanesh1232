<a href="https://portfolio.ecodrix.com/">
  <img src="./assets/hero.svg" width="100%" alt="Dhanesh M — Founder, ECODrIx, Tirupati. I build WhatsApp + Voice + CRM software for Indian clinics and real-estate teams." />
</a>

<p align="center">
  <a href="https://portfolio.ecodrix.com/"><img src="https://img.shields.io/badge/Portfolio-0052CC?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  <a href="https://ecodrix.com/"><img src="https://img.shields.io/badge/ecodrix.com-6D28D9?style=for-the-badge&logo=rocket&logoColor=white" alt="ECODrIx" /></a>
  <a href="https://www.linkedin.com/in/dhanesh-mekalthuru-5baa9323b/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://www.npmjs.com/~ecodrix"><img src="https://img.shields.io/badge/npm_@ecodrix-CB3837?style=for-the-badge&logo=npm&logoColor=white" alt="npm" /></a>
</p>

<p align="center">
  <sub><b>Ask me about</b> · WhatsApp Cloud API · Indic voice agents (Pipecat, Sarvam, Plivo) · Telugu / Tenglish speech · multi-tenant Postgres + Drizzle · npm SDKs from OpenAPI · multi-agent orchestration</sub>
</p>

<img src="./assets/now.svg" width="100%" alt="Now shipping: Trishar memory and brain layer with Telugu dialects; Trishar demo for Scaler × Wispr Flow hackathon Round 2; ERIX core hardened for clinics and real estate; ERIX Flow automation builder; Meta app review — WhatsApp approved, Instagram in review. Next: Trishar's own decision model." />

<br/>

<a href="https://ecodrix.com/">
  <img src="./assets/erix.svg" width="100%" alt="ERIX — business OS for Indian SMBs. CRM, Connect (WhatsApp, Instagram, Razorpay), Flow automation and Indic voice agent. Clinic loop: voice agent books, CRM tracks, pay link on WhatsApp, patient pays, follow-ups run every 30 days." />
</a>

<details>
<summary><b>🧬 How ERIX is built</b> — architecture notes + code</summary>
<br/>

- **Multi-tenant by default** — every query and key scoped per tenant
- **API-first** — the frontend talks only through [`@ecodrix/erix-api`](https://www.npmjs.com/package/@ecodrix/erix-api), generated from OpenAPI
- **No third-party queue** — own Postgres-backed store and jobs (`erix-store`)
- **Signed, idempotent webhooks** — no double sends, no double charges
- **Hosted in India** — GCP Mumbai, Postgres + Drizzle

**Flow engine — event-driven actions**

```typescript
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

**Variable resolver — template rendering**

```typescript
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
// "Hi {{lead.firstName}}, pay here: {{resolved.paymentLink}}" → "Hi Ravi, pay here: https://rzp.io/l/abc123"
```

</details>

<br/>

<a href="https://github.com/dhanesh1232/trishar-demo">
  <img src="./assets/trishar.svg" width="100%" alt="Trishar — voice-first business agent that speaks Telugu. Voice in, voice ID + device 2FA, core with memory and decision, low-risk actions run, high-risk actions ask the owner, single-task sub-agents, activity log and morning briefing." />
</a>

<p align="center">
  <a href="https://github.com/dhanesh1232/trishar-demo"><b>▶ Try the Trishar demo</b></a> — Telugu-English follow-up &amp; reminder assistant for shop owners
</p>

<br/>

<h3>📦 Open source &amp; npm</h3>

<table width="100%">
  <tr>
    <th align="left" width="28%">Package</th>
    <th align="left" width="14%">Version</th>
    <th align="left">What it is</th>
  </tr>
  <tr>
    <td><a href="https://www.npmjs.com/package/@ecodrix/erix-api"><code>@ecodrix/erix-api</code></a></td>
    <td><img src="https://img.shields.io/npm/v/@ecodrix/erix-api?style=flat-square&color=CB3837&label=" alt="version" /></td>
    <td>Isomorphic SDK — WhatsApp, CRM, Storage, Meetings. Generated from OpenAPI.</td>
  </tr>
  <tr>
    <td><a href="https://www.npmjs.com/package/@ecodrix/erix-react"><code>@ecodrix/erix-react</code></a></td>
    <td><img src="https://img.shields.io/npm/v/@ecodrix/erix-react?style=flat-square&color=CB3837&label=" alt="version" /></td>
    <td>React components — Editor, CRM, Analytics, WhatsApp, Dashboard</td>
  </tr>
  <tr>
    <td><a href="https://www.npmjs.com/package/@ecodrix/chatbot"><code>@ecodrix/chatbot</code></a></td>
    <td><img src="https://img.shields.io/npm/v/@ecodrix/chatbot?style=flat-square&color=CB3837&label=" alt="version" /></td>
    <td>Embeddable chatbot widget — iframe-based, zero dependencies</td>
  </tr>
  <tr>
    <td><a href="https://github.com/dhanesh1232/erix"><code>erix</code></a></td>
    <td><img src="https://img.shields.io/npm/v/erix?style=flat-square&color=CB3837&label=" alt="version" /></td>
    <td>One-command Git CLI — commit, push, repo management</td>
  </tr>
</table>

<sub><b>Built instead of rented:</b> <code>erix-store</code> (Redis-like KV on Postgres) · <b>LAIE</b> (lead scraping + waterfall enrichment) · <b>ERIX Buddy</b> (AI code reviewer) · <b>ECODrIx Studio</b> (local video studio)</sub>

<br/><br/>

<img src="./assets/stack.svg" width="100%" alt="Stack: Next.js 15, React 19, TypeScript, Tailwind 4, Node.js, Express 5, Hono, Python, PostgreSQL, Drizzle ORM, Cloud SQL, Pipecat, Sarvam AI, Plivo, Claude, Gemini, GCP Mumbai, AWS, Cloudflare, Docker, WhatsApp Cloud API, Razorpay, Vitest, Playwright." />

<br/>

<h3>🤝 Work with me</h3>

<table width="100%">
  <tr>
    <td width="25%" valign="top">🏥 <b>ERIX Early Access</b><br/><sub>Clinics and real-estate teams wanting WhatsApp + Voice + CRM on autopilot</sub></td>
    <td width="25%" valign="top">🦅 <b>Trishar Pilots</b><br/><sub>Owners who want a voice agent in their own language, inside their own limits</sub></td>
    <td width="25%" valign="top">🛠️ <b>Custom Builds</b><br/><sub>Websites, ERP and automation for businesses still on paper and Excel</sub></td>
    <td width="25%" valign="top">🧑‍💼 <b>Tech Advisory</b><br/><sub>Founders building on WhatsApp Cloud API, Indic voice or multi-tenant Postgres</sub></td>
  </tr>
</table>

<p align="center">
  <a href="https://www.linkedin.com/in/dhanesh-mekalthuru-5baa9323b/"><b>→ Reach out on LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="https://ecodrix.com/"><b>ecodrix.com</b></a> &nbsp;·&nbsp;
  <a href="https://www.instagram.com/erix.__.after17_59/">Instagram</a> &nbsp;·&nbsp;
  <a href="https://www.buymeacoffee.com/dhanesh1232">Buy me a coffee</a>
</p>

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dhanesh1232/dhanesh1232/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/dhanesh1232/dhanesh1232/output/github-snake.svg" />
  <img width="100%" alt="Contribution graph being eaten by a snake" src="https://raw.githubusercontent.com/dhanesh1232/dhanesh1232/output/github-snake.svg" />
</picture>

<img src="./assets/footer.svg" width="100%" alt="ERIX runs the business · Trishar runs it by voice" />
