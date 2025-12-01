# PM2.5 Classification Project

This project explores classification of PM2.5 pollution levels in Beijing (2010–2014) using machine learning techniques. The dataset, gathered from the **UCI Machine Learning Repository** (Chen, 2015), includes hourly PM2.5 measurements with other meteorological and temporal features.

[Data Website](https://archive.ics.uci.edu/dataset/381/beijing+pm2+5+data)

Three supervised classification models were developed and evaluated: **Random Forest**, **XGBoost Classifier** and **AdaBoost Classifier**.

PM2.5 values were converted into Air Quality Index (AQI) categories based on the Chinese AQI standards. During analysis, a significant class imbalance was identified, so each model was trained twice frist on **imbalanced dataset**, followed with **pruned** subset.

Semen Boianivskyi

SID: **13953805**
