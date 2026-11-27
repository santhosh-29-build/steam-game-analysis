1. Regression models we can include

A. Linear-based regression
Model	What could we predict in our Steam project?
Linear Regression	Player playtime based on user/game features
Ridge Regression	Player playtime while controlling excessive feature weights
Lasso Regression	Playtime while identifying less useful features
Elastic Net Regression	Playtime using a combination of L1 and L2 regularization

B. Tree-based regression
Model	What could we predict?
Decision Tree Regressor	Playtime based on learned decision rules
Random Forest Regressor	Playtime using multiple decision trees
Extra Trees Regressor	Playtime using randomized trees

C. Boosting regression
Model	What could we predict?
Gradient Boosting Regressor	Player playtime by progressively correcting errors
AdaBoost Regressor	Playtime using a sequence of improving weak regressors
XGBoost Regressor	Playtime using optimized gradient boosting
LightGBM Regressor	Playtime using efficient boosting
CatBoost Regressor	Playtime using boosting with categorical features
HistGradientBoosting Regressor	Playtime using histogram-based boosting

D. Distance and kernel-based regression
Model	What could we predict?
K-Nearest Neighbors Regressor (KNN)	Playtime based on similar user/game records
Support Vector Regression (SVR)	Playtime by learning a fitted function with a margin-based approach
Kernel Ridge Regression	Playtime using kernel-based nonlinear relationships