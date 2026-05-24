# SPY Options Implied Volatility Smile

This Math 5010 project investigates volatility smiles in SPY options. The analysis starts from option-chain data, cleans quotes for calls and puts, calculates moneyness and time to expiration, estimates implied volatility using the Black-Scholes model, and compares smile patterns across maturities.

## Workflow

- Part B collects and cleans SPY option data, producing `data/spy_options_cleaned_PartB.csv`.
- Part C estimates implied volatility for the cleaned option quotes, producing `data/spy_iv_results.csv`.
- Part D plots implied volatility against moneyness for calls and puts across selected expiration dates.

## Main Outputs

- Cleaned option-chain data.
- Implied volatility estimates for SPY calls and puts.
- Volatility smile visualizations by maturity.
- Final written report and presentation slides.

## Interpretation

The call and put plots show a clear relationship between moneyness and implied volatility. Out-of-the-money and in-the-money contracts often carry different implied volatility levels, and the smile shape varies across expiration dates. This supports the broader observation that market-implied volatility is not constant across strikes or maturities, even though the basic Black-Scholes model assumes a constant volatility input.
