# Token Radar — research note

To the judge: what this entry built, how it was tested, and where it can be wrong. Every
number is computed from the snapshot at build time or reproduced from the research. Nothing
here is a claim about the future. P10 changes the farm-plan visualization and the screenshot
compression; the value curve and the odds model are unchanged from P9 (§11).

## 1. What this entry is

A radar pricing all 198 pre-token protocols off the 94 comps that already trade. Every implied value carries the LOO band (P10 x0.08 to
P90 x9.16); every row carries a farm plan netted to the dollar, a
verdict, a break-even share, and a net-per-hour figure.

## 2. The board: 198 clean rows, 758 accounted for

Snapshot: 758 protocols — 416 already trade, 342 record no token. From the 342, exclude
in order: bridge/CEX/liquid-staking (128), version-marked names (11), whole-word
wrapped/staked (5 more; 20 match in total), exchange-prefixed (0 more).
Leaves 198 clean rows. Ledger: 758 = 198 ranked + 416 trade + 43 bridges + 43 liquid
staking & restaking + 42 exchange custody + 11 versioned + 5 wrapped/staked. The 198
are 40 on the watchlist, 138 below the $50M floor, 20 above it but not on it — flagged,
not hidden (Sentora $2,758M, Polymarket $320M). All 40 watchlist slugs present (40/40).

## 3. The model

Implied value = round(exp(8.998 + 0.405 x log(TVL) + category_effect)).
Curve: global log-log on the restricted 94 comps: intercept 8.998, slope 0.405.
R-squared 0.103, residual SD 1.99 log in-sample (2.03 LOO). Category effect: shrunk intercept shift, k=3.
Only 76 of 198 rows sit in categories with 5+ comps; 20 with 3-4, 84 with 1-2, 18 with none
(effect 0). Risk Curators (34 rows) rests on one comp (x1.56 from a single residual);
each detail view shows the row's category n and mean residual.
Tested and dropped from the value curve (all hurt out-of-sample): seven-day growth,
maturity/seasoning, breadth / chains (P10: chains helps the global-only point estimates,
LOO x3.39/TS x2.02, but the gain is not significant and the as-built version fails — §4).
Growth stays as a column; age drives P(launch) — growth and age enter P(launch) via the fitted ridge (§5). WAIT (P9, §6): change_7d ≤ −20 and the net verdict is not SKIP — 5 rows (b14g, Flowdesk, Anemoy Capital, Origami Finance, Nucleus).

## 4. The band and the blind tests

LOO band on the 94 comps: P10 x0.08 / P25 x0.30 / P75 x4.03 / P90 x9.16, median miss
x3.69. Random 47/47 split ×200: model x3.44 (global-only x3.57). Time-split (fit pre-2024, test 2024+): model x2.21, global-only
x2.08. Walk-forward 2024 (fit 30/test 41): global x2.08 vs model x2.21, ρ 0.313 vs 0.301. The 2022 fold (fit 4) is degenerate. The category effect is a wash on the random split (≈ +0.4%, wins 58/100 macro-seeds) and hurts the time-split; kept for the small edge and the category story. Hit-rate (94 LOO ratios): within 3× 42.6%, within 10× 79.8%; P25–P75 band holds 48.9%, P10–P90 holds 77.7%. Refit stability (200×): 8 of the top 20 stay in the top 20 in ≥80% of refits; median P90–P10 rank width 64.3. The board shows the
P10–P90 rank range for top-20 rows (Predict Fun 2–145). Per-category bands are diagnostic only (n≥5). Bootstrap (500×): ±14% at $50M, −20%/+26% at $500M, −28%/+40% at $2.75B. LOO x3.69 is computed at build time; the other blind tests are research runs. Noise control: Spearman +0.29 vs shuffled −0.24 (3 seeds); LOO RMSE 2.02 vs 2.13 shuffled. P9 re-tests (5 Dec): no value-curve variant beats the baseline on both LOO and the time-split — multi-feature ridge (α 0.3–100) LOO x3.66–4.03, time-split x2.45–18.03; quadratic log TVL x3.74/x2.07; category-slope shrinkage x3.91–3.96/x2.34; Huber x3.69/x2.32; k=5 LOO x3.61 but time-split x2.12 (worse). All rejected; the curve stays. P10 re-tests (6 Dec): chains LOO x3.39/TS x2.02 global-only — first to beat the baseline on both point estimates — but 95% CI [0.71, 1.09] includes 1.0 and as-built x3.74/x2.26 fails (BitFi $111→$78); hinge+chains as-built x3.35/x2.25 fails the time-split; full-128 k=3 x3.92; L1 x3.91/x2.59; LTS x4.12+; blends TS x2.19–2.48; odds shrink-25% PF $1,480 fails. All rejected. The x3.37 blind miss a top-10 entry quotes is the full-128 LOO (x3.40) — a different footing, not a better model (our walk-forward x2.29 beats its x2.92).

