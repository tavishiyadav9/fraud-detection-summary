# Financial fraud detection: project summary

Machine learning models that flag fraudulent mobile payments, built by a team of four in early 2024. One new feature raised the share of fraud caught from 89% to 98%.

This page explains the project and its results. The code isn't included.

## Results

| Model | Precision | Recall | F1 score |
| --- | --- | --- | --- |
| Decision tree | 0.90 | 0.89 | 0.89 |
| XGBoost, tuned with random search | 0.95 | 0.88 | 0.91 |
| **Decision tree with the new feature** | **1.00** | **0.98** | **0.99** |

Recall is the share of fraud that the model catches. Precision is the share of its alarms that are right.

With the new feature, the model caught 1,177 of 1,201 frauds in a test set of about 954,000 payments, with no false alarms.

## The data

We used [PaySim](https://www.kaggle.com/datasets/ealaxi/paysim1), a public dataset of **simulated** mobile money payments, modeled on real records from a service in an African country.

- 6,362,620 payments, of which 8,213 (0.13%) are fraud.
- All of the fraud is in two of the five payment types: transfers and cash withdrawals.

## How it works

1. **Explore.** We compared fraudulent and normal payments by type, amount, time and account balance.
2. **Find a signal.** Fraud mostly happens when the amount equals the sender's whole balance, so the payment empties the account. We turned that into a new yes or no feature. By itself it picks out 8,034 of the 8,213 frauds and no normal payments.
3. **Train.** We trained a decision tree and an XGBoost model on the original columns, then a small decision tree with the new feature added. 15% of the payments were kept aside for testing.
4. **Compare.** We looked at precision, recall, F1 score and the count of missed frauds and false alarms.

## Design choices

- **Recall first.** The goal was to catch as much fraud as possible while keeping false alarms low.
- **Accuracy is not the headline.** Only 0.13% of the payments are fraud, so a model that flags nothing would still be more than 99.8% accurate.
- **A better feature beat a bigger model.** XGBoost gave fewer false alarms than the first decision tree but caught no more fraud. The new feature made the difference.
- **No gain from anomaly scores.** We also added a score from an Isolation Forest, which looks for unusual payments. The results stayed the same.

## Known limits

- The data is simulated. Its fraudsters are programmed to empty accounts, which is the pattern that the new feature picks up. Real fraud is more varied, so expect lower numbers on real payments.
- The models were tested on one dataset only.

## Tools

Python, Pandas, scikit-learn, XGBoost, seaborn, Matplotlib

## Data credit

E. A. Lopez-Rojas, A. Elmir and S. Axelsson, "PaySim: A financial mobile money simulator for fraud detection", European Modeling and Simulation Symposium, 2016.

## AI acknowledgement

Written by Tavishi Yadav with AI assistance from Claude (Anthropic).
