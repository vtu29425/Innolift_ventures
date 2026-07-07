🚀 Hyperparameter Tuning & Model Optimization
To maximize the performance of our Random Forest classifier on the NSL-KDD dataset, we implemented automated hyperparameter tuning using Randomized Search Cross-Validation (RandomizedSearchCV).

Using a randomized search allows us to efficiently navigate a vast combinatorial space of hyperparameters without the massive computational overhead of an exhaustive Grid Search.

  ⚙️ Optimization Pipeline Setup
The search strategy balances exploration, validation reliability, and computational efficiency using the following configuration:

Baseline Estimator: RandomForestClassifier(random_state=42)

Iterations (n_iter=10): The algorithm randomly selects and evaluates 10 unique combinations from the parameter distribution grid.

Cross-Validation (cv=3): Uses a 3-fold cross-validation strategy. The training set is split into 3 folds; the model trains on 2 folds and validates on the remaining fold, rotating this process 3 times per iteration to prevent overfitting.

Parallel Processing (n_jobs=-1): Leverages all available CPU cores to run the cross-validation folds in parallel, significantly speeding up execution.

Reproducibility: A fixed random_state=42 ensures that the random sampling yields the exact same combinations across different runs.

  💾 Execution and Model PersistenceSearch Phase: The rf_random.fit(X_train, y_train) routine executes a total of 30 model fits (10 iterations $\times$ 3 folds).Evaluation: The framework automatically Tracks the combination that yields the highest mean cross-validated score.Serialization: Once the optimal parameters are isolated, the fully trained, top-performing estimator is serialized and exported as a reusable file:
tuned_rf_model.pkl
  🛠️ How to Load the Optimized Model
You can instantly reload the saved optimized model in your evaluation or deployment scripts without retraining:
  import joblib

# Load the optimized Random Forest model
loaded_rf_model = joblib.load('tuned_rf_model.pkl')

# Make predictions on test data
# predictions = loaded_rf_model.predict(X_test)

colab link: https://colab.research.google.com/drive/1FDSSc9X5MSHJyJo_X0z6wH5UAshX_LPv?usp=sharing
