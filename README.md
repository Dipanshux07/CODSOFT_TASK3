##> Note: GitHub may not preview the CSV directly because the file exceeds GitHub's 512 KB CSV rendering limit. The dataset is included in the repository and can be downloaded normally.

# Customer Churn Prediction

## CodSoft Machine Learning Internship - Task 3

### Objective
Develop a machine learning model to predict whether a customer will leave a subscription-based service.

### Dataset
The dataset contains 10,000 customer records with features such as:
- Credit Score
- Geography
- Gender
- Age
- Tenure
- Balance
- Number of Products
- Credit Card
- Active Membership
- Estimated Salary

### Methodology
1. Loaded and explored the dataset.
2. Checked dataset information and missing values.
3. Removed unnecessary columns.
4. Converted categorical features using one-hot encoding.
5. Split the dataset into training and testing sets.
6. Trained a Random Forest Classifier.
7. Evaluated the model using Accuracy, Precision, Recall and F1-Score.
8. Generated a Confusion Matrix.
9. Analyzed Feature Importance.

### Machine Learning Model
**Random Forest Classifier**

The Random Forest algorithm was selected because it performs well for classification problems and can handle multiple features.

### Results

- Accuracy: 86.45%
- Precision: 78.33%
- Recall: 46.19%
- F1-Score: 58.11%

### Visualizations
- Confusion Matrix
- Feature Importance

### Key Finding
Age was the most important feature according to the Random Forest feature importance analysis.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
