Overview:

This project applies machine learning for predicting equipment failures in solar PV manufacturing. Using production activity logs, time-series feature engineering and evaluation of multiple ML models, this system can provide early alerts before machine breakdowns occur. XGBoost outperformed Logistic Regression and Random Forest, achieving 89% accuracy and 0.92 recall for failure class.

Tech Stack:

Python (Pandas, Numpy, Scikit-Learn, XGBoost)
Jupyter Notebook
Matplotlib / Plotly
Predictive Maintenance / Time Series ML

Dataset:

Shop-floor machine log dataset taken from solar PV production environment (operational cycle timestamps, shift data, operator interventions, equipment route mapping).

Feature Engineering Performed:

Time Delta extraction between cycle timestamps
Rolling Window Statistics (mean + std)
Lag based features (1-cycle and 2-cycle)
Operator interaction density features
One-hot encoding for process routes & shifts
