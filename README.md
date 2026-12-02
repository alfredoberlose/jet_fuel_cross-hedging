# Cross-Hedging Jet Fuel: Measuring Basis Risk

Jet fuel has no liquid futures contract of its own. Anyone with jet fuel exposure — an airline,
a refiner, a physical trader — has to hedge with a related instrument and accept the risk that
the two prices do not move together. This study measures that residual risk, **basis risk**, for
the two standard proxies: Brent crude and New York Harbor heating oil.

Weekly data, January 2000 to September 2026, 1,386 weekly log returns.

## Headline results

| | **Brent** | **Heating oil** |
| --- | --- | --- |
| Correlation with jet fuel | 0.615 | **0.652** |
| Minimum-variance hedge ratio `h*` | 0.564 | 0.536 |
| Hedge effectiveness (ρ²) | 37.8% | **42.6%** |
| Variance reduction at `h = 1` | 15.1% | 10.6% |
| Out-of-sample variance reduction | 36.5% | **46.4%** |

![Jet fuel returns against each proxy, with the fitted minimum-variance hedge ratio](paper/figures/scatter_regression.png)

*The fitted line through each cloud **is** the hedge ratio: its slope is `h*`, and the spread of
the points around it is the basis risk that no choice of `h` can remove.*

**Heating oil is the better proxy, and product similarity is why.** It beats Brent on every
measure that uses an estimated ratio, and it keeps the advantage out of sample. That is the
opposite of what the contract locations would suggest: the heating oil series is quoted in New
York Harbor while the jet fuel series is quoted on the US Gulf Coast, so heating oil carries a
geographic basis that Brent does not. Two middle distillates still track each other better than
a middle distillate and a crude benchmark.

**The hedge ratio has to be estimated, not assumed.** `h*` is close to 0.55 for both instruments,
nowhere near one. A one-for-one hedge keeps only a small part of the benefit, and with heating oil
it is actively dangerous: the worst week becomes **−41.9%**, against **−30.5%** for the position
left completely unhedged, with excess kurtosis of 26.7. The instrument that performs best when
`h` is estimated is the most harmful when it is not.

**The ratio is stable enough to use.** The 52-week rolling estimate moves between 0.21 and 1.17,
but a hedge that re-estimates `h` every week on the trailing year delivers 46.4% variance
reduction against 46.6% for the full-sample ratio. Estimation error is not the binding
constraint. The basis is: more than half of the weekly variation of jet fuel survives the best
available hedge, and the residual is concentrated in the tail.

## Method

For a short hedge of one unit of jet fuel with `h` units of a proxy, the variance of the hedged
return is a parabola in `h`:

```
var(S − hF) = var(S) − 2h·ρ·σS·σF + h²·var(F)
```

Minimising gives the minimum-variance hedge ratio `h* = cov(S,F)/var(F) = ρ·σS/σF`, which is the
OLS slope of jet fuel returns on proxy returns. Substituting it back leaves `var(S)·(1 − ρ²)`, so
hedge effectiveness is exactly ρ².

Setting `h = 1` instead gives a variance reduction of `(σF/σS)·(2ρ − σF/σS)`, which turns
**negative** when `ρ < σF/(2σS)`. On this sample the thresholds are 0.545 for Brent and 0.609 for
heating oil, against observed correlations of 0.615 and 0.652 — both above, but by a thin margin.

![Variance of the hedged position as a function of the hedge ratio](paper/figures/variance_vs_hedge_ratio.png)

*Where you sit on this parabola is a decision. The naive `h = 1` is a point on it, not a neutral
default, and with heating oil it sits far enough from the minimum to give back three quarters of
the available benefit.*

## Stability of the ratio

The hedge ratio is not constant. The 52-week rolling estimate moves between 0.21 and 1.17 for
heating oil and between 0.22 and 0.83 for Brent, and the correlation with jet fuel is visibly
higher during the 2020 demand collapse than in 2008.

