# 🏏 IPL Match Winner Prediction

### Logistic Regression from Scratch

A Machine Learning project that predicts the winner of an IPL match between **Royal Challengers Bangalore (RCB)** and **Chennai Super Kings (CSK)** using **Logistic Regression implemented from scratch in Python**.

This project focuses on understanding the **mathematical foundations of classification**, including sigmoid function, log loss, and gradient descent.

---

# 🚀 Project Overview

The goal of this project is to model the relationship between match conditions and outcomes:

(City, Teams, Toss Winner, Toss Decision, Venue) → Match Winner (RCB or CSK)

Using a **Logistic Regression model**, the algorithm learns to predict the **probability of a team winning**.

The implementation **does not use machine learning libraries** like scikit-learn.
Instead, everything is built manually using **NumPy and Gradient Descent**.

---

# 🧠 Machine Learning Concepts Used

This project demonstrates important ML concepts:

• Logistic Regression (Binary Classification)
• Sigmoid Function
• Log Loss (Binary Cross Entropy)
• Gradient Descent Optimization
• One-Hot Encoding (Categorical Features)
• Data Shuffling
• Train/Test Split
• Early Stopping (Convergence using tolerance)
• Model Evaluation (Accuracy, Precision, Recall, F1 Score)
• Confusion Matrix

---

# 📊 Dataset

The project uses an IPL matches dataset containing match-level information.

Sample dataset:

| City      | Team1 | Team2 | Toss Winner | Toss Decision | Venue                     | Winner |
| --------- | ----- | ----- | ----------- | ------------- | ------------------------- | ------ |
| Bengaluru | RCB   | CSK   | RCB         | bat           | M Chinnaswamy Stadium     | RCB    |
| Chennai   | CSK   | RCB   | CSK         | field         | M. A. Chidambaram Stadium | CSK    |
| ...       | ...   | ...   | ...         | ...           | ...                       | ...    |

Only matches between **RCB and CSK** are used for this project.

---

# 📈 Logistic Regression Model

The prediction function:

z = w₁x₁ + w₂x₂ + ... + wₙxₙ + b
ŷ = 1 / (1 + e^(-z))

Where:

| Symbol | Meaning               |
| ------ | --------------------- |
| x      | Input features        |
| z      | Linear combination    |
| ŷ      | Predicted probability |
| w      | Weights               |
| b      | Bias                  |

Final classification:

ŷ ≥ 0.5 → 1 (RCB wins)
ŷ < 0.5 → 0 (CSK wins)

---

# ⚙️ Technologies Used

• Python 🐍
• NumPy
• Pandas
• Matplotlib
• Seaborn

---

# 📉 Training & Evaluation

The model includes:

• Data filtering (RCB vs CSK matches)
• Data cleaning (city name normalization)
• One-hot encoding for categorical features
• Data shuffling
• Train/Test split (80/20)
• Gradient descent with early stopping

Evaluation metrics (from the run saved in the notebook, on 5 test matches):

Accuracy  = 40% (2 of 5 matches correct)
Precision ≈ 0.33
Recall    = 0.50
F1 Score  = 0.40

The data is shuffled without a fixed seed, so each run splits the matches differently and these numbers change from run to run.

---

# 📊 Confusion Matrix

|          | Pred 0 (CSK) | Pred 1 (RCB) |
| -------- | ------------ | ------------ |
| Actual 0 | 1            | 2            |
| Actual 1 | 1            | 1            |

---

# ⚠️ Model Limitations & Inconsistency

The model shows **inconsistent performance**, which is expected due to the following reasons:

• **Very small dataset (~23 matches)**
→ The model does not have enough data to learn strong patterns

• **High variance due to small test size (~5 samples)**
→ Each test match is worth 20% of the accuracy, so one prediction more or less right moves it between 40% and 60%

• **Limited feature set**
→ Only basic match details are used (city, teams, toss, venue)
→ No player statistics, team form, or historical performance

• **Class imbalance / bias**
→ Model tends to predict one team (RCB) more often, leading to higher false positives

• **No real-world context**
→ Factors like pitch condition, player injuries, and match pressure are not included

👉 Because of these limitations, the model should be seen as a **learning project**, not a reliable real-world predictor.

---

# 📊 Visualizations

The project includes:

• Cost vs Iterations (training convergence)
• Confusion Matrix (heatmap)

---

# 🎯 Key Learning Outcomes

Through this project, we understand:

• Logistic Regression for classification
• How to handle categorical data using one-hot encoding
• Implementation of sigmoid and log loss
• Gradient descent optimization from scratch
• Importance of evaluation metrics beyond accuracy
• Trade-offs between precision and recall
• Challenges of small datasets in machine learning

---

# 📌 Future Improvements

Possible extensions:

• Use full IPL dataset (all teams, not just RCB vs CSK)
• Add feature engineering (team form, win percentage, player stats)
• Improve dataset size for better generalization
• Add regularization (L2)
• Compare with scikit-learn implementation
• Predict real upcoming matches with richer features

---

# 📂 Project Structure

```
ipl-match-prediction-ml/
│
├── matches.csv
├── prediction.ipynb
├── README.md
```


---

# 👨‍💻 Author

**Hemanth M**

Computer Science Student | Machine Learning Enthusiast
