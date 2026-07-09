# Portfolio Watch Skill (v0.3)

An Alva Skill that turns a bare list of holdings — "watch my NVDA, TSLA, AAPL and
ping me when something big happens" — into a live **Portfolio Watch Playbook**: a
dashboard that separates real moves from noise, plus push alerts to an IM channel
(Telegram / Discord) where tapping an alert deep-links to the matching holding.

It's a **monitoring** skill (defense), not a stock-picker or advisor.

## Repository contents

| File | What it is |
| --- | --- |
| `portfolio-watch/SKILL.md` | **The Skill (v0.3.0)** — paste into Alva to build a Playbook |
| `one-pager.md` | Design rationale + v2 indicator roadmap |
| `deployment-and-testing.md` | How to deploy, test cases, acceptance checklists |

## Core design

Every threshold is **relative and self-calibrating** to each ticker's own history
(z-score + historical percentile + beta-adjusted residual RS), so the same Skill
works for a portfolio it has never seen. The optimization target is
**signal-to-noise**, not returns — it borrows a momentum dashboard's parameter
framework and inverts the objective.

Three-layer interface: portfolio pulse strip → holdings table ranked by
`signal_score` → per-holding detail card. Alerts obey a strict output contract:
facts and anomaly flags only, never buy/sell calls or price levels.

## Live proof (Deliverable 2)

- Playbook: `https://alva.ai/u/zhangpeng0453/playbooks/sndk-nvda-mu-aapl-ko-watch`
- Reusability shown on two unrelated portfolios (`SNDK/NVDA/MU/AAPL/KO` and
  `TSLA/GOOGL/JPM/XOM/PFE`) with zero edits.
- Alert loop verified: a test alert delivered to Discord with a working deep link
  (`#detail-MU`) back to the holding's card.

## How to use

Paste `portfolio-watch/SKILL.md` into the Alva chat, then say e.g. "use this skill
to watch my NVDA, TSLA, AAPL and alert me on Discord." See
`deployment-and-testing.md` for the full walkthrough.
