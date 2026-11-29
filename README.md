This project analyses a medical insurance dataset (2,772 raw rows, cleaned to 1,337) to understand what drives charges, predict them, and group clients. It is built in R Markdown across five milestones:

Data cleaning and EDA: sentinel and duplicate removal, validity checks, correlation analysis.
Regression and classification: linear, ridge (hand-built and glmnet), polynomial features, and logistic regression (AUC 0.969).
Clustering: k-means chosen with elbow and silhouette methods.
Text mining: generated intake notes, cleaning, stemming, word clouds, and regex feature extraction.
Ensembles: bagging and gradient boosting, with boosting as the final model (RMSE 4,137.7, R² 0.886).

Key finding: smoking status is the dominant cost driver, and the bmi × smoker interaction explains why non-linear models beat the linear baseline.

Tools: R, ggplot2, glmnet, recipes, randomForest, gbm, pROC, cluster, SnowballC, wordcloud.
