# Danish-inflation-salience
Inflation salience and household intentions in Denmark
# Inflation salience and household intentions in Denmark

Do Danish households react more to food and energy prices, which they see every day, than to other inflation? This is a pilot with public monthly data, January 2005 to December 2025, for a PhD proposal in household finance.

**Result.** The data do not support salience as a driver of household plans. Plans for major purchases fell more with core inflation than with food and energy inflation. Saving intentions did not rise with inflation: they fell to their lowest level of the whole period in October 2022. Almost all the evidence comes from the 2021–2023 surge, so these are correlations, not causal effects.

📄 **[Read the 3-page note](report/report.pdf)**

![Inflation by source and household plans](figures/series.png)

## Main numbers

Change in the survey balance for one percentage point of total inflation, by source (Newey–West standard errors in parentheses):

| Outcome | Food and energy | Core | *p*, equal effects |
|---|---:|---:|---:|
| Saving intentions | 0.15 (0.55) | −1.68 (1.05) | 0.198 |
| Major purchase intentions | −0.44 (0.33) | −2.25 (0.39) | 0.001 |
| Perceived past inflation | 5.15 (1.96) | 13.68 (2.90) | 0.048 |

![Estimates in five specifications](figures/coefficients.png)

## Data

Everything comes from Eurostat and is saved in `data/`:

| Eurostat table | Content |
|---|---|
| `ei_bsco_m` | EU consumer survey, Denmark: saving, major purchases, unemployment, perceived prices |
| `prc_hicp_manr` | Annual inflation: total, food, energy, core |
| `prc_hicp_inw` | Basket weights |

The price series ends in December 2025 because Eurostat then moved to a new classification.

## Run it

```bash
pip install -r requirements.txt
python analysis.py             # uses the saved data, a few seconds
python analysis.py --refresh   # downloads the data from Eurostat again
pytest -q
```

To rebuild the note: `python report/build.py`, then compile `report/report.tex`.

## Limitations

- National averages hide differences between households.
- One inflation episode carries most of the result, and it coincided with the war in Ukraine and rising interest rates.
- Survey intentions are not behaviour.

## Changes since the first version

The first version showed results from **simulated** data. This version uses only published data, and the main conclusions changed: salience is not supported, and saving intentions fall with inflation instead of rising.

## Use of AI tools

AI tools were used for coding, for checking the analysis and for drafting and editing the text.