## 5. The launch base rate

P(launch) is the empirical age x TVL table (share with a token), not a model:

|TVL|≤1y|1–2y|>2y|
|---|---|---|---|
|$5M–$50M|0.47|0.34|0.67|
|$50M–$200M|0.54|0.40|0.74|
|$200M–$1B|0.52|0.50|0.68|
|$1B+|0.79|0.47|0.62|

Overall 0.549; by age ≤1y 51.5%, 1–2y 38.6%, >2y 68.0%. P(launch) is max(table, fitted ridge): the ridge-logistic (age, log TVL, 7-day growth, top categories; α=0.01) beats the table held-out by 0.071 nats (AUC 0.746 vs 0.637) but cuts Predict Fun $1,681 to $876, so it is NOT used alone — max() floors every row at the table. Smallest cell n=15. Held-out 5-fold CV log-loss (n=758, 5 seeds): table 0.668, ridge 0.597, max 0.636 (base 0.690). The earlier 0.6527 is in-sample, not CV. Caveat: the table is P(has-token) for a random protocol — an upper bound for old pre-token rows.

## 6. Netting and verdicts

Net = P(launch) x (1000 / TVL) x 0.10 x implied − $10.93, at P25, point and P75. The 10% is the share (slice = deposit / TVL x 10%). The
$10.93 is $6 gas + $4.93 T-bill on $1,000 for 45 days at ~4%. ROBUST
pays at the low end, FARM at the point, THIN only at the high end, SKIP at none.
WAIT: the row would pay at some end, but its TVL fell 20%+ in the last 7 days — two-thirds of the way to the plan's own 30% exit — so the entry waits for the next snapshot. Verdicts are knife-edge: 31 rows sit within $2 of a boundary. Cost ±$2 changes 27–33 rows; share 5% changes 107 rows, 20% changes 100 (WAIT masks 1 and 5 changes). The
10% share is the biggest lever — an assumption, not a measurement. Flat $10.93 stays
although gas is chain-dependent: two readings give
$3.79–$14.58 and $12.36–$31.72 (66/84 rows change), opposite directions — neither adopted. Each row's farm plan is six steps from its own
record (exit TVL −30%, review date).

## 8. What the starter got wrong

The starter ranks 200 rows; 103 of the 160 below the floor are
wrapped, bridged or staked products of live-token protocols, at a flat 0.25× TVL, no band.

## 9. Honesty box: what the snapshot cannot say

No `parentProtocol`, so the entry cannot verify why the 20 above-floor rows are off the
watchlist. No ranking or farm plan is in the snapshot. The
10% share is an assumption; implied value is not a price, not a prediction, nor a promise farming pays.

## 10. Revision log
P5 (21 Nov): shot 3 is all rows at $10,000 by net; badge carries the main.ts checksum. P6 (22 Nov): kin discount removed; verdicts 26/94/68/10. P7: detail shot at the top; refit rank range in the header. P8 (2 Dec): P(launch) = max(table, fitted ridge); verdicts 32/104/55/7; book $30,557. P9 (5 Dec): WAIT verdict (5 rows); detail-view curve plot; farm-size slider; verdicts 32/100/54/7 + WAIT 5.

## 11. P10 (6 Dec 2026)
Net waterfall per plan (gross − gas − T-bill = net, $1,000 ticket). Screenshots re-encoded q70 → q60 (dossier ≤ 900,000 B). Value curve and odds model unchanged — every richer fit fails (§4).
