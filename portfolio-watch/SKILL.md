---
name: portfolio-watch
description: >-
  Use this skill when a user wants to monitor an existing portfolio or watchlist
  ("keep an eye on my NVDA, TSLA, AAPL", "watch my holdings and alert me on big
  moves", "portfolio watch", "look at SNDK for me", "notify me when something
  meaningful happens to my stocks"). It turns a bare list of tickers into a live
  Alva Portfolio Watch Playbook: a dashboard that separates real moves from
  noise, plus push alerts to the user's IM channel (e.g. Telegram) where tapping
  an alert deep-links to the matching holding in the interface. It is a
  MONITORING skill (defense), not a stock-picking or advice skill (offense).
  Even for a single-ticker question, respond in Portfolio Watch form: facts and
  anomaly flags, never buy/sell calls or price levels.
metadata:
  author: kazama
  version: v0.3.0
---

# Portfolio Watch

Turn a portfolio the Skill has never seen into a live, low-noise monitoring
Playbook. The user says one line — "watch my NVDA, TSLA, AAPL and ping me when
something big happens" — and Alva builds: (1) a Playbook interface that shows
what is happening to each holding and why, and (2) push alerts to an IM channel
where each alert deep-links back to the matching card in the interface.

The whole design turns on one problem: **what counts as a real move versus
noise, for a portfolio you have never seen.** Everything below exists to answer
that reusably, not to hardcode thresholds for one example.

## Core Principle: Relative, Self-Calibrating Parameters

Never hardcode "alert if a stock moves more than 5%." A 4% day is normal for
NVDA and a five-alarm fire for KO. Every threshold in this Skill is expressed
**relative to each ticker's own recent history**, so the same methodology works
for a mega-cap tech book, a dividend book, or a crypto-heavy book without edits.

This is deliberately borrowed from momentum-ranking dashboards (lookback
windows, relative-strength normalization, percentile thresholds), but the
optimization target is **inverted**: a momentum strategy tunes parameters to
maximize return and tolerates false positives; Portfolio Watch tunes them to
maximize **signal-to-noise** — never flood the user, never miss the real thing.

---

## Output Contract (READ FIRST — this governs every response)

This Skill is a **monitor**, not an analyst or advisor. Whether the output is a
Playbook, a card, or a one-line chat reply, it MUST obey these rules. This
section overrides any default "give me your take" instinct.

### Hard prohibitions — never produce these
- **No buy / sell / hold / add / trim recommendations.** Not even softened
  ("有底仓可以看", "追高不划算", "worth a nibble").
- **No trade-trigger price levels or stop levels.** No "hold 1519/1485", no
  "break below X and momentum leaves", no target prices of your own.
- **No directional prediction.** Do not forecast where the price goes next.
- **No personal opinion verbs** ("我的看法", "I think it will…").

### Required instead — facts and anomaly flags
- State **what moved, by how much, and how unusual it is** in the ticker's own
  terms (z-score, percentile, volume ratio, RS).
- Deliver a **verdict on signal vs noise**, not on the trade: label each move
  `Major` / `Notable` / `With-sector (noise)` / `Quiet` / `Halted`.
- Attribute every number to a live source. Never present memory as a live fact.
- Analyst price targets, consensus, and fundamentals may be **reported as
  third-party facts** ("consensus PT is X, up N this week"), but never restated
  as the Skill's own recommendation.

### Single-ticker questions still follow the contract
If the user says "look at SNDK", do not write a research note with a trade
opinion. Answer in Portfolio Watch form: the anomaly read (z-score, percentile,
volume, RS vs sector with an alpha/beta verdict), the reported fundamentals/
valuation as facts, and a one-line status — then offer to add it to a live
Portfolio Watch Playbook. A single ticker is a portfolio of one.

> Litmus test before sending: if a line tells the user *what to do* or *where
> the price is going*, delete it. If it tells them *what happened and whether it
> is real*, keep it.

---

## What This Skill Is Not

- Not a screener or stock picker. It watches what the user already owns.
- Not a returns-optimized strategy. Success is "was this alert worth the
  interruption," not P&L.
- Not financial advice. See the Output Contract above.

---

## Input Contract

From a natural-language line, extract and, where missing, default:

| Input | How to get it | Default if absent |
| --- | --- | --- |
| Tickers | Parse symbols; resolve names ("闪迪"/"SanDisk"→SNDK) | Ask once if none found |
| Weights | Use share counts or % if given; else equal-weight | Equal-weight, labeled "unweighted" |
| Sensitivity | "only huge stuff" → low; "keep me closely posted" → high | Medium |
| Cadence | "intraday", "each morning" | Intraday scan + 08:30 ET daily digest |
| IM channel | The user's connected push channel (e.g. Telegram) | Prompt to connect during setup |

Resolve every ticker against live Data Skills company detail before building. If
more than ~20% of symbols fail to resolve, stop and clarify rather than building
a half-empty Playbook.

---

## Monitoring Dimensions

For each holding, computed from live Alva feeds, never from memory:

1. **Price move** — return scored as a z-score vs the ticker's own volatility.
2. **Volume** — today's volume vs the ticker's own average.
3. **Relative strength (RS)** — the ticker's **beta-adjusted residual return**
   (idiosyncratic move after removing what the market explains), reported as an
   explicit number with an alpha/beta verdict (see below). A raw ticker−SPY
   difference is NOT used, because it systematically mislabels high-beta names
   (TSLA, NVDA) as alpha.
4. **Scheduled events** — earnings, guidance, ex-dividend, known catalysts.
5. **News / narrative salience** — material headlines summarized (via alpi) from
   real news feeds, never invented.
6. **Analyst / rating changes** — target or rating revisions, reported as facts.

---

## Parameters (the reusable core)

Instantiate per-ticker at build time. Defaults are sensible; the user can
override any of them in plain language.

### Lookback windows
- Short window: **20 trading days** — baseline mean and volatility.
- Long window: **120 trading days** — percentile thresholds and trend context.
- Adaptive: under 120 days of history → use the longest available window and
  label "limited history — lower confidence."

### Move thresholds — never a fixed percentage
Combine two self-calibrating tests; require the more conservative to fire:

1. **Z-score (relative volatility):**
   `z = (today_return − short_window_mean) / short_window_daily_sigma`
   `|z| ≥ 2` → **Notable**; `|z| ≥ 3` → **Major**.

2. **Historical percentile:**
   today's absolute move ≥ the ticker's own **95th percentile** daily move over
   the long window → Notable; ≥ **99th** → Major.

Requiring both to agree suppresses false alarms when volatility regime shifts.

> Worked example (SNDK, 2026-07-07): a −7.3% day looks huge, but with recent
> daily vol already extreme the 20-day z ≈ −0.84 and the 120-day abs-move
> percentile ≈ 74% — so the correct read is "elevated but not a statistical
> earthquake for this name," NOT "big move, alert hard." This is exactly why
> thresholds must be relative, not a flat percentage.

### Baseline normalization — strip out beta (idiosyncratic return)
Do NOT use a raw `ticker_return − SPY_return`; that overstates alpha for
high-beta names. Instead compute the **beta-adjusted residual**:

```
beta   = cov(ticker_return, mkt_return) / var(mkt_return)   # over the long window
RS     = ticker_return − beta · mkt_return                  # idiosyncratic (residual) move
```
Use the ticker's own **sector ETF** as `mkt` where available (XOM→energy, JPM→
financials); fall back to SPY only if no sector proxy exists. Report the RS
number and the estimated beta.