![52-week rolling minimum-variance hedge ratio](paper/figures/rolling_hedge_ratio.png)

That instability is real but not disabling. The out-of-sample test — ratio estimated on weeks
`t-52` to `t-1`, applied at `t` — gives 46.4% variance reduction against 46.6% for the
full-sample ratio, so a hedger re-estimating weekly would have captured essentially all of the
available benefit.

## Data

| Series | FRED code | Description |
| --- | --- | --- |
| Jet fuel | `WJFUELUSGULF` | US Gulf Coast kerosene-type jet fuel spot, weekly |
| Brent | `DCOILBRENTEU` | Brent crude spot price (Europe), daily |
| Heating oil | `DHOILNYH` | New York Harbor No. 2 heating oil spot, daily |

The two daily series are resampled to Friday (`W-FRI`, last observation of the week) **before**
being merged with the weekly jet fuel series. This matters: merging at native frequencies leaves
the daily series aligned with the weekly index only on coincidental dates, and `dropna()` then
silently discards most of the sample.

## What is in the notebook

| Section | Content |
| --- | --- |
| 1 | Loading the three series and aligning them to a weekly Friday index |
| 2 | Weekly log returns and descriptive statistics |
| 3 | 52-week rolling means, volatilities, correlations and hedge ratios |
| 4 | The extreme weeks, and what they show about geographic basis |
| 5 | Static hedge ratios, effectiveness and variance reduction |
| 6 | Variance of the hedged position as a function of `h` |
| 7 | Volatility, historical VaR and tail shape of each hedged position |
| 8 | The ten worst weeks for jet fuel, with the hedged return in each |
| 9 | Out-of-sample test: rolling `h` vs static `h*` vs naive `h = 1` |

## February 2000: basis risk in one row

| Week | Jet fuel | Brent | Heating oil |
| --- | --- | --- | --- |
| 2000-02-11 | −6.0% | +1.2% | **−64.5%** |

New York Harbor heating oil collapsed after the squeeze that followed an exceptionally cold
winter in the US Northeast, the episode that led to the creation of the Northeast Home Heating
Oil Reserve. Gulf Coast jet fuel barely moved. A regional supply shock at one delivery point left
the other untouched. The week is kept in the sample: it is a genuine market event, and removing
it would remove exactly the part of the distribution a hedge exists to protect against.

## Limitations

- **Spot prices, not futures.** A real hedge is implemented in futures and carries roll yield,
  margin and transaction costs that are ignored here, so the variance reductions above are an
  upper bound on what a hedging programme would achieve.
- **The delivery points do not match.** Gulf Coast jet fuel is hedged with a New York Harbor
  quotation, so the product basis and the geographic basis are mixed. The natural extension is to
  repeat the exercise with a Gulf Coast distillate quotation and separate the two effects.
- **Weekly data.** Daily rebalancing would face a different trade-off between basis risk and
  transaction costs.
- **OLS on log returns** assumes a linear relationship and stable second moments inside the
  estimation window. Section 9 is the test of that assumption, not a decoration on it.

## Repository

```
jet_fuel_cross_hedging.ipynb     the study
data/                            the three FRED series as CSV
excel/                           the aligned price panel
paper/                           write-up (LaTeX source and PDF)
```

## Running it

```
pip install pandas numpy matplotlib openpyxl
```

Download the three series from FRED using the codes above, save them in `data/` under their FRED
names, and run the notebook top to bottom.

## References

- Johnson, L. L. (1960). The Theory of Hedging and Speculation in Commodity Futures. *The Review of Economic Studies*, 27(3), 139–151.
- Ederington, L. H. (1979). The Hedging Performance of the New Futures Markets. *The Journal of Finance*, 34(1), 157–170.
- Adams, Z. and Gerner, M. (2012). Cross Hedging Jet-Fuel Price Exposure. *Energy Economics*, 34(5).
