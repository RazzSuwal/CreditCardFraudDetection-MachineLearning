# CreditCardFraudDetection-MachineLearning

## Dataset

This project uses the Credit Card Fraud Detection dataset from Kaggle.

The dataset is not included in this repository because of GitHub's file size limitations.

**Download the dataset:**

[Credit Card Fraud Detection Dataset – Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

**IEEE-CIS Fraud Detection (real e-commerce transactions from Vesta)**
 
[IEEE-CIS Fraud Detection – Kaggle competition](https://www.kaggle.com/c/ieee-fraud-detection)
1. Sign in to Kaggle and open the competition page.
2. Open the **Rules** tab and click **I Understand and Accept** (Kaggle only lets you download after this).
3. Open the **Data** tab and download `train_transaction.csv` (about 650 MB). You don't need the other files.
4. Create the folder `sample_data/ieee-fraud/` and put the file there.

After downloading, extract `creditcard.csv` and place it in the following directory:

```text
CreditCardDetection/
├── sample_data/
│   └── creditcard.csv
│   └── ieee-fraud/
│       └── train_transaction.csv
├── notebooks/
├── README.md
└── .gitignore
```

Make sure the dataset is available locally before running the notebooks.
