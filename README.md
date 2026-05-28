# SPY Options Implied Volatility Smile

This repository contains a Math 5010 project analyzing SPY option implied volatility across strikes and maturities. The workflow collects option-chain data, cleans call and put quotes, computes Black-Scholes implied volatility, and visualizes volatility smiles by expiration date.

## Repository Structure

- `notebooks/Math5010ProjectPartB.ipynb`: Data collection and cleaning notebook for SPY option chains.
- `notebooks/Math5010ProjectPartC.ipynb`: Implied volatility calculation notebook using the Black-Scholes framework.
- `notebooks/Math5010ProjectPartD.ipynb`: Visualization notebook for volatility smiles across maturities.
- `data/spy_options_cleaned_PartB.csv`: Cleaned SPY options dataset from Part B.
- `data/spy_iv_results.csv`: SPY options dataset with computed implied volatility values.
- `figures/volatility_smile_calls.png`: Call-option implied volatility smile plot.
- `figures/volatility_smile_puts.png`: Put-option implied volatility smile plot.
- `docs/GR5010-Proposal.pdf`: Original project proposal.
- `docs/project.md`: Short project summary.
- `final-report/Math5010_SPY_Options_Report.pdf`: Final written report in PDF format.
- `final-report/Math5010_SPY_Options_Report.docx`: Editable Word version of the final written report.
- `reports/slides/Math5010_SPY_Options_IV_Smile.pptx`: Final presentation slides.

## Final Report

[Math5010_SPY_Options_Report.pdf](final-report/Math5010_SPY_Options_Report.pdf)

## Project Overview

The project studies the volatility smile in SPY options by comparing implied volatility across moneyness levels and expiration dates. Part B builds the option dataset from SPY option chains, calculates mid prices, time to expiration, moneyness, and bid-ask spread ratios, and exports a cleaned dataset.

Part C applies a Black-Scholes implied volatility solver to the cleaned option quotes. The resulting dataset contains implied volatility estimates for both calls and puts across multiple strikes and maturities.

Part D visualizes the implied volatility surface through separate call and put smile plots. The plots show how implied volatility varies with moneyness and how the smile shape changes across expirations.

## Figures

![Call volatility smile](figures/volatility_smile_calls.png)

![Put volatility smile](figures/volatility_smile_puts.png)

## Reproducibility Notes

Install the Python dependencies with:

```bash
pip install -r requirements.txt
```

The notebooks were originally developed in a notebook environment. To rerun the full workflow locally, run the notebooks in order:

1. `notebooks/Math5010ProjectPartB.ipynb`
2. `notebooks/Math5010ProjectPartC.ipynb`
3. `notebooks/Math5010ProjectPartD.ipynb`

Some file paths inside the notebooks may need to be adjusted depending on whether they are run locally, in Jupyter, or in Google Colab.
