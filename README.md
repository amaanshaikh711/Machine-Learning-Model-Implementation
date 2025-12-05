# Task 4 – CODTECH Internship | Machine Learning Model Implementation

**COMPANY:** CODTECH IT SOLUTIONS  
**NAME:** AMAN SHAIKH  
**INTERN ID:** CT06DR1460  
**DOMAIN:** Python Programming  
**DURATION:** 6 Weeks  
**MENTOR:** Neela Santhosh Kumar

---

# CODTECH_Task4_ML_Model

## 🚀 Problem Statement
Predict whether a passenger survived the Titanic disaster using a classic binary classification dataset.

## 📋 Tech Stack
- **Python🧑‍💻3.11**
- **Jupyter Notebook** (`titanic.ipynb`)
- **scikit-learn** (RandomForestClassifier)
- **seaborn** (built-in Titanic dataset)
- **pandas / numpy / matplotlib**

## 🏗 Project Structure
```
Internship_Task4_ML/
📂 data/             # (empty – dataset loaded from seaborn)
📒 notebook/
📒 titanic.ipynb     # Main notebook
📂 model/
📂 random_forest.pkl # Saved model (optional)
📄 README.md
```

## 🔨 How to Run
1. Install dependencies
    ```bash
    pip install -r requirements.txt    # or pip install seaborn scikit-learn pandas matplotlib jupyter
    ```
2. Launch Jupyter
    ```bash
    jupyter notebook notebook/titanic.ipynb
    ```
3. Run **all cells** (the notebook will:
    - Load and preprocess the Titanic data
    - Train a Random Forest
    - Show accuracy, classification report, confusion matrix, and feature importances.)

## 💡 Results
- **Accuracy:** ~0.80 (varies slightly with random seed)
- **Key Features:** `sex`, `pclass`, `age`

---
Happy modeling! 🚢
