An end-to-end data mining and machine learning pipeline built using Orange Data Mining (v3). This workflow predicts credit risk (good vs. bad) using applicant financial and demographic data, compares performance across multiple classifiers, and generates predictions on unseen evaluation datasets

# Project Overview
Understanding credit risk is critical for financial institutions to minimize default rates while maximizing lending opportunities. This workflow processes the South German Credit dataset through data preprocessing, exploratory data analysis (EDA), model training, evaluation, and automated batch scoring.

## Key Objectives
Explore Data: Analyze relationships between categorical/numerical attributes and the target variable credit_risk.

Train Models: Evaluate Logistic Regression, Random Forest, Decision Tree, and Naive Bayes.

Model Selection: Compare evaluation metrics (AUC, CA, F1, Precision, Recall, MCC) on a dedicated test set.

Predict: Deploy the best-performing model to score new applicant data.

## Model Evaluation Results
The models were evaluated on an independent test dataset (300 instances).

Top Performer: Logistic Regression achieved the highest overall Classification Accuracy (78.3%), F1 Score (0.771), and MCC (0.448), making it the optimal model for deployment in this workflow.
Naive Bayes showed equal discriminative ability (AUC = 0.786) with slightly lower overall accuracy (76.3%).
Single Decision Trees struggled with generalization on this dataset (AUC = 0.547).

# HOW TO RUN
Download and install Orange Data Mining;
Clone/download this repository; 
Launch Orange and open the workflow file (.ows);
Ensure the SouthGermanCredit_all File widget points to your primary dataset path;
Ensure SouthGermanCredit_pred points to your inference dataset path;
Double-click Test and Score to inspect real-time metric evaluations;
Double-click Predictions or Data Table to view predicted credit risks for new records.

<img width="1119" height="1060" alt="image" src="https://github.com/user-attachments/assets/d913987d-c136-4601-9216-ab85cbe439bd" />
<img width="1555" height="916" alt="image" src="https://github.com/user-attachments/assets/c0efe94e-3b3f-42f7-a6b7-6f22c7abe0c2" />
<img width="1918" height="1143" alt="image" src="https://github.com/user-attachments/assets/50ac7c38-928d-43f2-b947-c1b0520ab2c5" />


