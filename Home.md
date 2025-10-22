### **                                            Kidney Stone Dataset – Model Training & XAI**

1. Data Preparation

I uploaded the dataset and removed unnecessary columns. The target column is target with 0/1 labels, and only numeric columns were used as features. The dataset was split into train (60%), validation (20%), and test (20%) sets using a stratified split to maintain class distribution.

2. Evaluation Metrics

All models were evaluated using accuracy, precision, recall, F1-score, ROC-AUC, and the confusion matrix. I created a print_metrics function to report these metrics consistently.

3. LightGBM

I trained a LightGBM model with 31 leaves, learning rate of 0.05, 0.9 feature fraction, 0.9 bagging fraction, and 1000 estimators. Early stopping was used with validation and test sets. Accuracy per boosting round was tracked and plotted. SHAP was applied to generate global (summary) and local (waterfall) explanations, highlighting the most influential features.

4. Random Forest

A Random Forest model was trained incrementally with warm start up to 300 trees. Validation and test accuracy were monitored as the number of trees increased. SHAP values were computed to provide global and local feature importance.

5. Ridge Classifier

I implemented a RidgeClassifier within a pipeline using StandardScaler. Multiple alpha values ranging from 0.001 to 1000 were tested, and the model with the best validation accuracy was selected. SHAP LinearExplainer was used to interpret the model and understand feature contributions.

6. Permutation Importance

Permutation importance was computed for all three models on the validation set. This allowed for a comparison of feature influence across different models.

7. Visualizations

Plots included accuracy versus boosting rounds for LightGBM, accuracy versus number of trees for Random Forest, accuracy versus alpha for RidgeClassifier, SHAP summary and waterfall plots, and permutation importance bar charts. These visualizations made the results more interpretable.


LightGBM and Random Forest captured non-linear patterns effectively, while RidgeClassifier provided insights into linear relationships. SHAP and permutation importance enabled explainable predictions, balancing model performance with interpretability, which is critical in healthcare applications.