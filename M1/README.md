# M1 - First Year Master's (Master 1)

## Overview

First-year Master's level courses bridging foundational mathematics with practical applications in data analysis, statistics, and finance. This level emphasizes applying theoretical concepts to real-world problems through computational methods and statistical modeling.

**Academic Year:** 2025  
**Level:** Graduate (Master Year 1)  
**Primary Technologies:** Python (scikit-learn, pandas, NumPy), Jupyter Notebooks

---

## 📂 Directory Structure & Contents

### **Analyse_de_données** (Data Analysis)
**Purpose:** Exploratory data analysis, data preprocessing, feature extraction, and dimensionality reduction techniques.

**Contents:**
- Notebooks demonstrating EDA workflows
- Data cleaning and transformation pipelines
- Visualization and summary statistics
- Feature engineering techniques

**Key Topics:**
- Data exploration and profiling
- Missing value handling
- Outlier detection and treatment
- Scaling and normalization
- Principal Component Analysis (PCA)
- Feature selection methods
- Data quality assessment

---

### **Linear_Model** (Linear Regression & Statistical Inference)
**Purpose:** Development and analysis of linear regression models with focus on statistical inference, diagnostics, and model selection.

**Contents:**
- Simple and multiple linear regression implementations
- Model diagnostics and assumption checking
- Statistical tests and confidence intervals
- Model selection techniques
- Applications to real datasets

**Key Topics:**
- Simple linear regression theory
- Multiple regression and matrix formulation
- Ordinary Least Squares (OLS) estimation
- Residual analysis and diagnostics
- Homoscedasticity, normality, and independence assumptions
- Multicollinearity detection (VIF)
- Model selection (AIC, BIC, forward/backward selection)
- Hypothesis testing for coefficients
- Confidence intervals and prediction intervals
- Interaction terms and polynomial regression

---

### **Monte_Carlo** (Stochastic Simulation)
**Purpose:** Theory and applications of Monte Carlo methods for numerical integration, sampling, and uncertainty quantification.

**Contents:**
- Monte Carlo integration implementations
- Random sampling techniques
- Variance reduction methods
- Applications to real problems

**Key Topics:**
- Pseudo-random number generation
- Monte Carlo integration
- Importance sampling
- Stratified sampling
- Variance reduction techniques
- Law of large numbers and convergence
- Error estimation
- Applications to option pricing, financial modeling
- Risk analysis and sensitivity analysis

---

### **Numerical_Method** (Advanced Numerical Methods)
**Purpose:** Advanced computational techniques for solving differential equations, optimization problems, and large linear systems.

**Contents:**
- Implementations of advanced numerical solvers
- Comparisons of different algorithms
- Applications to realistic problems

**Key Topics:**
- Runge-Kutta methods and embedded schemes
- Stiff differential equations and implicit methods
- Multistep methods (Adams-Bashforth, Adams-Moulton)
- Finite element methods (FEM) basics
- Spectral methods
- Direct and iterative solvers for linear systems
- Sparse matrix techniques
- Preconditioners for iterative methods

---

### **Numerical_optimisation** (Optimization Algorithms)
**Purpose:** Optimization algorithms for unconstrained and constrained problems, with applications to machine learning and finance.

**Contents:**
- Gradient-based and gradient-free optimization methods
- Constrained optimization implementations
- Convergence analysis and practical considerations
- Real-world optimization problems

**Key Topics:**
- Unconstrained optimization: gradient descent, conjugate gradient, Newton's method
- Quasi-Newton methods (BFGS, L-BFGS)
- Constrained optimization: Lagrange multipliers, KKT conditions
- Penalty and barrier methods
- Trust region methods
- Line search and step size selection
- Convex optimization
- Heuristic methods (simulated annealing, genetic algorithms)
- Applications to machine learning (loss function optimization)

---

### **Portfolio_Management** (Portfolio Theory & Optimization)
**Purpose:** Modern portfolio theory, asset allocation strategies, risk measurement, and portfolio optimization techniques.