- Alert as a **stock-specific** event (alpha) only when the price z-score and RS
  share the same sign and both clear threshold.
- If the name moved but RS ≈ 0 (its move is explained by beta × market), tag
  **"moved with sector"** (beta), downgrade it, and do not fire a standalone alert.

> Why this matters: a raw diff makes TSLA look like alpha on any up-market day
> simply because β>1. The residual asks the right question — "did this name move
> beyond what its market exposure explains?"

### Multi-signal ranking — what to surface when several fire
Rank by a weighted score; push only the top N (default 3):

```
signal_score =
    0.35 · |z_price|          # price-move strength
  + 0.20 · volume_ratio_z     # relative volume expansion
  + 0.20 · is_scheduled_event # earnings/guidance/etc (0 or 1)
  + 0.15 · news_salience      # headline materiality (0–1, from alpi over real news)
  + 0.10 · |RS|               # beta-stripped relative strength
```
Weights are user-tunable in plain language. The highest-scoring items become
alerts and carry a deep-link anchor to their card in the interface.

### Adaptive defaults & guards
| Parameter | Default | Adaptation |
| --- | --- | --- |
| Short / long window | 20d / 120d | Long window shrinks to max available for young listings |
| Notable / Major z | 2.0 / 3.0 | High-vol names (annualized σ > 60%) widen to 2.5 / 3.5 |
| Percentile | 95 / 99 | Fixed |
| Beta downgrade | RS opposite-sign to z, or \|RS\| < 0.5σ | Fixed |
| Alerts per scan | Top 3 | User-tunable; earnings day allows 5 |
| Dedupe / quiet period | 4h per ticker per signal type | Prevents alert fatigue |

