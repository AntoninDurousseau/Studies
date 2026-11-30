# Machine Learning 1 - TP Exercises

## Overview

Practical exercises in machine learning fundamentals, covering the complete ML pipeline from raw data to deployed model. This course emphasizes both theory and implementation, with focus on real-world business applications and best practices.

**Academic Level:** Master 2 (ISF program)  
**Course Code:** M2 ISF (Information, Systèmes, Finances)  
**Primary Technology:** Python (scikit-learn, pandas, NumPy, Matplotlib, Seaborn)

---

## 📂 Directory Structure & Contents

### **TP1/** - Main Machine Learning Practical Work

Complete end-to-end machine learning project workflow demonstrating the full lifecycle of a data science project.

#### Files

**Notebooks:**
- **`2026_TP_1_M2_ISF.ipynb`** - Main practical exercise notebook
  - Full ML workflow implementation
  - From raw data exploration to model evaluation
  - Business case analysis and insights
  - Code comments and documentation throughout

**Course Materials:**
- **`2026-M2_ISF_Cours_1_ADD.pdf`** - Lecture slides and theoretical background
  - Course instructions and objectives
  - Theoretical foundations
  - Expected outcomes and evaluation criteria
  - References to external resources

**Data:**
- **`base_modelisation_2025.csv`** - Training dataset (excluded from git)
  - Main dataset for all exercises
  - Contains features and target variable
  - Used for model development and validation
  - Structure and content described in notebook

---

## 📚 Learning Path & Topics

### Part 1: Problem Definition & Data Exploration
**Objectives:** Understand the problem and get familiar with the data

**Topics:**
- Business problem statement
- Target variable definition
- Data source and collection method
- Initial exploratory data analysis (EDA)
- Data quality assessment
- Summary statistics and distributions
- Identifying missing values and outliers
- Preliminary feature correlations

**Output:** Data understanding report and preprocessing plan

### Part 2: Data Preprocessing & Feature Engineering
**Objectives:** Prepare clean data and create meaningful features

**Topics:**
- Handling missing values (imputation strategies)
- Outlier detection and treatment
- Categorical encoding (one-hot, label encoding, target encoding)
- Numerical scaling and normalization (StandardScaler, MinMaxScaler)
- Feature extraction from raw data
- Domain-specific feature creation
- Feature interactions and polynomial features
- Handling class imbalance (if applicable)
- Train-test split strategy

**Output:** Cleaned and engineered feature set ready for modeling

### Part 3: Model Selection & Training
**Objectives:** Build and train multiple models, compare approaches

**Topics:**
- Baseline model establishment
- Multiple algorithm comparison:
  - Linear models (Linear/Logistic Regression)
  - Tree-based models (Decision Trees, Random Forests)
  - Gradient boosting (XGBoost, LightGBM, CatBoost)
  - Support Vector Machines (if applicable)
  - Ensemble methods
- Cross-validation strategy (k-fold, stratified k-fold)
- Hyperparameter tuning approaches:
  - Grid search
  - Random search
  - Bayesian optimization
- Model training and fitting
- Overfitting vs underfitting analysis

**Output:** Collection of trained models with performance metrics

### Part 4: Model Evaluation & Selection
**Objectives:** Evaluate models and select the best performer

**Topics:**
- Evaluation metrics selection:
  - **Regression:** MAE, RMSE, R², MAPE
  - **Classification:** Accuracy, Precision, Recall, F1-Score, AUC-ROC, Confusion Matrix
  - **Business metrics:** Cost-benefit analysis, profit curve
- Cross-validation results analysis
- Learning curves to detect bias/variance issues
- Performance on holdout test set
- Model comparison and statistical significance
- Residual analysis (for regression)
- Error analysis and misclassification patterns

**Output:** Final model selection with justification

### Part 5: Model Interpretation & Insights
**Objectives:** Understand what the model learned and communicate results

**Topics:**
- Feature importance analysis
- SHAP values or similar interpretation techniques
- Partial dependence plots
- Individual prediction explanations
- Model decision boundaries (for classification)
- Comparison of model predictions with business logic
- Identifying edge cases and limitations
- Communication of insights to stakeholders

**Output:** Model interpretation report and business insights

### Part 6: Business Case Analysis
**Objectives:** Translate model results into actionable business insights

