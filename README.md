# BIST Risk Lab

Educational portfolio risk prototype for YBS437, Section 1 Team 7, Milestone 4.

- [Working prototype](https://dr8ek51.github.io/bist-risk-lab/) — no sign-in or API key.
- [Open the executed notebook in Colab](https://colab.research.google.com/github/Dr8ek51/bist-risk-lab/blob/main/BIST_Milestone4_Executed.ipynb) — saved output is included.
- [Download notebook](BIST_Milestone4_Executed.ipynb).

## Try one complete scenario

Open **Portfolio Studio**, keep the example TRY 100,000 holdings, use Medium horizon, set all five answers to 3, select 3 February 2026, then **Generate scenario**. Inspect Balanced allocation, risk, turnover and fee, then export the JSON result. The model performs inference in your browser. Inputs are not uploaded.

## Reproduce

Open the notebook in Colab. To rerun, connect a standard CPU runtime and run all cells. Google may require your own account to execute a runtime; the public saved notebook and prototype do not require project access. No paid API key, Drive mount or dataset upload is needed. Raw source JSON is embedded with SHA256 checks. The notebook installs scikit-learn 1.8.0 only if necessary.

## Preliminary result

Validation MAE: F1 9.2392 pp; F2 8.0517 pp; M3 Random Forest 9.6996 pp; selected M4 Ridge 7.5788 pp. Improvement versus F2 is 5.87%; the predeclared 10% gate has not been met. Validation was used for selection, so results are development estimates. Final-test data remains unevaluated.

## Scope and limitations

Historical sample of ten BIST shares; no live prices, trades, personalised investment advice or guaranteed returns. Portfolio policies omit taxes, inflation, spreads and market impact. Three risk profiles are educational constraints, not a validated suitability assessment. The background is AI-generated visual artwork; chart prices and evaluations use the frozen dataset.

## Local use

Download `index.html` and the notebook to the same folder. The page embeds its assets, data and trained numeric model. A static HTTP server can also serve this folder. GitHub Pages serves the root of `main`; `.nojekyll` disables Jekyll processing.

## Provenance

ChatGPT/Codex assisted with implementation, evaluation, interface and documentation at Fatih's request. The submitted report distinguishes assigned review responsibilities from confirmed human work.
