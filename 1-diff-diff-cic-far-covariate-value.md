Title: ChangesInChanges: covariate values far from the others no longer hide them
Repository: igerber/diff-diff, into main
Branch: fix/cic-extreme-covariate

---

## Linked issue
- Part of #1066. This corrects two mistakes that I introduced in #1384.

The automated review on #1384 pointed out two wrong-result cases, and I missed them before the merge. I reproduced both on main.

1. **Covariate values far from the others.** #1384 divided each covariate by its largest deviation. If one value is about `1e9` times larger than the rest, or several are, the rest shrink below the solver's tolerance of `1e-7`. The quantile regressions then ignore the covariate, and no warning says so. (In the first example below, `cic` warns that outcomes lie outside the support, but it does so in all three versions; `qdid` gives no warning.)
2. **Large predictions.** #1384 treated predicted quantiles within `1e-12` of each other, relative to their terms, as equal. For predictions of about `1e10` or more, that also covers real differences.

What changes:

- Each quantile regression solves in units of its own cell: per covariate, the median of the values that are not zero, or `1e3` times the smallest one if the median is larger than that. A unit shared by the cells is not enough, because it is a far value itself when many values are far. The cell's median alone is not enough either, when most values of the cell are far.
- Each quantile regression is corrected to pass exactly through the observations that the solver puts on its line. The solver alone misses them by up to about `1e-12`; after the correction it is about `2e-16`.
- That makes a smaller tolerance possible: `2e-15` instead of `1e-12`.

The example from the review of #1384, where two of the four covariate values in one control cell are far:

| far value | `cic` before #1384 | `cic` main | `cic` this PR | `qdid` before #1384 | `qdid` main | `qdid` this PR |
|---|---|---|---|---|---|---|
| `1e6` | 22 | 22 | 22 | 19.5 | 19.5 | 19.5 |
| `1e10` | 22 | 12 | 22 | 19.5 | 9.5 | 19.5 |
| `1e12` | 22 | 12 | 22 | 19.5 | 9.5 | 19.5 |

ATT on 40 observations per cell, with one control value of the covariate moved far away:

| far value | `cic` before #1384 | `cic` main | `cic` this PR | `qdid` before #1384 | `qdid` main | `qdid` this PR |
|---|---|---|---|---|---|---|
| `1e6` | 6.18 | 6.18 | 6.18 | 4.81 | 4.87 | 4.87 |
| `1e9` | 6.18 | 6.33 | 6.18 | 4.81 | 5.09 | 4.87 |
| `1e12` | 6.18 | 6.53 | 6.18 | 4.81 | 6.36 | 4.87 |

(The small `qdid` difference to before #1384 is the intended effect of #1384 on ties.)

## Methodology references (required if estimator / math changes)
- Method name(s): `ChangesInChanges`, `method="cic"` and `"qdid"`, with covariates
- Paper / source link(s): no change to the method (Athey & Imbens 2006; the covariate version follows `qte` 1.3.1)
- Any intentional deviations from the source (and why): none new. The note on ties in REGISTRY.md has the new tolerance and unit, and the reason for both.

## Validation
- Tests added/updated: the example from the review, one far covariate value in either control cell, a cell in which two thirds of the values are far, predictions of about `1e10`, and quantile regressions that pass through their observations. 13 of the 17 new cases fail on main (the other four are the review's example at `1e3` and `1e6`), and all pass here. The invariance tests of #1384 pass unchanged.
- Backtest / simulation / notebook evidence (if applicable): I compared the conditional ranks with exact rational arithmetic, on samples of 37. With one far value (`1e6` to `1e14`), main had up to 109 of 111 ranks wrong. Here at most 5 of 111 differ, by one step of the quantile grid, and at `1e14` one fit in three stops with an error. When a third of the values are far (`1e6` to `1e11`), up to 50 of 111 ranks still differ, by at most 0.07 (main: up to 57 of 111 at `1e9`, and an error at `1e11`). The comparison with R's stored results is as close as before (worst ATT difference 0.0063).
- What still fails: if the values of a cell lie more than about `1e11` apart, the solver can stop, and the fit raises "Quantile regression failed" as it did before #1384. When a tau times the number of near or far values in a cell is a whole number, several lines are almost equally good, and the ATT can depend on which one the solver picks. In one of my examples with 20 near and 20 far values it moved from 10.63 to 10.34 between `1e7` and `1e8`; before #1384 it moved in the same way.
- Run locally on Python 3.12: the `ChangesInChanges` tests, the R comparison, the guides and docs tests, and the `ChangesInChanges` part of the input contract. I did not run the rest of the test suite.

On 144 ordinary data sets the ATT moved by more than `2e-5` in 10, at most by 0.007, all of them with a binary covariate, where several regression lines can be equally good. Fits without covariates are unchanged.

## Security / privacy
- Confirm no secrets/PII in this PR: confirmed

## Changelog
- changelog.d/ fragment added (or N/A - no user-visible change): `changelog.d/20261230-cic-far-covariate-value.md`

Assisted by Claude Code
