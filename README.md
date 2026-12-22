# Customer Churn Prediction

Winning a new customer usually costs more than keeping one. So I wanted to answer a simple question: **can we tell who is about to leave before they do?**

This project uses a Random Forest model to flag telecom customers who are likely to cancel.

## What I wanted to do
- Clean up real-looking customer data and get it ready for a model
- Train the model with different settings
- Keep track of every version with Git tags, so I can go back to any of them

## The data
I used IBM’s sample Telco Customer Churn dataset (`data/churn.csv`). It has 7,043 customers, with details like their services, contract type, monthly charges and whether they left.

## Try it yourself
```bash
pip install -r requirements.txt
python train.py --version v3.0 --n_estimators 200 --max_depth 8 --class_weight balanced
```

## How the versions did

| Version | What changed | Accuracy | Recall | F1 |
|---------|--------------|----------|--------|----|
| v1.0 | 50 shallow trees | 79.1% | 38.8% | 0.497 |
| v2.0 | 200 full-depth trees | 78.1% | 48.1% | 0.538 |
| v3.0 | 200 trees, depth 8, balanced classes | 75.4% | 79.4% | 0.632 |

## What I learned
The most accurate model wasn’t the most useful one. v1.0 had the highest accuracy but missed most of the people who left. v3.0 gets a few more predictions wrong overall, but it catches about 79 out of every 100 churners, so I picked it.

## What I’d try next
- Test other algorithms such as XGBoost
- Use cross-validation to check the results hold up
- Find which factors push customers to leave
