![banner](banner1.jpg)

# Hi, I'm Naman 👋

**Product Analyst & Analytics Engineer** · Product & Growth Analytics at **Careem** (an Uber company)

I build the data layer and the AI tooling that product teams self-serve from: attribution models, semantic layers, experiments and LLM agents that answer metric questions in plain English.

4+ years in analytics, after a Mechanical Engineering degree that taught me to think in systems and failure modes before I ever wrote SQL.

```mermaid
flowchart LR
    A["NIT Jalandhar<br/>Mech. Engineering<br/>2018–22"] --> B["Reliance<br/><b>Manager</b><br/>Predictive modeling<br/>2022–23"]
    B --> C["OYO International<br/><b>Business Analyst</b><br/>Growth analytics<br/>2023–24"]
    C --> D["Myntra<br/><b>Data Analyst</b><br/>Revenue & pricing analytics<br/>2024–25"]
    D --> E["Careem<br/><b>Product Analyst</b><br/>Merchandising & clickstream analytics<br/>2025–now"]
```

---

## Selected work

### 🛒 Hierarchical attribution for in-app merchandising · Careem

**Problem.** In the grocery app a product sits inside a sub-page, which sits inside a category, which sits on the home page. Raw clickstream gives an add-to-basket (A2B) only to the last screen it happened on, so the home-page banners and categories that brought the user there got no credit.

**What I built.** A session-level, item-level attribution model that uses tap events to rebuild each user's path and gives full A2B credit to every parent asset in the chain, not just the last click. Rolled out across the whole grocery app.

```mermaid
flowchart LR
    H[Home page asset] -->|tap| C[Category] -->|tap| S[Sub-page] -->|tap| P[Product: ice cream]
    P -. add to basket .-> A((A2B))
    A -. credit .-> S
    A -. credit .-> C
    A -. credit .-> H
```

**Impact.** Became the base layer for all merchandising analysis and dashboards, giving Product Ops visibility into every asset's full journey and cutting manual reporting effort by about 80%.

### 🧱 Semantic layer migration for merchandising · Careem

**Problem.** The same metric meant different things on different dashboards, and AI tools had no reliable definitions to query against.

**What I did.** Led the merchandising migration end to end:

```mermaid
flowchart LR
    D[Centralised metric definitions] --> T[dbt models] --> CB[Cube semantic layer in Data Studio]
    CB --> L[Looker dashboards]
    CB --> AI[Org-wide AI / LLM tools]
```

**Impact.** One source of truth for merchandising metrics, and the same governed layer now grounds the company's LLM tools, so the AI and the dashboards return the same numbers.

### 🤖 Agentic data assistant · Careem

An internal AI agent, built on Super Agent, that lets PMs, merchant and growth teams ask product questions in plain English. Instead of a single prompt-to-SQL call, it runs an agentic workflow: understand the question, pick the right metrics from the semantic layer, query, check the result, then answer. Grounding it in the semantic layer keeps its numbers consistent with the dashboards. Cut ad-hoc data requests by about 80%.

### 🔔 Real-time dark-store downtime alerts · Careem

Automated monitoring with Slack alerts for inactive stores, giving the whole org visibility into dark-store downtime. Cut inactive-store downtime by 30% week over week.

### 💸 Targeted coupon experiment · Myntra

**Hypothesis.** Giving coupons to every user wastes spend on people who would convert anyway.

**Test.** Built segment-level funnels across 20 categories and 700K+ styles, then ran an experiment that targeted coupons only at low-conversion segments instead of all users.

**Result.** Coupon burn fell 40%: every ₹100 spent on coupons became ₹60.

### 📈 Revenue & margin planning · Myntra

Owned revenue and margin planning in the central revenue team. Built planning models from historical numbers, trends and growth targets; set up tracking of actuals against plan; and worked with category, finance and business teams to get plans approved.

**Impact.** Moving planning onto a data-backed model cut forecast error (MAPE) at platform level from 8% to 3%.

---

## Stack

```
SQL · Python · dbt · Cube · Looker · Amplitude
A/B testing · Attribution · Funnel & cohort analysis · Metric design
Agentic workflows · AI agents grounded in a semantic layer
```

## Currently exploring

- Agentic analytics: agents that notice a metric moving and explain why
- Incrementality testing and causal inference for merchandising

## Beyond the data

⚽ Right winger, still finding a game whenever I can·<br/>
🏍️ Long rides, because the bike is the reason to leave·<br/>
🏔️ From Uttarakhand, so the hills win every time.

---

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/naman-raturi/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:namanraturi107@gmail.com)
