# Logistic Regression - Binary Classification

## 📊 Dataset
We used the **Breast Cancer Wisconsin Diagnostic Dataset**, available directly from `sklearn.datasets`.

- Features: 30 numeric attributes related to cell nuclei
- Target: Binary classification (0 = Malignant, 1 = Benign)

## 🎯 Objective
To build a **binary classification model** using **Logistic Regression**, evaluate its performance, and understand important evaluation metrics like:
- Confusion Matrix
- Precision, Recall, F1-Score
- ROC Curve and AUC Score
- Threshold tuning

## 🔧 Tools & Libraries
- Python
- Scikit-learn
- Pandas & NumPy
- Matplotlib & Seaborn

## 📌 Steps Performed
1. Loaded the Breast Cancer dataset using `sklearn.datasets`
2. Split the data into training and test sets (80/20)
3. Standardized features using `StandardScaler`
4. Trained a Logistic Regression model
5. Evaluated model using:
   - Confusion Matrix
   - Classification Report
   - ROC-AUC Score
   - ROC Curve Plot
6. Tuned the threshold for classification and analyzed its impact

## 📈 Results
- **Model Accuracy**: ~95% (based on test set)
- **ROC-AUC Score**: ~0.99
- Model performed well with high precision and recall for both classes

> Run the script to view the full evaluation metrics and plots (`confusion_matrix.png`, `roc_curve.png`).

## 📂 Files in This Repo
| File | Description |
|------|-------------|
| `logistic_regression-task.py` | Main Python script for training and evaluating the model |
| `README.md` | This documentation file |
| `confusion_matrix.png` | Heatmap of confusion matrix (generated on run) |
| `roc_curve.png` | ROC Curve plot (generated on run) |

## ✅ How to Run
Make sure you have Python and the required libraries installed:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn

## Screenshot
![image](https://github.com/user-attachments/assets/2f09a4f6-fd69-4b03-8d45-dd5f8e06a536)

