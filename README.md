# Random Forest Car Evaluation

A machine learning project that demonstrates how to use the **Random Forest Classifier** for multi-class classification using Python, Google Colab, and scikit-learn. This notebook covers the full workflow from loading the dataset and preprocessing categorical features to model training, evaluation, hyperparameter tuning, and feature importance analysis.

## Project Overview

This project uses the **Car Evaluation** dataset from the UCI Machine Learning Repository to predict the acceptability class of a car based on its attributes.

The notebook includes:
- Data loading from the UCI dataset
- Exploratory data analysis
- Categorical encoding using `OrdinalEncoder`
- Train-test splitting
- Random Forest model training
- Accuracy evaluation
- Confusion matrix and classification report
- Hyperparameter tuning using `ValidationCurve`
- Feature importance analysis
- Feature selection and retraining

## Dataset

The dataset used in this project is the **Car Evaluation** dataset from the UCI Machine Learning Repository.

### Features
- `buying` – buying price
- `maint` – maintenance cost
- `doors` – number of doors
- `persons` – seating capacity
- `lug_boot` – luggage boot size
- `safety` – safety level

### Target Variable
- `class` – car acceptability category:
  - `unacc`
  - `acc`
  - `good`
  - `vgood`

## Technologies Used

- Python
- Google Colab
- pandas
- numpy
- seaborn
- matplotlib
- scikit-learn
- yellowbrick

## Workflow

1. Load the UCI Car Evaluation dataset from a URL
2. Assign meaningful column names
3. Inspect the dataset using `info()`, `describe()`, and `value_counts()`
4. Check for duplicate values
5. Encode categorical features using `OrdinalEncoder`
6. Split data into training and testing sets
7. Train a baseline `RandomForestClassifier`
8. Evaluate accuracy and generate a classification report
9. Tune hyperparameters using `ValidationCurve`
10. Extract and visualize feature importances
11. Drop the least important features and retrain the model

## Model Performance

### Baseline Random Forest
- Accuracy: **97.88%**

### Tuned Random Forest
- Accuracy: **97.69%**

### Feature-Reduced Random Forest
After removing the least important features:
- `doors`
- `lug_boot`
- `maint`

The final model achieved:

- Accuracy: **100%**

## Feature Importance

The Random Forest model identified the following features as most important:

1. `safety`
2. `persons`
3. `buying`

The least important features were removed to test whether performance could improve further.

## Project Structure

```bash
.
├── day_7(ml)_random_forest.ipynb
└── README.md
```

## How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   ```

2. Open the project folder:
   ```bash
   cd your-repo-name
   ```

