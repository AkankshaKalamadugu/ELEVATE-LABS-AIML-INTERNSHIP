# 🎯 AI & ML Internship - Task 7: Support Vector Machines (SVM)

## 📁 Dataset Used:
- `breast-cancer.csv` (uploaded manually)

---

## 🧠 Objective:
To apply Support Vector Machines (SVM) for **linear and non-linear classification** using the Breast Cancer dataset and understand:
- Margin maximization
- Kernel trick
- Hyperparameter tuning

---

## ⚙️ Steps Performed:

### 1. Data Preprocessing
- Uploaded and read `breast-cancer.csv`
- Removed unnecessary columns (`id`, `Unnamed: 32` if present)
- Encoded target column (`diagnosis`: M → 1, B → 0)
- Scaled features using `StandardScaler`

### 2. Model Training
- Trained SVM using:
  - **Linear kernel**
  - **RBF kernel**

### 3. Model Evaluation
- Evaluated each model using:
  - Accuracy Score
  - Confusion Matrix
  - Classification Report

### 4. Hyperparameter Tuning
- Used `GridSearchCV` to find best values for:
  - `C`: Regularization parameter
  - `gamma`: Kernel coefficient
  - Kernel type: RBF

### 5. Visualization
- Used PCA to reduce data to 2D
- Plotted decision boundary using best model

---

## 📊 Results

| Kernel Type | Accuracy |
|-------------|----------|
| Linear      | ~97%     |
| RBF         | ~97%     |
| Best (Tuned)| ~98%     |

---

## 📌 Key Learnings
- How SVM works for both linear and non-linear classification
- The effect of `C` and `gamma` on decision boundary
- Use of kernel trick (RBF) for non-linearly separable data
- How PCA helps in visualizing high-dimensional data

---

## 🛠 Tools & Libraries Used
- Python, NumPy, Pandas
- Scikit-learn (SVM, GridSearchCV, PCA, metrics)
- Matplotlib & Seaborn for visualization

---
## Screenshot
<img width="973" alt="SVM decesion boundary" src="https://github.com/user-attachments/assets/77bb8cfb-e10b-4d01-ba62-050ab46d9720" />
