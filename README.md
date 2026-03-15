The raw dataset (wdbc.data) was downloaded from https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic and imported using the readr package (read_csv). Because the original file lacked headers, 
variable names were assigned manually from the accompanying documentation file (wdbc.names). Exploratory data preparation and inspection were conducted using the R programming language (RStudio). The aim was
to inspect the structure, quality, and readiness of the Wisconsin Diagnostic Breast Cancer (WDBC) dataset. The dataset contains 569 observations and 31 variables, consisting of one categorical outcome variable 
(diagnosis) and thirty numeric predictors derived from image-based measurements of breast cell nuclei. The first column, which represented an identification number, was removed since it had no predictive relevance. 
The diagnosis variable (Benign = B, Malignant = M) was converted into a factor variable, and its levels were ordered appropriately to support classification modeling.

DATA EXPLORATION
The exploratory analysis of the dataset was conducted in Python using the pandas and NumPy packages for data manipulation and statistical inspection. These tools were used to load the dataset, examine its structure,
evaluate variable distributions and identify potential preprocessing requirements before model development.
The 30 predictors are evenly structured into three clinically meaningful feature groups: 10 mean features, 10 standard error (SE) features, and 10 worst features. These describe ten tumor-related characteristics 
such as radius, texture, perimeter, area, smoothness, compactness, concavity, concave points, symmetry, and fractal dimension. The mean features represent the average measurements of tumor characteristics 
(e.g., radius_mean = 14.13 ± 3.52; area_mean = 654.89 ± 351.91). The standard error features quantify measurement variability (e.g., radius_se = 0.41 ± 0.28; area_se = 40.34 ± 45.49). The worst features capture the 
most extreme observed values (e.g., radius_worst = 16.27 ± 4.83; area_worst = 880.58 ± 569.36). The balanced structure of 10 variables per group suggests consistent feature engineering across tumor morphology measures,
but the wide differences in scale (e.g., smoothness_mean ≈ 0.096 vs. area_mean ≈ 655) indicate that feature standardization will likely be necessary before modeling. For modeling purposes, this variable was encoded as Benign = 0 and Malignant = 1 to support binary classification. Benign is 357 and Malignant is 212 counts.

MODELS
The baseline(dummy) model performs poorly (0% recall for malignant cases), while the scaled, class-weighted logistic regression achieves high performance (Accuracy ≈ 0.974, Recall ≈ 0.952, ROC-AUC ≈ 0.995), correctly 
identifying 40 of 42 malignant tumors.

Metric panel (test-set performance)

Logistic Regression (best): Accuracy 0.974, Precision 0.976, Recall 0.952, F1 0.964, ROC-AUC 0.995; Confusion: TP=40, FP=1, TN=71, FN=2. Logistic Regression demonstrated strong performance with high recall (0.952) and good overall accuracy
(0.974), indicating it effectively identifies malignant cases while maintaining balanced predictive performance. Its simplicity and interpretability make it a reliable baseline model for clinical classification tasks.

Decision Tree (best): Accuracy 0.939, Precision 0.907, Recall 0.929, F1 0.918, ROC-AUC 0.948; Confusion: TP=39, FP=4, TN=68, FN=3. The Decision Tree model produced moderate performance with lower accuracy (0.939) and recall (0.929), 
suggesting it missed more malignant cases compared to other models. While easy to interpret, its relatively higher error rates indicate limited predictive stability for this dataset.

Random Forest (best): Accuracy 0.974, Precision 1.000, Recall 0.929, F1 0.963, ROC-AUC ≈0.998; Confusion: TP=39, FP=0, TN=72, FN=3. Random Forest improved predictive robustness compared to a single decision tree, achieving high accuracy
(0.974) and perfect precision (1.00), meaning it avoided false positive predictions. However, its slightly lower recall (0.929) indicates that a few malignant cases were still missed. Random Forest parameters were tuned to balance model
complexity and overfitting.

XGBoost (best): Accuracy 0.982, Precision 1.000, Recall 0.952, F1 0.976, ROC-AUC 0.993; Confusion: TP=40, FP=0, TN=72, FN=2. XGBoost achieved the best overall performance, combining the highest accuracy, ROC-AUC, and F1 score with strong 
recall and zero false positives, making it the most reliable model for predicting malignant tumors, therefore it is selected as the final model for breast cancer classification.

CONCLUSION
After threshold tuning, the final model at threshold = 0.25 achieved TP=41, TN=72, FP=0, FN=1 (recall 0.976, specificity 1.00). This means there was one missed malignant case despite lowering the decision threshold, suggesting that this 
particular observation likely has feature values that overlap strongly with the benign class (i.e., it sits near the decision boundary)
