# M1_bis - Alternative/Supplementary Master 1 Courses

## Overview

Specialized elective courses taken during the first year of Master's studies. These represent deeper dives into specific areas of interest, offering advanced techniques and applications in statistical modeling, advanced simulation, and sophisticated portfolio analysis.

**Academic Year:** 2025 (Concurrent with M1)  
**Level:** Graduate (Master Year 1 - Specialized)  
**Primary Technologies:** Python (statsmodels, scikit-learn, NumPy), Jupyter Notebooks

---

## 📂 Directory Structure & Contents

### **GLM** (Generalized Linear Models)
**Purpose:** Extension of linear regression to non-normal response distributions and categorical data, including logistic and Poisson regression with diagnostic techniques.

**Contents:**
- Notebooks implementing GLM theory and applications
- Logistic regression for binary classification
- Multinomial regression for multi-class problems
- Poisson regression for count data
- Model diagnostics and goodness-of-fit testing

**Key Topics:**
- Exponential family of distributions
- Link functions and linear predictors
- Maximum likelihood estimation in GLM
- Logistic regression theory and applications
- Odds ratios and interpretation
- Multinomial logistic regression
- Poisson regression for count data
- Negative binomial regression
- Overdispersion detection and handling
- Model diagnostics: residual plots, influence diagnostics
- Goodness-of-fit tests
- Deviance and model comparison
- Classification metrics (AUC, precision, recall)
- Applications to real datasets

**Technologies:**
- Python (statsmodels, scikit-learn)
- Jupyter Notebook

---

### **Monte_Carlo** (Advanced Monte Carlo Methods)
**Purpose:** Advanced stochastic simulation techniques beyond basic Monte Carlo, focusing on Markov Chain Monte Carlo and Bayesian inference.

**Contents:**
- MCMC algorithm implementations
- Markov chains and stationary distributions
- Metropolis-Hastings algorithm
- Gibbs sampling
- Bayesian inference examples
- Convergence diagnostics

**Key Topics:**
- Markov chains and properties
- Markov Chain Monte Carlo (MCMC) fundamentals
- Metropolis-Hastings algorithm
- Gibbs sampling
- Hamiltonian Monte Carlo (HMC)
- Burn-in and convergence diagnostics (trace plots, autocorrelation)
- Effective sample size
- Bayesian inference framework
- Prior and posterior distributions
- Posterior inference and credible intervals
- Model comparison using Bayes factors
- Applications to hierarchical models
- Variance reduction techniques for MCMC
- Parallel tempering

**Technologies:**
- Python (NumPy, SciPy)
- Optional: PyMC3 or Stan for probabilistic programming

---

### **Portfolio** (Advanced Portfolio Analysis)
**Purpose:** Sophisticated portfolio theory extending basic Markowitz optimization, including factor models, risk management, and trading strategies.

**Contents:**
- Advanced portfolio optimization techniques
- Factor model implementations
- Risk management and hedging strategies
- Algorithmic trading strategy development
- Performance analysis and attribution

**Key Topics:**
- Review of basic portfolio theory (from M1)
- Factor models: CAPM, Fama-French, APT
- Multi-factor portfolio optimization
- Risk budgeting and contribution
- Black-Litterman model
- Portfolio constraints and practical implementation
- Transaction costs and market impact
- Dynamic portfolio rebalancing strategies
- Value-at-Risk (VaR) and Conditional VaR (CVaR)
- Stress testing and scenario analysis
- Diversification metrics
- Correlation and covariance estimation
- Mean-variance efficiency in practice
- Algorithmic trading strategy backtesting
- Performance attribution: Brinson-Fachler analysis
- Risk factors decomposition
- Hedge strategies and options

**Technologies:**
- Python (NumPy, pandas, scikit-learn)
- Jupyter Notebook

---

## 📊 File Structure Summary

```
M1_bis/
├── GLM/
│   └── [GLM implementations and applications]
├── Monte_Carlo/
│   └── [MCMC and advanced simulation]
├── Portfolio/
│   └── [Advanced portfolio techniques]
└── README.md (this file)
```

---

## 🛠️ Technologies & Tools

| Tool | Purpose |
|------|---------|
| **Python 3** | Programming language |
| **NumPy** | Numerical computing |
| **SciPy** | Scientific computing and statistics |
| **pandas** | Data manipulation |
| **scikit-learn** | Machine learning and statistical models |
| **statsmodels** | Statistical modeling and GLM |
| **Matplotlib** | Visualization |
| **Jupyter Notebook** | Interactive computational documents |

---

## 🎓 Relationship to M1

These M1_bis courses are **specialized alternatives** to or **complements of** M1 courses:

| M1_bis Course | Relates to M1 Courses | Purpose |
|---------------|----------------------|---------|
| **GLM** | Linear_Model | Extends linear regression to non-normal data and classification |
| **Monte_Carlo** | Numerical_optimisation, Statistical_learning | Advanced computational methods for Bayesian inference |
| **Portfolio** | Portfolio_Management | Sophisticated extensions to basic portfolio optimization |

---

## 🚀 How to Use

1. **Install dependencies:**
   ```bash
   pip install numpy scipy pandas scikit-learn statsmodels matplotlib jupyter
   ```

2. **Optional for advanced features:**
   ```bash
   pip install pymc3  # For probabilistic programming (Monte_Carlo)
   ```

3. **Run notebooks:**
   ```bash
   jupyter notebook
   ```

4. **Recommended learning path:**
   - **For GLM:** Prerequisites from `M1/Linear_Model`
   - **For Monte_Carlo:** Prerequisites from `M1/Numerical_optimisation`
   - **For Portfolio:** Prerequisites from `M1/Portfolio_Management`

---

## 📚 Deeper Dive Topics

These courses assume solid understanding of:
- Basic probability and statistics (from L3)
- Optimization algorithms (from M1)
- Statistical modeling fundamentals (from M1)
- Financial concepts (for Portfolio course)

They provide:
- Theoretical depth beyond M1 courses
- More complex real-world applications
- Advanced computational techniques
- Practical implementation considerations

---

## 📝 Notes

- Each course contains practical exercises and applications
- Code demonstrates advanced techniques and best practices
- Notebooks include both theory and implementation
- Some exercises may require external datasets (excluded from git)
- Material assumes strong mathematical background from L3 and M1
- Code focuses on correctness and interpretability
- Some notebooks may contain exploratory or incomplete analyses

---

**Academic Level:** Graduate (Master Year 1 - Specialized)  
**Last Updated:** November 30, 2026
