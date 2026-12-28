# Trade less where it does not pay, and let the prefix forecast carry more of the joint book

The head's final book is a mean-variance compromise between the reference book
(the baseline and challenger sleeves) and the forecast read off the whole
prefix (drift phases, the JITOSOL/SOL pair, the volatility model), executed
hourly behind a no-trade band. Three of its settings lean the wrong way:

- The execution band (1.4x the leg's cost) lets hourly repricings trade for
  gains smaller than their fee, slippage and impact. Widening it to 3.5x
  keeps only repricings that clear their cost several times over.
- The joint book weighs the reference book at 55 against the forecast's 38
  of risk aversion, so the forecast — the only sleeve that reads the whole
  prefix jointly — is the junior partner. 45 against 42 keeps the reference
  ahead but lets the forecast move the book where it disagrees.
- The executed book is anchored 20% back to the raw reference, double-counting
  it after the joint book has already weighed it; 10% is enough. The outer
  blend that builds the reference moves the other way (head weight 0.3 to
  0.4), so the reference itself is steadier.

Evidence. Public samples (tools/backtest.mjs, 32 paths, candidate against the
head at aafda5b): Sharpe 6.77 against 6.70, mean gross 0.52, turnover 0.98x
of the head's, gain still positive at twice the costs. On 112 fresh paths
from a generator of our own (regime-switching volatility, fat tails, slow
drifts, fair-value reversion, a JITOSOL/SOL spread, calibrated to the public
samples' volatilities, betas and depths; two seed sets never used to pick the
settings) the gain is +0.13 to +0.26 of Sharpe at a return correlation of
about 0.995 with the head, positive in both halves of each set and at twice
the costs, with turnover about 0.89x of the head's. A mean-reversion overlay
and a momentum overlay on top of the head were both tried and both lost on
the samples and on our paths, so neither is in this change.
