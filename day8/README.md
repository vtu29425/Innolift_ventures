### 🔍 Day 8 Assignment: Multi-Model Evaluation & Diagnosis

This script evaluates multiple machine learning algorithms on the **NSL-KDD dataset** to identify the most robust model for network intrusion detection based on consistency and fit stability.

#### 🛠️ Key Features Included:
* **Multi-Algorithm Training:** Trains and evaluates 4 distinct classifiers simultaneously (Logistic Regression, Decision Tree, Random Forest, and Naive Bayes).
* **Automated Fit Status Diagnosis:** Built-in logic programmatically analyzes the performance gap between training splits and testing splits to flag models as **Overfitting**, **Underfitting**, or **Just Right**.
* **5-Fold Cross-Validation:** Uses `cross_val_score` ($cv=5$) across all available CPU processing cores (`n_jobs=-1`) to calculate precise reliability metrics (mean score and variance) for each pipeline configuration.
* **Consolidated Reporting:** Automatically logs and outputs a final comparative performance grid directly to the terminal for fast analysis.

Colab link: https://colab.research.google.com/drive/1FDSSc9X5MSHJyJo_X0z6wH5UAshX_LPv?usp=sharing
