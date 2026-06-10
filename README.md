# 📊 Market Research Skill

> Give it a URL or a one-line product pitch. Get back a polished, PM-grade competitive-intelligence report — in minutes.

A [Claude](https://claude.ai) **Skill** that conducts thorough, source-backed competitive market research and renders it as a single, scannable HTML report: risk/gap/opportunity findings, a scored comparison matrix, pricing & marketing audits, SWOT, a 2×2 positioning map, Blue Ocean / Kano / Jobs-to-be-Done frameworks, a sequenced action plan, and sales battlecards.

<!-- Replace with a real screenshot of a generated report -->
<p align="center">
  <img src="docs/report-preview.png" alt="Example market research report" width="720">
</p>

---

## ✨ What it does

From a **single URL** or a **short product description**, the skill:

- 🔎 **Researches the market** across 12 dimensions — competitors, pricing, sentiment, SEO/language, M&A, AI commoditization, platform dependency, trademark conflicts, and more.
- 🧩 **Synthesizes findings** into scannable cards tagged **RISK / GAP / OPPORTUNITY**.
- 📐 **Builds the full PM deliverable** — company grid, 1–5 capability matrix, pricing & marketing audits, customer-perception synthesis, SWOT, and a 2×2 positioning map with the white space marked.
- 🧠 **Applies strategic frameworks** — Blue Ocean ERRC, the Kano model, and Jobs-to-be-Done.
- 🎯 **Translates to action** — a sequenced Now / Next / Later plan with owners and dates, plus a gap analysis, win/loss signals, roadmap triggers, and sales battlecards.
- 🖼️ **Renders a polished HTML report** you can read in ten minutes and share with stakeholders.

It's built to be **honest**: where a hard number (funding, traffic, ratings) can't be verified, it's marked directional rather than invented, and high-stakes claims (M&A, trademark, pricing) are flagged for confirmation.

---

## 🚀 Quick start

### 1. Install the skill

**Claude Code** (CLI) — drop the folder into your personal skills directory:

```bash
git clone https://github.com/YOUR-USERNAME/market-research-skill.git
mkdir -p ~/.claude/skills
cp -r market-research-skill/market-research ~/.claude/skills/
```

**Claude desktop / web app** — upload the packaged skill:

1. Download or build `market-research.skill` (see [Packaging](#-packaging)).
2. In the app, go to **Settings → Capabilities → Skills → Upload**.
3. Select the `.skill` file.

### 2. Use it

Just ask — the skill triggers automatically on competitive-research requests:

```
analyze the competition for https://example.com

research this market: a subscription app for dog-walkers

who are we up against if we launch a budget meal-kit in Europe?
```

The skill researches, builds the report, and saves it to your working directory as
`<product-name>-market-research.html`.

---

## 🏗️ Architecture

A skill is three kinds of files working together under **progressive disclosure** — the model only loads what it needs, when it needs it.

```mermaid
flowchart TD
    A[User input:<br/>URL or product description] --> B{SKILL.md<br/>method + workflow}
    B -->|reads on demand| C[references/framework.md<br/>12 dimensions + JSON schema]
    B --> D[Research the market]
    D --> D1[WebFetch the product]
    D --> D2[Parallel web searches:<br/>competitors · pricing · sentiment<br/>· SEO · M&A · trademark · AI threat]
    D1 --> E[Synthesize + cluster]
    D2 --> E
    E --> F[Structured JSON<br/>findings · matrix · SWOT<br/>· positioning · frameworks]
    F --> G[scripts/build_report.py<br/>deterministic renderer]
    G --> H[Polished HTML report]
    E --> I[Action plan + battlecards]
    I --> F

    style B fill:#eef2ff,stroke:#3b5bdb
    style G fill:#e9f7ee,stroke:#16a34a
    style H fill:#fff4e5,stroke:#d97706
```

| File | Role |
|------|------|
| **`SKILL.md`** | The brain — trigger description, the six-step method, and the quality bar. Always in context. |
| **`references/framework.md`** | The playbook — the 12 research dimensions, search patterns, and the full JSON schema. Loaded on demand. |
| **`scripts/build_report.py`** | The hands — a dependency-free Python renderer. The model produces *data*; the script produces *layout*. |

The key design choice: **judgment is the model's job, rendering is the script's.** The report can't come out malformed, the styling never drifts, and every section degrades gracefully if research was thin.

```
market-research/
├── SKILL.md                  # workflow + four-pillar method
├── references/
│   └── framework.md          # 12 dimensions + JSON schema
└── scripts/
    └── build_report.py       # stdlib-only HTML renderer
```

---

## 🧱 The four-pillar report

1. **Research program** — objective, competitor segmentation (direct / indirect / emerging / substitute), evaluation criteria.
2. **Standardized deliverable** — findings + company grid, comparison matrix, pricing, marketing audit, perception, SWOT, positioning map, recommendations.
3. **Strategic frameworks** — ERRC, Kano, Jobs-to-be-Done.
4. **Operational handoff** — gap analysis, win/loss signals, roadmap triggers, sales battlecards.

---

## 🛠️ Running the renderer directly

You can render any report JSON without the model — handy for testing or templating:

```bash
python3 market-research/scripts/build_report.py data.json -o report.html
```

- **No dependencies** — Python 3 standard library only.
- **Every field optional** except `product.name`; missing sections are skipped cleanly.
- Mark the analyzed product with `"is_subject": true` in any row to highlight it.

The full schema lives in [`references/framework.md`](market-research/references/framework.md).

---

## 📦 Packaging

To build the uploadable `.skill` file (a zip of the skill folder):

```bash
cd market-research && zip -r ../market-research.skill . -x '*.DS_Store' '*__pycache__*'
```

> **Note:** Claude's app caps the SKILL.md `description` field at **1024 characters**.

---

## ⚠️ Limitations

- Research quality depends on what's publicly searchable; niche or private markets yield thinner data.
- Hard figures that can't be verified are marked directional — **confirm M&A, trademark, and pricing claims before acting on them.**
- It's a decision *accelerant*, not a replacement for primary research on high-stakes bets.

---

## 🤝 Contributing

Issues and PRs welcome — new research dimensions, report sections, or renderer improvements especially. Please keep the renderer dependency-free and the schema backward-compatible.

---

## 📄 License

[MIT](LICENSE) © YOUR-NAME

---

<p align="center"><i>Built as a Claude Skill. Research should be a reflex, not an event.</i></p>
