<div align="center">
  <h1>📱 Smartphone Purchase Predictor (Decision Tree)</h1>
  <p>A supervised Machine Learning classification model built with <b>Scikit-Learn</b> using a <b>Decision Tree Classifier</b> to predict whether a person is likely to purchase a new smartphone based on their <b>Age</b>, <b>Income</b>, and <b>Education Level</b>.</p>

  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" />
  <img src="https://img.shields.io/badge/Algorithm-Decision_Tree-10B981?style=for-the-badge" />
</div>

---

## 🎯 Problem Statement

Build a Decision Tree classification model to predict whether a person will purchase a new smartphone (`1 = Yes`, `0 = No`) based on three attributes:
- **Age**
- **Income**
- **Education Level** (scale of `1` to `5`)

---

## ⚙️ How It Works

1. **Data Preparation:** Stores customer records (`Age`, `Income`, `Education Level`) and purchase outcomes in NumPy arrays.
2. **Train-Test Split:** Splits the dataset into 80% training and 20% testing sets (`random_state=42`).
3. **Model Training & Evaluation:** Trains a `DecisionTreeClassifier` on the training data and prints the model's `accuracy_score` on the test set.
4. **Interactive Prediction:** Takes a new user's age, income, and education level via terminal input and predicts whether they are likely to buy a smartphone.

---

## 🛠️ Tech Stack

- **Language:** Python 3
- **Libraries:** `numpy`, `scikit-learn` (`DecisionTreeClassifier`, `train_test_split`, `accuracy_score`)

---

## 🚀 Installation & Usage

```bash
git clone [https://github.com/KiafAhmadKhan/person-is-likely-to-purchase-or-not.git](https://github.com/KiafAhmadKhan/person-is-likely-to-purchase-or-not.git)
cd person-is-likely-to-purchase-or-not
pip install numpy scikit-learn
python main.py

(Replace main.py with your actual .py filename.)

Example Input
Plaintext
enter your age: 28
enter your encome: 60000
enter your education age(1,2,3,4,5): 4
user is likely to buy a smart phone
👨‍💻 Author
Kaif Ahmad Khan


