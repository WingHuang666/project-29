# project-29

# Traffic Accident Risk, Severity, and Emergency Response Analytics

## Project Overview

This project applies machine learning and exploratory data analysis to a synthetic traffic accident dataset. It investigates accident occurrence, accident severity, emergency response time, road closure duration, and traffic risk profiles.

## Dataset

- **Dataset:** Synthetic Traffic Benchmark 200K
- **Data Type:** Numerical, categorical, and temporal variables
- **Key Features:** Traffic conditions, weather, road characteristics, vehicle information, driver characteristics, and emergency response information

## Research Questions

- **RQ1:** Can traffic accident occurrence be predicted using pre-accident characteristics?
- **RQ2:** Can severe or fatal accidents be predicted among recorded accidents?
- **RQ3:** Can actual emergency response time be accurately estimated?
- **RQ4:** Can road closure duration be predicted using available incident characteristics?
- **RQ5:** Can traffic observations be segmented into distinct risk profiles through clustering?

## Methodology

### Data Preprocessing

- Data quality assessment and duplicate removal
- Missing value and categorical text handling
- One-Hot Encoding and numerical standardization
- Cyclical encoding of temporal variables
- Feature engineering and data leakage prevention

### Exploratory Data Analysis

- Accident occurrence and severity distributions
- Traffic, weather, and road condition analysis
- Emergency response time and road closure duration analysis
- Visualization of relationships between key variables

### Machine Learning Models

| Task | Models |
|---|---|
| Classification | Logistic Regression, Random Forest, Extra Trees, Dummy Prior |
| Regression | Ridge, Random Forest, Extra Trees, Dummy Median |
| Clustering | K-Means |

### Model Evaluation and Interpretation

- **Classification:** Average Precision, ROC-AUC, Balanced Accuracy, and F1 Score
- **Regression:** MAE, RMSE, and R²
- **Clustering:** Elbow Method and Silhouette Score
- **Feature Interpretation:** Permutation Importance
- **Cluster Visualization:** PCA, cluster profiles, and risk distributions

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- SciPy
- Quarto

## Project Files

- `Traffic_Accident_Analytics.qmd` — Complete project code, methodology, and visualizations.
- `synthetic_Traffic_benchmark_200k.csv.zip` — Dataset.
- `README.md` — Project documentation.

