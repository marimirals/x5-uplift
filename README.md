# X5 RetailHero: Uplift Modeling

Who should receive a promo message? A response model picks customers who would buy anyway. An uplift model looks for customers who buy **because of** the message.

Data: [X5 RetailHero](https://ods.ai/competitions/x5-retailhero-uplift-modeling) (2019) — 400k customers of a grocery retailer, 45.8M purchase records over 4 months, and a randomized experiment (200k customers, 50/50 treatment/control).

## Results

| Model | Qini AUC [95% CI, bootstrap] | Uplift in top 30%, pp |
|---|---|---|
| Random targeting | −0.0023 | 2.85 |
| Response model (CatBoost) | −0.0044 [−0.0089; 0.0005] | 1.26 |
| Rule: "used promo points" | 0.0031 | 4.46 |
| **S-learner (CatBoost)** | **0.0158** [0.0110; 0.0218] | **6.21** |
| T-learner (CatBoost) | 0.0133 [0.0086; 0.0187] | 6.16 |
| Class transformation (CatBoost) | 0.0137 [0.0090; 0.0195] | 5.76 |

- **The response model is no better than random**: it targets customers who would buy anyway.
- **Uplift models find the customers who react.** In the top 10% by predicted uplift the actual effect is 12.6 pp — almost 4× the average 3.3 pp.
- **Targeting 10% of customers captures 38% of the total effect** (383 extra purchases vs 58 for random targeting on the 60k validation set); 20% of customers capture 54%.
- The strongest driver of the effect is **past use of promotional (express) points**: customers who responded to earlier promotions respond again.
- Differences between the three uplift models are not statistically significant; the S-learner was chosen as the simplest.

## Approach

1. **[EDA](notebooks/01_eda.ipynb)** — data quality (age entry errors, unknown gender), randomization check (sample ratio mismatch test, standardized mean differences < 0.025), average treatment effect.
2. **[Features](notebooks/02_features.ipynb)** — 34 customer features built with SQL in DuckDB over 45.8M rows: RFM, 7/30-day dynamics, purchase intervals (`LAG`), favorite store share (`ROW_NUMBER`), loyalty points, product mix. Purchase rows are per item, so receipt-level fields are aggregated after collapsing rows to receipts.
3. **[Uplift models](notebooks/03_uplift.ipynb)** — S-learner, T-learner and class transformation on CatBoost, compared by Qini AUC and uplift@30% with bootstrap confidence intervals; uplift by decile; surrogate model to explain which features drive the predicted uplift.

## Tech stack

Python, pandas, NumPy, DuckDB (SQL, Parquet), CatBoost, scikit-learn, scikit-uplift, SciPy, matplotlib, Google Colab.

## How to run

The notebooks run in Google Colab, in order. Data is downloaded from the [Hugging Face mirror](https://huggingface.co/datasets/dllllb/retailhero-uplift) and cached on Google Drive (`MyDrive/x5-uplift-data`); the purchases file is converted to Parquet once (~5 minutes).

Locally:

```bash
pip install -r requirements.txt
jupyter notebook
```