**Topics:**
- Problem context and business objectives revisited
- How model results address the business problem
- Confidence in predictions and decision thresholds
- Cost-benefit analysis of model deployment
- Risk assessment and failure modes
- Recommendations for action
- Next steps and model improvement ideas

**Output:** Business case summary and recommendations

---

## 🛠️ Tools & Libraries

| Tool | Version | Purpose |
|------|---------|---------|
| **Python** | 3.8+ | Programming language |
| **scikit-learn** | 1.0+ | ML algorithms and utilities |
| **pandas** | 1.0+ | Data manipulation and analysis |
| **NumPy** | 1.20+ | Numerical computing |
| **Matplotlib** | 3.0+ | Static visualization |
| **Seaborn** | 0.11+ | Statistical visualization |
| **Jupyter Notebook** | 6.0+ | Interactive coding environment |

**Optional (may be used):**
- XGBoost, LightGBM, CatBoost for gradient boosting
- SHAP for model interpretation
- Imbalanced-learn for handling class imbalance

---

## 📋 Key Concepts Covered

### Machine Learning Fundamentals
- **Supervised vs Unsupervised Learning**
- **Regression vs Classification**
- **Training, Validation, and Test sets**
- **Bias-Variance Tradeoff**
- **Overfitting and Regularization**

### Data Science Workflow
1. Problem formulation
2. Data collection and exploration
3. Data preprocessing and feature engineering
4. Model selection and training
5. Model evaluation and optimization
6. Deployment and monitoring
7. Business impact assessment

### Best Practices
- Proper train-test split to avoid data leakage
- Cross-validation for robust evaluation
- Hyperparameter tuning with proper validation
- Feature importance and model interpretability
- Documentation and reproducibility
- Ethical considerations in ML

---

## 🚀 How to Use This Material

### Setup
1. Install required packages:
   ```bash
   pip install numpy pandas scikit-learn matplotlib seaborn jupyter
   ```

2. Optional for advanced features:
   ```bash
   pip install xgboost lightgbm shap
   ```

### Running the Notebook
1. Start Jupyter:
   ```bash
   jupyter notebook
   ```

2. Open `2026_TP_1_M2_ISF.ipynb`

3. Read through the notebook sequentially:
   - Execute code cells to see results
   - Modify code to experiment
   - Answer embedded questions

### Learning Strategy
- **First pass:** Read and understand the overall approach
- **Second pass:** Execute all cells and observe outputs
- **Third pass:** Modify code to experiment with different approaches
- **Fourth pass:** Try the approach on a new dataset

---

## 📊 Expected Outcomes

After completing this practical exercise, you should be able to:

✓ Conduct exploratory data analysis (EDA) on real datasets  
✓ Preprocess and engineer features from raw data  
✓ Build and compare multiple machine learning models  
✓ Select appropriate evaluation metrics for different problems  
✓ Tune hyperparameters systematically  
✓ Interpret model results and explain predictions  
✓ Identify and handle common ML challenges (imbalance, overfitting, etc.)  
✓ Communicate results to both technical and non-technical audiences  
✓ Apply ML workflow to new business problems  

---

## 📚 Additional Resources

### Recommended Reading
- Scikit-learn documentation: https://scikit-learn.org/
- Pandas documentation: https://pandas.pydata.org/
- "Hands-On Machine Learning" by Aurélien Géron
- "An Introduction to Statistical Learning" by James et al.

### Key Concepts References
- Hyperparameter tuning strategies
- Cross-validation techniques
- Feature engineering best practices
- Model selection criteria
- Business metric definition

---

## 📝 Notes

- The notebook is self-contained and includes all necessary code
- Dataset structure is documented within the notebook
- Code includes explanatory comments throughout
- Exercises may reference external datasets (excluded from git)
- Material assumes familiarity with Python and basic statistics
- Code emphasizes clarity and best practices
- Some cells may take time to execute (model training, grid search)
- Outputs include visualizations and summary statistics

---

## ✅ Checklist for Completion

- [ ] Run all notebook cells without errors
- [ ] Understand each step of the ML pipeline
- [ ] Experiment with different model parameters
- [ ] Compare results across multiple algorithms
- [ ] Interpret model predictions and feature importance
- [ ] Document findings and business insights
- [ ] Consider how to improve the model further

---

**Academic Level:** Master 2 Specialization (ISF)  
**Last Updated:** November 30, 2026  
**Estimated Completion Time:** 8-12 hours