3. Open the notebook in:
   - [Google Colab](https://colab.research.google.com/)
   - or Jupyter Notebook / JupyterLab

4. Install the required dependency for validation curves:
   ```bash
   pip install yellowbrick
   ```

5. Run all notebook cells from top to bottom.

## Key Learning Outcomes

This project helps in understanding:

- How Random Forest works for classification problems
- The role of ensemble learning in improving model stability
- How to preprocess categorical datasets
- How to evaluate classification performance
- How hyperparameter tuning affects model performance
- How feature importance can support feature selection

## Future Improvements

- Perform cross-validation across multiple folds
- Compare Random Forest with Decision Tree, Logistic Regression, and XGBoost
- Use grid search or randomized search for more robust tuning
- Handle class imbalance with resampling techniques
- Save the trained model using `joblib` or `pickle`

## Author

**Your Name**  
MSc Data Science Student  
University of Hertfordshire

## License

This project is for educational and learning purposes.
Small edits before posting
Change these placeholders:

your-username

your-repo-name

Your Name

Better repo name
A more professional GitHub repo name would be:

random-forest-car-evaluation

car-evaluation-random-forest

ml-random-forest-car-classification

Would you like a second version that is more portfolio-style and recruiter-friendly?

make a proficnal readme file

Here is a more professional GitHub-ready README.md you can copy and paste. It reflects the notebook exactly: the UCI Car Evaluation dataset has 1,728 rows and 7 columns, the baseline Random Forest reached 0.9788 accuracy, the tuned model reached 0.9769, feature importance ranked safety, persons, and buying highest, and the reduced-feature model reached 1.0 accuracy after dropping doors, lug_boot, and maint.

text
# Random Forest Classification on the UCI Car Evaluation Dataset

This project implements a **Random Forest Classifier** to predict car acceptability using the **Car Evaluation** dataset from the UCI Machine Learning Repository. The notebook covers data loading, preprocessing, exploratory analysis, baseline modeling, hyperparameter tuning, feature importance analysis, and feature selection.

## Overview

The goal of this project is to classify cars into acceptability categories based on six categorical attributes:

- Buying price
- Maintenance cost
- Number of doors
- Seating capacity
- Luggage boot size
- Safety level

The target variable is **`class`**, which represents the overall acceptability of a car.

## Dataset

**Source:** UCI Machine Learning Repository – Car Evaluation Dataset

### Features
- `buying`
- `maint`
- `doors`
- `persons`
- `lug_boot`
- `safety`

### Target
- `class`

### Dataset Size
- **Rows:** 1,728
- **Columns:** 7

## Project Workflow

The notebook follows this machine learning pipeline:

1. Load the dataset from the UCI repository
2. Assign meaningful column names
3. Inspect the data using:
   - `info()`
   - `describe()`
   - `value_counts()`
4. Check for duplicate records
5. Encode categorical values using `OrdinalEncoder`
6. Split the dataset into training and testing sets
7. Train a baseline `RandomForestClassifier`
8. Evaluate the model using:
   - Accuracy score
   - Confusion matrix
   - Classification report
9. Tune key hyperparameters using `ValidationCurve`
10. Analyze feature importance
11. Remove low-importance features and retrain the model

## Model Results

### 1. Baseline Random Forest
The initial model was trained with default parameters and produced:

- **Accuracy:** `0.9788`

### 2. Tuned Random Forest
The model was tuned using validation curves for:
- `n_estimators`
- `max_depth`
- `min_samples_split`

Selected tuned values:
- `n_estimators = 1000`
- `max_depth = 15`
- `min_samples_split = 3`

This tuned model produced:

- **Accuracy:** `0.9769`

### 3. Feature-Reduced Random Forest
Feature importance analysis showed that the most important variables were:

1. `safety`
2. `persons`
3. `buying`

The least important features removed were:
- `doors`
- `lug_boot`
- `maint`

After retraining on the reduced feature set, the model achieved:

- **Accuracy:** `1.0000`

## Tech Stack

- **Python**
- **Google Colab**
- **pandas**
- **NumPy**
- **seaborn**
- **matplotlib**
- **scikit-learn**
- **yellowbrick**

## Repository Structure

```bash
.
├── day_7(ml)_random_forest.ipynb
└── README.md
```

## How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   ```

2. Move into the project directory:
   ```bash
   cd your-repo-name
   ```

3. Open the notebook in:
   - **Google Colab**, or
   - **Jupyter Notebook / JupyterLab**

4. Install the optional visualization dependency:
   ```bash
   pip install yellowbrick
   ```

5. Run all notebook cells in sequence.

## Key Learnings

This project demonstrates:

- How Random Forest works on categorical classification tasks
- How to preprocess non-numeric data using ordinal encoding
- How to evaluate classification performance with multiple metrics
- How to tune hyperparameters using validation curves
- How feature importance can guide feature selection and model simplification

## Future Improvements

Potential next steps for extending this project:

- Use `GridSearchCV` or `RandomizedSearchCV` for more systematic tuning
- Apply cross-validation for more robust evaluation
- Compare performance with:
  - Decision Tree
  - Logistic Regression
  - XGBoost
- Save the final trained model using `joblib`
- Build a small prediction interface using Streamlit or Flask

## Author

**Aravind Nayini**  
MSc Data Science Student  
University of Hertfordshire

## License

This project is intended for educational and portfolio purposes.
