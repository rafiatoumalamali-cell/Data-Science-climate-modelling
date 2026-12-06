# Video walkthrough outline (target 6:30-7:30; hard limits 5:00-8:00)

Record with your own voice, screen only. Do not read code line by line. Use these as talking points, not a script: say them in your own words. Have the notebook already run, with the outputs visible, and scroll rather than run cells on camera.

## 1. Motivation and hypothesis (about 1:30)
- Show: Part A markdown.
- Say: Ghana's maize is grown in the north and trucked south, so the rain that matters for an Accra price may fall 600 km away. The question: does northern weather predict southern prices better than local weather?
- Say what you expected: long northern dry spell, less grain, higher southern prices, especially in the June-August lean season.
- Mention your three falsification tests (F1-F3), written before you saw the test results.

## 2. Data, custom feature and one real quirk (about 1:45)
- Show: the coverage heatmap, then the feature table (`last_dry_spell`, `r90_z`...). Explain the dry-spell feature in one sentence and why it uses only the *last completed season*.
- Mention the leakage test (12 point-months identical after deleting all future weather).
- **The quirk to show on screen** (pick one and explain how you handled it):
  - Accra and Tema have *identical* rainfall on 100% of days (same NASA POWER grid cell), so "local weather" for the two is one data point counted twice; or
  - the three-panel chart: prices flagged "aggregate" from 2020, and the share of unchanged month-to-month prices rising after 2013. Say you kept the data because you cannot tell stale from real, and checked its effect in the error analysis.

## 3. Modelling and findings (about 2:15)
- Why linear regression (continuous target, interpretable, low variance with about 650 training rows; ISLP Ch. 3) and why KNN as the flexible comparison (ISLP 2.2.3 / 3.5).
- Show the results table and the KNN validation curve. Explain the bias-variance trade-off in your own words: small k chases noise, the data prefer smooth fits.
- Baseline already contains market, month and past price trend, so weather must beat the calendar.
- Result: production-zone weather RMSE 0.1736 vs baseline 0.1776, but the bootstrap interval includes 0. Local weather is significantly *worse*. Verdict: hypothesis weakened, a valid null result.

## 4. Limitations, failure case and ethics (about 1:15)
- **Concrete failure to show:** the Accra vs Tema chart (late 2021). Two markets 20 km apart in the same weather cell move in opposite directions (Tema 600 to 250 GHS, Accra flat near 320). Weather cannot explain that: it is a reporting issue. Alternatively show Koforidua stuck at exactly 300 GHS.
- Systematic under-prediction in 2021-2023 (cedi depreciation, food inflation); worst RMSE in 2021.
- Spatial bias: urban wholesale markets only, grid cells not points, three-point production zone, Bolga less maize-relevant.
- Ethics: a decision-maker could be falsely reassured because the model misses spikes, or mistake a weak coefficient for an early-warning signal; errors are biggest where data are worst.

## Before you upload
- Check the length on the recording (5:00-8:00). Upload to Google Drive, set sharing to "Anyone with the link: Viewer", and open the link in an incognito window to confirm it plays without a login.