**Contents:**
- Portfolio construction and optimization
- Risk metrics calculation
- Efficient frontier analysis
- Asset allocation strategies
- Performance evaluation

**Key Topics:**
- Expected returns and covariance matrices
- Markowitz mean-variance optimization
- Efficient frontier calculation
- Capital Allocation Line (CAL) and Capital Market Line (CML)
- Sharpe ratio and other performance metrics
- Risk measures: variance, standard deviation, Value-at-Risk (VaR)
- Minimum variance portfolio
- Maximum Sharpe ratio portfolio
- Constraints and practical portfolio optimization
- Rebalancing strategies
- Performance attribution analysis

---

### **Statistical_learning** (Statistical Learning Methods)
**Purpose:** Classification and regression methods for supervised learning, with focus on model selection and generalization.

**Contents:**
- Notebooks implementing various learning algorithms
- Cross-validation and model selection techniques
- Performance evaluation and metrics
- Applications to classification and regression

**Key Topics:**
- Supervised learning framework
- Linear models for regression and classification
- Logistic regression
- Decision trees and tree-based models
- Ensemble methods: bagging, boosting, random forests
- Support Vector Machines (SVM)
- k-Nearest Neighbors (kNN)
- Dimensionality reduction in supervised learning
- Cross-validation and hyperparameter tuning
- Bias-variance tradeoff
- Learning curves and model complexity
- Feature importance and interpretation

---

## 📊 File Structure Summary

```
M1/
├── Analyse_de_données/
│   └── [EDA notebooks and data preprocessing]
├── Linear_Model/
│   └── [Regression analysis and diagnostics]
├── Monte_Carlo/
│   └── [Stochastic simulation implementations]
├── Numerical_Method/
│   └── [Advanced numerical solvers]
├── Numerical_optimisation/
│   └── [Optimization algorithm implementations]
├── Portfolio_Management/
│   └── [Portfolio theory and optimization]
├── Statistical_learning/
│   └── [Machine learning algorithm implementations]
└── README.md (this file)
```

---

## 🛠️ Technologies & Tools

| Tool | Purpose |
|------|---------|
| **Python 3** | Programming language |
| **pandas** | Data manipulation and analysis |
| **NumPy** | Numerical computing |
| **SciPy** | Scientific computing and optimization |
| **scikit-learn** | Machine learning algorithms |
| **Matplotlib** | Visualization |
| **Jupyter Notebook** | Interactive computational documents |

---

## 📚 Learning Path

**Recommended progression:**

1. **Foundation (Math):** Start with any linear algebra gaps from L3
2. **Data Preparation:** `Analyse_de_données` - Learn data handling
3. **Statistical Methods:** `Linear_Model` - Understand regression framework
4. **Computation:** `Numerical_Method` and `Numerical_optimisation` - Learn solver algorithms
5. **Applications:** 
   - `Portfolio_Management` - Finance application
   - `Statistical_learning` - Machine learning application
6. **Advanced:** `Monte_Carlo` - Advanced computational techniques

---

## 🚀 How to Use

1. **Install dependencies:**
   ```bash
   pip install pandas numpy scipy scikit-learn matplotlib jupyter
   ```

2. **Run notebooks:**
   ```bash
   jupyter notebook
   ```

3. **Typical workflow:**
   - Open notebook of interest
   - Read through theory and explanations
   - Execute code cells to see results
   - Modify code and experiment

---

## 📝 Notes

- Each course contains practical exercises (TP = Travaux Pratiques)
- Notebooks demonstrate concepts with real or realistic datasets
- Some exercises may reference course materials not included
- Code emphasizes clarity and understanding over production optimization
- Many notebooks serve as references for practical implementation
- Some code may be incomplete or exploratory in nature

---

**Academic Level:** Graduate (Master Year 1)  
**Last Updated:** November 30, 2026
