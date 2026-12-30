Title: ChangesInChanges: one far covariate value no longer hides the others
Repository: igerber/diff-diff, into main
Branch: fix/cic-extreme-covariate

---

## Linked issue
- Part of #1066. This corrects two mistakes that I introduced in #1384.

The automated review on #1384 pointed out two wrong-result cases, and I missed them before the merge. I reproduced both on main.

1. **One covariate value far from the others.** #1384 divided each covariate by its largest deviation. If one value is about `1e9` times larger than the rest, the rest shrink below the solver's tolerance of `1e-7`. The quantile regressions then ignore the covariate, and no warning says so. (In the example below, `cic` warns that outcomes lie outside the support, but it does so in all three versions; `qdid` gives no warning.)
2. **Large predictions.** #1384 treated predicted quantiles within `1e-12` of each other, relative to their terms, as equal. For predictions of about `1e10` or more, that also covers real differences.

What changes:

- The unit of a covariate is now its typical deviation (the median of the deviations that are not zero), so a few far values do not affect it.
- Each quantile regression is corrected to pass exactly through the observations that the solver puts on its line. The solver alone misses them by up to about `1e-12`; after the correction it is about `2e-16`.
- That makes a smaller tolerance possible: `2e-15` instead of `1e-12`.

ATT on 40 observations per cell, with one control value of the covariate moved far away:

| far value | `cic` before #1384 | `cic` main | `cic` this PR | `qdid` before #1384 | `qdid` main | `qdid` this PR |
|---|---|---|---|---|---|---|
| `1e6` | 6.18 | 6.18 | 6.18 | 4.81 | 4.87 | 4.87 |
| `1e9` | 6.18 | 6.33 | 6.18 | 4.81 | 5.09 | 4.87 |
| `1e12` | 6.18 | 6.53 | 6.18 | 4.81 | 6.36 | 4.87 |

(The small `qdid` difference to the first column is the intended effect of #1384 on ties.)

## Methodology references (required if estimator / math changes)
- Method name(s): `ChangesInChanges`, `method="cic"` and `"qdid"`, with covariates
- Paper / source link(s): no change to the method (Athey & Imbens 2006; the covariate version follows `qte` 1.3.1)
- Any intentional deviations from the source (and why): none new. The note on ties in REGISTRY.md has the new tolerance and unit, and the reason for both.

## Validation
- Tests added/updated: a far covariate value in either control cell, predictions of about `1e10`, and quantile regressions that pass through their observations. All seven cases fail on main and pass here. The invariance tests of #1384 pass unchanged.
- Backtest / simulation / notebook evidence (if applicable): I compared the conditional ranks with exact rational arithmetic, on samples of 37 with one far covariate value (`1e6` to `1e14`) or a high level. With one far value, main had up to 109 of 111 ranks wrong. Here, the remaining differences are one step of the quantile grid, where two regression lines are equally good, and at `1e14` one fit in three still stops with an error. When a third of the covariate values are `1e6` to `1e11`, up to 50 of 111 ranks still differ, by at most 0.07 (main: up to 57 of 111 at `1e9`, and an error at `1e11`). The comparison with R's stored results is as close as before (worst ATT difference 0.0063).
- Run locally on Python 3.12: the `ChangesInChanges` tests, the R comparison, the guides and docs tests, and the `ChangesInChanges` part of the input contract. I did not run the rest of the test suite.

On 144 ordinary data sets the ATT moved by more than `2e-5` in 10, at most by 0.007, all of them with a binary covariate, where several regression lines can be equally good. Fits without covariates are unchanged.

## Security / privacy
- Confirm no secrets/PII in this PR: confirmed

## Changelog
- changelog.d/ fragment added (or N/A - no user-visible change): `changelog.d/20261230-cic-far-covariate-value.md`

Assisted by Claude Code
