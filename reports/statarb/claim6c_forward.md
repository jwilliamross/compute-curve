# Claim 6c forward test (shadow), sessions 2026-10-06 to 2026-12-30

Sessions 2026-02-20 to 2026-10-05, frozen pooled regions. Costs: per-symbol quoted-spread costs (half the median NBBO spread + 2 bps slippage, ASSUMPTION; reports/statarb/claim6c_spreads.json), sell fee 1 bp, borrow 3%/yr on shorts. Stress: all costs x2, borrow 10%/yr.

## SA2-M (weights)

- Sessions / trades: 60 / 482
- Mean daily net return -1.76 bps, 95% CI [-14.74, 14.85] bps
- Annualized net Sharpe -0.23 (SE 1.90), bootstrap CI [-2.34, 1.79]
- C1: one-sided Newey-West p 0.563, Holm 0.927: fail
- C2: mean at stress costs -5.18 bps: fail
- **Verdict: forward test failed.**

## SA2-L (weights)

- Sessions / trades: 60 / 161
- Mean daily net return 0.58 bps, 95% CI [-5.50, 8.38] bps
- Annualized net Sharpe 0.14 (SE 1.83), bootstrap CI [-1.92, 1.83]
- C1: one-sided Newey-West p 0.464, Holm 0.927: fail
- C2: mean at stress costs -0.85 bps: fail
- **Verdict: forward test failed.**

## SA2-M (shares)

- Sessions / trades: 60 / 482
- Mean daily net return 0.96 bps, 95% CI [-10.45, 15.48] bps
- Annualized net Sharpe 0.14 (SE 1.91), bootstrap CI [-1.74, 2.08]
- C1: one-sided Newey-West p 0.461, Holm 0.923: fail
- C2: mean at stress costs -2.38 bps: fail
- **Verdict: forward test failed.**

## SA2-L (shares)

- Sessions / trades: 60 / 161
- Mean daily net return 0.16 bps, 95% CI [-5.40, 6.74] bps
- Annualized net Sharpe 0.04 (SE 1.96), bootstrap CI [-1.76, 1.95]
- C1: one-sided Newey-West p 0.489, Holm 0.923: fail
- C2: mean at stress costs -1.27 bps: fail
- **Verdict: forward test failed.**

