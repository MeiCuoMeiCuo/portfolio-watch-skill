# Portfolio Watch Skill — One-Pager

## The real problem

The assignment is not "build a portfolio dashboard." It is "build the thing that
builds a good portfolio dashboard **for a portfolio I've never seen**." That
reframing drives every decision below. The hard part is not fetching prices —
Alva already has 250+ data sources. The hard part is **judgment that
generalizes**: what counts as a real move versus noise, and how to say it
without either flooding the user or missing the one thing that mattered.

## Positioning: monitoring, not picking

I deliberately scoped this as a *defensive* skill. A momentum/screening product
answers "what should I buy"; Portfolio Watch answers "is anything happening to
what I already hold, and should I care." That distinction sets the success
metric: not returns, but **signal-to-noise** — the fraction of alerts that were
worth the interruption. A watch tool that pushes 20 things a day has failed even
if all 20 were technically true.

## The one idea that makes it reusable: relative, self-calibrating parameters

A fixed rule like "alert on a 5% move" is the trap. 4% is a quiet day for NVDA
and an earthquake for KO. So every threshold is expressed relative to each
ticker's **own** recent history:

- **Move detection** uses a z-score against the ticker's own 20-day volatility,
  cross-checked against its own 95th/99th-percentile historical move. Both must
  agree, which kills false alarms when volatility regime shifts.
- **Noise vs signal** is handled by relative strength: subtract the sector's
  move. A name rising inside a market-wide rally is beta (noise) and gets
  downgraded; a name moving against or beyond its sector is alpha (signal). This
  is the concrete, defensible answer to the assignment's "what is noise."
- **Ranking** combines price, volume, scheduled events, news salience, and
  relative strength into one weighted score, so when several signals fire, the
  user sees the top few, not all of them.

Because nothing is hardcoded, the same SKILL.md produces a sensible Playbook for
a tech book, a dividend book, or a mixed book with no edits — which is exactly
the reusability the brief demands.

## What I borrowed, and what I inverted

I studied a US-equity momentum dashboard (industry-momentum ranking, a candidate
pool, historical backtests). Its *parameter framework* — lookback windows,
cross-name normalization, percentile thresholds, weighted ranking — is exactly
what a watch tool needs. So I reused the framework and **inverted the objective**:
momentum tunes parameters to maximize return and happily tolerates false
positives; I tune the same parameters to protect the user's attention. Same
machinery, opposite optimization target. That inversion is the intellectual core
of the design.

## Interface and alert as one loop

The interface leads with a portfolio-level storyline ("your book is mostly
driven by AI-semis today") before the per-holding detail, so the user gets the
plot before the footnotes. Holdings are ranked by signal score, not
alphabetically, so real moves rise to the top. Each alert carries a deep-link
anchor straight to the matching holding's detail card — tapping a Telegram alert
lands you on the exact chart and reason, closing the loop the brief asks for.

## Honest limitations

Thresholds need history; new listings and illiquid names are flagged as
lower-confidence rather than silently trusted. The Skill reports facts and flags
anomalies — it never recommends trades or predicts prices. And it is only as
good as the underlying data provenance, so every visible number reads live from
a released Alva feed, never from memory or a hardcoded literal.

## Known limitations & v2 indicator roadmap

The current indicator set is a deliberate, defensible v1 — not the ceiling.
Naming its edges is part of the design:

- **RS is now beta-adjusted (shipped in v0.3), not a raw ticker−SPY diff.** The
  next step is full **factor attribution** — XOM's real driver is crude, JPM's is
  rates — so "signal vs noise" is decided against the right factor, not just a
  sector proxy.
- **Volatility estimate → EWMA/GARCH + a vol-regime signal.** A flat 20-day sigma
  reacts slowly to vol clustering, and worse, an inflating denominator can *mask*
  a genuine large move (a −11% day reading as z≈−1.3). A "realized-vol is itself
  spiking" meta-signal closes that blind spot.
- **Portfolio-level view.** Weight each signal by position size (a 3% move in a
  40% holding ≠ a 3% move in a 5% one), and detect **correlation/concentration** —
  four holdings moving together on one factor is a portfolio signal even when no
  single name is anomalous. This is what turns a stack of single-stock alerts into
  true portfolio watch.
- **A leading indicator.** Price, volume, and RS all lag. Options signals (IV
  spikes, unusual activity) often move first and are the one forward-looking
  dimension worth adding.
- **Sharper news & fundamentals.** News novelty/dedup against the price move
  (stale news shouldn't re-score), and estimate-revision breadth as a stronger
  fundamental signal than target-price changes.
- **Multiple-testing discipline.** Watching six dimensions across N names throws
  chance "2σ" events; a base-rate correction keeps a larger portfolio from getting
  noisier just by size.

The judgment call is scope: each of these adds complexity, so v1 ships the
robust core and names the rest as roadmap — which is itself the point. A monitor
you can trust is one whose author can tell you exactly where it stops.

## Why this is the right shape for Alva

It maps cleanly onto Alva primitives: a scheduled **feed** computes the signals
and emits an alert sidecar, a **Playbook** renders them live on the design
system, and **push subscriptions** carry alerts to the user's IM channel. Feed-
first and live-read by construction, so it stays correct as the market moves —
which is the whole point of a thing that "keeps an eye on" a portfolio.
