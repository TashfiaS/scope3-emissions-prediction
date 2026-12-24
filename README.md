# Scope 3 Emissions Prediction

Estimating company Scope 3 emissions (log10 scale) from company data covering 1,548 training companies in 49 countries and regions.

## Business context

Scope 3 emissions come from a company’s value chain and are often the hardest to measure, with many companies not reporting them. Reasonable estimates help investors, lenders and sustainability teams compare companies, spot high-emission exposure and decide where to collect better data first. These estimates support screening and do not replace measured emissions.

## Approach
- Log transformation and industry-level emissions intensity analysis
- k-NN and CART, validated with splits grouped by company to prevent leakage
- Weighted ensemble of the two models

## Results
| Model | Cross-validation MAE | Validation MAE |
|---|---|---|
| k-NN | 0.334 | 0.329 |
| CART | 0.369 | 0.381 |
| Ensemble (70% k-NN, 30% CART) | 0.326 | 0.326 |

## Run it

The data is not included. Put `Scope3Training.csv` and `Scope3Test.csv` next to the notebook, then:

```bash
pip install jupyter pandas numpy scipy scikit-learn matplotlib seaborn
jupyter notebook scope3-emissions-prediction.ipynb
```
