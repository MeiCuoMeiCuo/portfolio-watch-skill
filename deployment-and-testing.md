# Deployment & Testing Guide — Portfolio Watch Skill (v0.3)

This is your step-by-step for producing **Deliverable 2** (a live Playbook with
working interface + alerts, as a share link). The Skill is a single SKILL.md, so
the fastest path is pasting it into Alva chat. Do these in order.

> v0.3 note: RS is now the **beta-adjusted residual** (with the ticker's sector
> ETF as benchmark), not a raw ticker−SPY diff. When you verify, expect the
> holdings table to show each name's **beta** and an **alpha/beta** tag, and
> high-beta names (TSLA, NVDA, MU) to be classified more accurately.

---

## Part A — Deploy the Playbook

### Step 0. Prerequisites
- An Alva account at https://alva.ai (sign in yourself — don't share credentials).
- An IM channel connected for push (e.g. Telegram) in your Alva account settings.
  Do this now if it isn't already; alerts have nowhere to go otherwise.

### Step 1. Load the Skill
Open the Alva chat and paste the **entire contents of `portfolio-watch/SKILL.md`**
into the message box, then send it. This gives Alva the methodology.

> Route note (from the assignment): pure-SKILL.md skills are delivered by pasting
> straight into Alva chat. No `npx skills add` needed unless you later add code.

### Step 2. Trigger a build
In the next message, give it a real portfolio (see test cases below), e.g.:

```
Using the Portfolio Watch skill above, watch my NVDA, TSLA, and AAPL and ping
me on Telegram when something meaningful happens. Build the Playbook.
```

Alva should: resolve the tickers, build a scheduled Watch feed, compute the
z-score / RS / volume / event / news signals, build the Playbook HTML on the
design system, and release it.

### Step 3. Answer its one planning question
For nontrivial builds Alva asks at most one blocking question (e.g. cadence or
sensitivity). Answer it in one line; don't over-specify.

### Step 4. Verify the interface
When it returns a Playbook URL (`https://alva.ai/u/<you>/playbooks/<name>`),
open it and check the **Interface acceptance checklist** below.

### Step 5. Wire and verify alerts (the loop the assignment grades)
Ask Alva to finish push setup:

```
Subscribe me to this Playbook's alerts on my Telegram channel.
```

Then **force a test alert** so you can prove the loop without waiting for a real
2σ move (markets are quiet most of the time — see the note below):

```
Send a test alert to my Telegram for the current top-ranked holding, including
the deep link back to its detail card.
```

Confirm three things:
1. A message actually lands in Telegram.
2. It contains ticker + status + a plain-language reason (no buy/sell language).
3. **Tapping it opens the Playbook on that holding's detail card** (deep link).

> Why you may see an all-"Quiet" board: `|z| ≥ 2` fires on only ~2–3% of trading
> days per name, and a scan run **outside US market hours** (e.g. 03:00 UTC ≈
> 11pm ET, market closed) only sees tiny after-hours drift. An all-quiet board is
> the monitor working correctly, not a bug. To see a live anomaly, refresh during
> US hours (13:30–20:00 UTC) or temporarily raise sensitivity (Notable at z≥1).
> To prove the alert plumbing regardless of the tape, use the test alert above.

### Step 6. Grab the share link
Use the canonical Playbook URL (not the raw deployed-HTML URL) as your
Deliverable 2 share link.

---

## Part B — Test Cases (paste-ready)

Run at least the first two. The point is to prove **reusability** — that the same
Skill handles portfolios it wasn't tuned for.

### TC1 — The brief's example (baseline)
```
Watch my NVDA, TSLA, AAPL and alert me on big moves via Telegram.
```
Expect: three holdings, ranked by signal score, alerts only on threshold moves.

### TC2 — A totally different book (reusability proof — the important one)
```
Watch my KO, JNJ, PG, and XLU and let me know if anything unusual happens.
```
Expect: because thresholds are relative, a 2% move in these low-vol names should
register as *more* significant than a 2% move would for NVDA. If the Skill
alerts sensibly here without any re-tuning, reusability is demonstrated. Include
this in your write-up.

### TC3 — Beta vs alpha (noise handling)
Run on a broad-market day. Expect: when the whole sector/market moves together,
holdings get tagged "moved with sector" and are **downgraded, not alerted**.
This is the money shot for the "what is noise" requirement — screenshot it.

### TC4 — Event mode (earnings)
```
Watch AAPL, MSFT, AMZN — a couple of them report this week.
```
Expect: on an earnings day the expected move doesn't spam as an anomaly; the
scheduled-event badge shows and event-mode thresholds apply.

### TC5 — Sensitivity override
```
Same portfolio, but only ping me for truly major moves.
```
Expect: threshold tightens (fewer, higher-conviction alerts).

---

## Part C — Acceptance Checklists

### Interface acceptance
- [ ] Portfolio pulse strip at top: quiet-vs-moving count + a one-line "main driver".
- [ ] Holdings ranked by signal score, **not alphabetical**.
- [ ] Each row shows price z-score, volume ratio, RS with a beta/alpha tag, event badge, status chip.
- [ ] Per-holding detail card: chart with the anomaly marked, the reason(s), contributing dimensions, sourced headlines.
- [ ] Methodology/confidence footer names the windows/thresholds and flags any limited-history or low-liquidity names.
- [ ] Every number is live from the feed (reload changes it intraday), not static.

### Alert acceptance
- [ ] A test alert actually arrives in the IM channel (Telegram).
- [ ] Alert text has ticker, status, a plain-language reason, and the score.
- [ ] Tapping the alert opens the Playbook **on that holding's detail card** (deep link works).
- [ ] Beta-only / sector-wide moves do **not** generate standalone alerts.
- [ ] No duplicate alerts inside the quiet window; no empty pushes on quiet scans.
- [ ] Alert count per scan is capped (Top-N), not one-per-ticker.

### Reusability acceptance (the graded core)
- [ ] TC2 ran on a different book with **no parameter edits** and behaved sensibly.
- [ ] No hardcoded percentage thresholds anywhere in what Alva built.
- [ ] Low-vol names correctly treat a small % move as significant; high-vol names correctly ignore it.

---

## Part D — Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Too many alerts | Beta downgrade not applied, or Top-N too high | Tell Alva to enforce RS normalization and cap alerts to 3 |
| No alerts ever | Thresholds too wide, or push not subscribed | Lower sensitivity; re-run Step 5 subscription |
| Board always "Quiet" | Scan ran off-hours, or genuinely calm tape | Refresh during US hours; it's correct behavior, use the test alert to prove the loop |
| RS looks wrong for a high-beta name | Using raw diff instead of residual | Confirm v0.3 SKILL.md is loaded; RS should show a beta and an alpha/beta tag |
| Alert link goes to homepage, not the holding | Deep-link anchor missing in feed record | Ask Alva to add a `deep_link` id per alert record and target it in HTML |
| Numbers don't change on reload | Static values baked into HTML | Ask Alva to make HTML read feed outputs live at runtime |
| A ticker shows empty | Symbol didn't resolve | Re-check the ticker; non-US names may need a suffix |

---

## Delivery packet recap
1. **Skill folder** — `portfolio-watch/SKILL.md` (zip it or push to GitHub).
2. **Playbook share link** — the canonical URL from Part A, Step 6, with the
   interface and Telegram alerts both verified.
3. **One-pager** — `one-pager.md`.
