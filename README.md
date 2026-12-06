# CS461 Assignment 1: Whose weather sets the price?

Northern-belt dry spells vs. southern maize prices in Ghana (WFP market prices + NASA POWER weather via PyClimExtract).

## Files
| File | What it is |
|---|---|
| `climate_maize_prices.ipynb` | Main notebook (Parts A-D and summary). Saved with outputs; runs top to bottom. |
| `data/wfp_food_prices_gha.csv` | Raw WFP Ghana food prices (HDX), Jan 2006 - Jul 2023. Real, unmodified. |
| `data/wfp_markets_gha.csv` | WFP market list with coordinates. |
| `data/daily_weather_cache.csv` | Cached raw NASA POWER daily weather for 9 points, 1996-01-01 to 2023-07-31 (90,666 rows). |
| `fetch_weather.py` | Script that produced the weather cache with PyClimExtract. Only needed if the cache is deleted. |

## Run it
```
pip install pandas numpy matplotlib scikit-learn notebook    # matplotlib >= 3.9
jupyter notebook climate_maize_prices.ipynb                   # then Run All
```
No internet is needed: everything reads from `data/`. The notebook is deterministic (fixed random seed).

## Sources
- World Food Programme, *Ghana food prices*, via the Humanitarian Data Exchange (data.humdata.org).
- NASA POWER daily weather, accessed with PyClimExtract (Dr. Joseph Otoo).
