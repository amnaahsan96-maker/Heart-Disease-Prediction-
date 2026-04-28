# Heart Disease Prediction using Logistic Regression
# Project Overview

Heart disease is one of the leading causes of death worldwide. Early prediction using machine learning techniques can help in timely diagnosis and treatment.

This project builds a classification model using Logistic Regression to predict whether a patient has heart disease based on medical attributes.

## Objective
Perform data inspection and preprocessing
Clean and prepare the dataset
Visualize key patterns using EDA
Train a Logistic Regression model
Evaluate model performance using multiple metrics
## Technologies Used
Python
NumPy
Pandas
Matplotlib
Seaborn
Scikit-learn
Google Colab
## Dataset
Dataset sourced from Kaggle
Loaded using Google Drive in Colab
⚙️ Project Workflow
##1️⃣ Import Libraries

Used essential libraries for data manipulation, visualization, and machine learning.

##2️⃣ Data Loading

Mounted Google Drive and loaded the dataset into a Pandas DataFrame.

##3️⃣ Data Inspection
head() → first 5 rows
tail() → last 5 rows
info() → dataset structure
shape → rows & columns
columns → column names
dtypes → data types
value_counts() → class distribution

##4️⃣ Data Cleaning
Checked missing values using isnull()
Filled missing values with mean
Removed duplicates
Standardized column names

##5️⃣ Exploratory Data Analysis (EDA)
📊 Heart Disease Distribution

Graph Type: Count Plot
Shows number of patients with and without heart disease

📊 Age Distribution

Graph Type: Histogram
Displays frequency distribution of age

📊 Feature Correlation

Graph Type: Heatmap
Shows relationship between variables

📊 Age vs Blood Pressure

Graph Type: Scatter Plot
Shows relationship between age and blood pressure

##6️⃣ Data Preprocessing
Converted target labels (presence → 1, absence → 0)
Split data into features (X) and target (y)
Train-test split (80% train, 20% test)
Applied feature scaling using StandardScaler
##7️⃣ Model Training

Used Logistic Regression with:

max_iter = 1000

##8️⃣ Model Evaluation

Evaluated using:

✅ Accuracy
✅ Precision
✅ F1 Score
✅ Confusion Matrix
✅ Classification Report
✅ ROC-AUC Score
📈 ROC Curve

Shows model performance across different thresholds.

📊 Confusion Matrix Heatmap

Visual representation of:

True Positives
True Negatives
False Positives
False Negatives
📊 Results

The model achieved:

High accuracy
Strong precision and F1 score
Good ROC-AUC performance
## How to Run the Project
Clone the repository:
git clone https://github.com/your-username/heart-disease-prediction.git
Install required libraries:
pip install numpy pandas matplotlib seaborn scikit-learn
Open in Google Colab or Jupyter Notebook
Mount Google Drive (if using Colab)
Run all cells step by step
## Conclusion
This internship project successfully demonstrates the application of machine learning techniques for predicting heart disease using Logistic Regression. The model achieved strong performance across key evaluation metrics such as accuracy, precision, F1-score, and ROC-AUC, indicating its effectiveness in classification tasks.

Author:Bushra Shaukat

Through this project, important skills were developed, including data preprocessing, exploratory data analysis (EDA), feature scaling, and model evaluation. Visualizations like the ROC curve and confusion matrix provided clear insights into the model’s behavior and performance.

Overall, this project reflects a solid understanding of the complete machine learning workflow and serves as a strong foundation for building more advanced predictive models in the future.
