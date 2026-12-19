# Business Ideas: consultant-style idea lab

Every business idea goes through the same flow a strategy team would use:

**Problem → Customer → Market size (TAM/SAM/SOM) → Competitors → Solution options → Business model → Risks and kill criteria → Recommendation → Deck**

## How to use it

1. Copy `_template/idea-brief.md` to `ideas/<idea-slug>/brief.md`.
2. Add a row to `ideas-tracker.csv`. This file feeds the dashboard later.
3. Ask Claude to "analyse ideas/<idea-slug>". It fills in each section and gives a source for every number.
4. Once the storyline holds up, turn it into a deck with **hire-your-mck** (see the toolkit below).

Stages: `Raw → Framed → Sized → Validated → Deck → Go / Park / Kill`

## Toolkit: GitHub repos reviewed in Dec 2026

All repos below are MIT-licensed Claude Code / agent skills.

| Repo | Stars | What it's for | Verdict |
|---|---|---|---|
| [brianlee0113/hire-your-mck](https://github.com/brianlee0113/hire-your-mck) | ~1.8k | McKinsey-style **decks**: storyline first, action titles, editable PPT charts, and an Excel workbook that sources every number. Modes: ghost deck, full deck, deep deck (7-step problem solving with an issue tree) | **Best for the final deck.** Built by an ex-McKinsey consultant. Its QA checker rejects unsourced numbers and weak titles |
| [aipiratesMunich/open-strategy-firm](https://github.com/aipiratesMunich/open-strategy-firm) | small | Engagement manager (problem statement, hypothesis, issue tree, market sizing), financial modeller (Excel with live formulas), and a **partner-review** skill that sends weak work back | **Best for thinking and challenging an idea.** Hypothesis-driven, like a real case team |
| [MaxKmet/idea-validation-agents](https://github.com/MaxKmet/idea-validation-agents) | ~540 | 15 skills: TAM/SAM/SOM builder, competitor mapper, pricing and willingness to pay, CAC, retention, idea scoring, pivot engine, decision memo | **Best for go/kill screening** of early ideas |
| [emotixco/claude-skills-founder](https://github.com/emotixco/claude-skills-founder) | ~1.1k | `/validate-idea` (7-dimension scorecard), `/competitor-matrix`, `/persona-gen`, `/pricing-strategy`, `/go-to-market`, `/pitch-deck` | Strong founder toolkit with published examples and evals |
| [abinauv/business-consulting](https://github.com/abinauv/business-consulting) | ~50 | 16 skills and 24 commands: `/market-scan`, `/competitor-profile`, `/swot`, `/market-entry`, `/financial-model` | Broad frameworks library. Not updated since Feb 2026 |
| [anotb/management-consulting-plugin](https://github.com/anotb/management-consulting-plugin) | ~80 | Full engagement lifecycle: strategic analysis, financial modelling (NPV/IRR), due diligence, proposals | Actively maintained. More focused on consulting delivery than idea discovery |

Also worth a look: `RefoundAI/lenny-skills` (86 product management skills), `chefjefff/mckinsey-problem-solving` (the 7-step method as one skill), `kgraph57/mckinsey-style-visualization-skill` (consulting visuals), `norahe0304-art/30x-mckinsey-research-deck` (market-research decks with verified numbers), `zszendro/vc-teardown` (a VC-style stress test).

### Recommended stack

- **Frame and challenge:** open-strategy-firm (`strategy-engagement` + `partner-review`)
- **Size and screen:** idea-validation-agents (`tam-sam-som-builder`, `competitor-mapper`, `idea-scoring`)
- **Present:** hire-your-mck (ghost deck first, then full or deep deck)

Install, for example:

    claude plugin install hire-your-mck --marketplace brianlee0113/hire-your-mck
    npx skills add aipiratesMunich/open-strategy-firm
