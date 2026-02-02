Early Prediction of Heart Disease using Clinical Factors

 Project Overview
This project develops a machine learning pipeline to identify patients at risk of heart disease. By analyzing clinical parameters like cholesterol levels, heart rate, and chest pain types, we built a predictive model that can assist in early diagnosis.

 Dataset
- **Source**: UCI Machine Learning Repository (Cleveland Heart Disease Dataset)
- **Samples**: 297 records (after cleaning missing values)
- **Features**: 13 physiological attributes (Age, Sex, Chol, Thalach, etc.)
- **Target**: Presence (1) or Absence (0) of Heart Disease

 Methodology
1. **Data Preprocessing**: Handled missing values (`?`) and performed binary label encoding for the target variable.
2. **Exploratory Data Analysis (EDA)**: Visualized feature correlations and distributions (e.g., Age vs. Cholesterol).
3. **Modeling**: Implemented and compared two classification algorithms:
   - **Logistic Regression**: A baseline linear model for clinical interpretability.
   - **Random Forest**: An ensemble method to capture non-linear relationships.

 Results
The models were evaluated on a 20% hold-out test set. Both models showed high diagnostic capability.

 Model               Accuracy  AUC Score 

Logistic Regression  0.8800   | 0.9500    |
 Random Forest       0.8800   | 0.9500    |

*Note: An AUC of 0.95 indicates that the model has a 95% probability of correctly distinguishing between a patient with heart disease and a healthy individual.*

 Technologies Used
- **Language**: Python 3.x
- **Libraries**: Pandas (Data manipulation), Seaborn/Matplotlib (Visualization), Scikit-learn (Machine Learning)

 How to Run
1. Install dependencies: `pip install pandas seaborn matplotlib scikit-learn`
2. Open `heart_analysis.ipynb` in VS Code.
3. Run all cells to see the analysis and results.