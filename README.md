# Predicting LPGA Prize Winnings with Bayesian Regression

**Which on-course statistics actually drive a professional golfer's earnings?**
This project uses Bayesian linear regression to predict average prize money per round for LPGA players
from their season statistics. It compares models of different complexity using cross-validation and
tests the chosen model on players from a later season.

**Tools:** R · `rstanarm` (Stan) · `loo` · `bayesplot` · `tidyverse`

---

## Data

The data covers 100 LPGA players from the **2008 season** ([`data/LPGA.csv`](data/LPGA.csv)). Each player has seven performance statistics.

| Variable   | Description                          |
|------------|--------------------------------------|
| `rounds`   | Number of rounds played              |
| `avedist`  | Average drive distance (yards)       |
| `pctfrwy`  | % of fairways hit                    |
| `pctgrn`   | % of greens in regulation            |
| `aveputt`  | Average putts per round              |
| `avesand`  | Average sand shots per round         |
| `pctsndsv` | Sand save %                          |
| **`przrnd`** | **Average prize money per round (response)** |

## Approach

1. **Exploratory analysis.** Prize money is heavily right-skewed: a few top players earn most of it. The response was
   modelled on the **log scale**.

   ![Response before and after log transform](figures/response_log_transform.png)

2. **Feature preparation.** All predictors were standardized (centred and divided by one SD) so the coefficients can be compared directly.
3. **Candidate models.** All three were fitted with `stan_glm`:
   - **All predictors** with default weakly informative priors
   - **3 predictors** (the three most correlated with winnings: rounds, greens in regulation %, putts per round)
   - **3 predictors + Laplace prior** (location 0, scale 0.5), a Bayesian lasso-style prior that pulls coefficients toward zero
4. **Model comparison.** The models were compared on Bayesian R², LOO R² and **10-fold cross-validated ELPD**.
5. **Model checking.** This included posterior predictive checks, residual plots and a Q–Q plot.
6. **Out-of-time test.** The model predicted 2023 earnings for five players, adjusted for growth in tour purses.

## Results

| Model                         | Bayesian R² | LOO R² | 10-fold ELPD difference (SE) |
|-------------------------------|:-----------:|:------:|:----------------------------:|
| 3 predictors                  | 0.775       | 0.763  | 0.00 (—)                     |
| **3 predictors + Laplace prior** | **0.773** | **0.763** | **−0.22 (1.16)**          |
| All predictors                | 0.774       | 0.736  | −4.08 (1.49)                 |

The full model predicts new data **worse** than the three-predictor models (an ELPD difference of about 2.7 SE),
so the four extra statistics add complexity without improving predictions. The two three-predictor
models are statistically tied (the difference is well within one SE). The Laplace-prior version was chosen
because its shrinkage makes it more robust.

**Selected model:** log(prize per round) on standardized predictors

| Predictor (1 SD increase)   | Coefficient (95% interval) | Effect on prize money per round |
|-----------------------------|:--------------------------:|:-------------------------------:|
| Rounds played               | +0.513 (0.40, 0.63)        | **≈ +67%**                      |
| Greens in regulation %      | +0.320 (0.21, 0.43)        | **≈ +38%**                      |
| Average putts per round     | −0.247 (−0.34, −0.15)      | **≈ −22%**                      |

Each effect assumes the other two predictors are held fixed. All three 95% intervals exclude zero.

Simulated data from the fitted model matches the shape of the observed log-winnings closely:

![Posterior predictive check](figures/posterior_predictive_check.png)

The residuals show no clear pattern against the fitted values and are close to normal:

![Residual diagnostics](figures/residual_diagnostics.png)

### 2023 out-of-time check

![Predicted vs actual 2023 prize money per round](figures/predictions_2023.png)

All three models over-predict 2023 earnings for every player tested. They do separate the high earners from the low earners,
but the two lowest earners are predicted in the wrong order.

### Key takeaways
- **Getting on the green in regulation and putting well matter most for earnings.** Driving distance, fairway accuracy and sand play
  add little once these are known.
- **A simpler model with a sensible prior did as well as the full model**, and better on cross-validation.
- **The 2008 model over-predicts 2023 earnings**, even after adjusting for inflation in tour purses, although it still separates high earners from low earners.
  Tour economics have changed, so the model needs retraining on recent data before it can be used for current players.

## Limitations

- **Rounds played is partly a consequence of winning.** Players who earn money keep their tour status and get into more events.
  Its coefficient shows an association and should not be read as "play more to earn more".
- The data covers a single season, so the model shows a relationship at one point in time rather than over a career.
- The 2023 check uses only five players.

## Repository structure

```
├── data/
│   └── LPGA.csv                         # 2008 LPGA player statistics
├── analysis/
│   └── lpga_bayesian_regression.Rmd     # full, reproducible analysis
├── figures/                             # plots used in this README
└── README.md
```

## How to run

```r
install.packages(c("tidyverse", "rstanarm", "bayesplot", "loo", "GGally", "gridExtra", "rmarkdown"))
rmarkdown::render("analysis/lpga_bayesian_regression.Rmd")
```

Rendering writes an HTML report next to the Rmd and refreshes the plots in `figures/`. It takes a few minutes
because the 10-fold cross-validation refits each model ten times. R Markdown needs Pandoc, which comes with RStudio.
The numbers above come from R 4.5.2. K-fold ELPD values can vary a little between package versions.

## Authors

**Dharani Reddyvari** and **Cailey Biesecker**: case study for a graduate course in regression models and applications, Fall 2024.

## References

- Gelman, A., Hill, J., & Vehtari, A. (2021). *Regression and Other Stories*. Cambridge University Press.
- Goodrich, B., Gabry, J., Ali, I., & Brilleman, S. *rstanarm: Bayesian applied regression modeling via Stan.* https://mc-stan.org/rstanarm
