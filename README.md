The objective is to compare several classifiers, including Logistic,
K-Nearest Neighbor, Decision Tree, and Support Vector Machine against a
Dummy classifier. The data set comes from telemarketing campaigns of a
bank marketing its financial products. This assignment follows a lite
CRISP-DM process.\
The client is a bank that wishes to predict whether a customer will
purchase a financial product given their demographics and advertising
campaign involvement.\
\
**Feature Engineering:**\
1) One hot encoder is used for object variables\
2) Standard scaler is used for numerical features\
\
**Output:**\
Model Accuracy Fit Time (seconds)\
0 Logistic Regression 0.884724 0.210764\
1 K-Nearest Neighbors 0.878815 0.083921\
2 Decision Tree 0.863596 0.867838\
3 Support Vector Machine 0.884886 59.887430\
\[ \]\
\
Improving the model:\
There are many ways to further explore the models presented above.
Amongst these options are:

+-----------------------------------------------------------------+---+
|   --                                                            |   |
|   --                                                            |   |
|                                                                 |   |
| -   Exploring further parameters for the top two models         |   |
|     (logistic regression and decision trees)                    |   |
|                                                                 |   |
| -   Explore ways to address the class imbalance                 |   |
|                                                                 |   |
| -   Incorporate new features from the full dataset to include   |   |
|     macroeconomic, months, days and other features as           |   |
|     predictors.                                                 |   |
|                                                                 |   |
| -   Explore ways to fill/replace or eliminate the unknown in    |   |
|     each feature.                                               |   |
+-----------------------------------------------------------------+---+
