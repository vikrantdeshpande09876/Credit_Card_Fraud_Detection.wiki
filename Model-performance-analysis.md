## First a brief overview of the data and feature-engineering

This anonymized credit-card transactions dataset is available [here](https://github.com/CapitalOneRecruiting/DS).

The unbalanced dataset is comprised of artificial customer transactions with a few outlier cases where fraud was detected. There's only ~1.6% fraudulent cases.

Our primary goal is to successfully predict whether a transaction is Fraudulent or not, and avoid Type-II errors as much as possible as in most sensitive classification problems: we'll try not to point accusatory-fingers at genuine-transactions 🙂. Overall, a subtle line needs to be drawn to discriminate between these 2 types of transactions.

The secondary goal is to identify interesting anomalies in the transactions like multi-swipes, reversal of suspicious transactions, etc. by performing exploratory-data-analysis.

Most numerical-fields seem to follow Power-law distributions rather than Gaussian distributions.

We'll engineer some time-dependent categorical features by parsing the datetime fields, exclude the fields which have just one categorical value (makes no sense keeping these around 🙁), and also create a new feature to indicate if credit-card-CVV is wrongly entered.

Baseline classifiers chosen are Logistic Regression, Decision Tree, and Isolation Forest.

Performance is kinda poor on these Baseline classifiers: precision, and recall vary greatly across the models. Logistic Regression just predicts the majority class (ie- transaction is OK).

## Important points to remember for a Machine Learning enthusiast:

1. This is a highly imbalanced dataset. We could use `SMOTE`, `upsampling`, `downsampling`, or `class-weights`. A few articles and blogs all concured that tweaking `class-weights` is the most effective route. Additionally, I felt `upsampling` might lead to false-feeding data to our model, and `downsampling` might lead to loss of informative signals.

2. `Precision`-`Recall` curves are more appropriate for imbalanced classes than an `AUC`-`ROC` curve. This is mainly because the `False-Positive Rate` in `AUC`-`ROC` doesn't reflect things well when `False-Positives` are low.