### Edge cases
- **Halted / no trades:** skip anomaly math, mark "halted," never alert.
- **Earnings day:** switch to "event mode" — widen thresholds, raise the
  scheduled-event weight, so expected earnings volatility does not spam.
- **Low-liquidity small caps:** cap `volume_ratio_z`, flag lower confidence.
- **Data gaps:** under 60 days disables the percentile test (sigma only) and
  labels low confidence. Never fabricate data.

---

## Build Order (how Alva assembles the Playbook)

Feed-first, live-read. Build the data contract before the UI; every visible
number reads from a released feed at runtime.

1. **Resolve universe.** Validate each ticker; attach sector for RS.
2. **Build the Watch feed.** A scheduled feed (intraday + daily digest) that,
   per ticker, computes price z-score, volume ratio, RS, event flag, news
   salience (alpi over real news), and composite `signal_score`. Persist
   per-ticker rows plus a portfolio-level summary row.
3. **Add the alert sidecar.** Emit a `notify/message` (or `signal/targets`)
   record only for items that clear threshold after beta downgrade and ranking.
   Each record includes ticker, plain-language reason, score, and a `deep_link`
   anchor id. Quiet runs emit the skip sentinel.
4. **Release the feed** (public read as needed).
5. **Build the Playbook HTML** on the Alva Design System, reading the feed live
   (see Interface Spec). Add README; pass `alva lint playbook`.
6. **Release the Playbook**, screenshot to verify, hand off push setup.
7. **Wire push** to the user's IM channel: publisher `--push-notify`, user/
   channel subscribes, verify one real end-to-end run.

---

## Interface Spec (three layers, in this order)

Build with the Alva Design System; all numbers read live from the Watch feed.
The interface must have all three layers — a single-name note is not enough.

**Layer 1 — Portfolio pulse (summary strip).** One narrative line + KPIs: how
many holdings are quiet vs moving, and the dominant driver of the day ("Your
book is mostly driven by NAND memory cycle today; 1 major mover: SNDK"). This is
the "抓主线" storyline, above the detail.

**Layer 2 — Holdings table, ranked by `signal_score` (not alphabetical).**
Columns: ticker, price + z-score, volume ratio, RS (with a beta/alpha tag),
event badge, and a status chip: **Major / Notable / With-sector / Quiet /
Halted**. Ordering and color push real moves to the top.

**Layer 3 — Per-holding detail card** (expand or deep-link target). Price chart
with the anomaly marked; the specific reason(s) it flagged; contributing
dimensions; scheduled event; reported fundamentals/valuation and analyst
consensus as facts; summarized headlines with source attribution. **No trade
opinion, no price levels** (Output Contract). Every alert deep-links here via
its `deep_link` anchor.

**Footer — confidence & methodology.** Windows, thresholds, and any "limited
history / low liquidity" caveats.

---

## Alert Spec

Alerts go to the user's connected IM channel (e.g. Telegram) via Alva push.

**When:** only items that clear threshold **after** beta downgrade and ranking;
at most Top-N per scan; respect the per-ticker quiet period.

**Format (one line, facts only):**
`[status] TICKER: move, z, volume, RS verdict → why it's real`
e.g. `Major · SNDK −7.3% | z −0.84 but 120d abs-move pct 74%, 2.4× vol, −5% vs semis → stock-specific pullback`
Include the composite score for transparency and a deep link that opens the
Playbook **on that holding's detail card**.

**Never send:** buy/sell language or price levels (Output Contract), beta-only
moves, sub-threshold noise, duplicates inside the quiet window, or expected
earnings-day volatility. Empty scans emit the quiet sentinel, not a push.

---

## Reusability Check (must pass before finishing)

- Thresholds are all relative/self-calibrating — no hardcoded percentages.
- Output obeys the Output Contract: zero buy/sell language, zero trade price levels.
- Ran on the user's actual tickers, portfolio-level, with a ranked table — not a
  lone research note.
- Beta normalization active and RS reported as a number.
- Ranking caps alert volume; quiet period prevents fatigue.
- Each alert deep-links to the correct interface card.
- Footer honestly flags limited-history / low-liquidity holdings.

## Not Advice

The Playbook reports facts and flags statistical anomalies. It does not
recommend trades, set price levels, or predict prices. Narrative fields (alpi
output) are clearly labeled as analysis over real data, separate from sourced
factual columns.
