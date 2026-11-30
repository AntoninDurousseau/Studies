# Studies Archive

A comprehensive collection of academic coursework and practical exercises from my studies in Mathematics, Statistics, Machine Learning, and Data Science. This repository documents my journey from foundational mathematics (L3) through advanced specialization (M2) in data science and machine learning.

## 📚 Repository Overview

The repository is organized by academic level, with each level containing specialized courses:

```
Studies/
├── L3/                    # Year 3 (Licence) - Foundational Mathematics & Statistics
├── M1/                    # Year 1 Master - Intermediate Applied Mathematics & Finance
├── M1_bis/                # Alternative/Supplementary M1 Courses
└── M2/                    # Year 2 Master - Advanced Data Science & Machine Learning
```

---

## 📖 Directory Structure & Contents

### **L3** - Third Year (Licence 3)
**Purpose:** Foundational mathematics and statistics courses providing essential theoretical background.

**Subdirectories & Contents:**

| Course | Purpose | Files |
|--------|---------|-------|
| **Analyse_matricielle** | Linear algebra, matrix theory, eigenvalues, systems of equations | TP notebooks with mathematical implementations |
| **Analyse_multidimensionnelle** | Multivariable calculus, partial derivatives, optimization theory | Exercise notebooks with proofs and calculations |
| **EDO** | Ordinary differential equations, numerical integration methods | TP1-TP3: Euler methods, Lotka-Volterra systems, numerical schemes |
| **Equations_aux_dérivées_partielles** | Partial differential equations, wave/heat equations, finite differences | PDE solvers and numerical analysis implementations |
| **Méthode_numérique** | Numerical analysis, interpolation, root finding, integration | Algorithm implementations and comparisons |
| **Probabilité** | Probability theory, distributions, limit theorems | TP1-TP5: Practical probability exercises |
| **Statistique** | Descriptive statistics, hypothesis testing, confidence intervals | TP1 and related statistical analysis |

**Technologies:** Python (NumPy, SciPy, Matplotlib), Jupyter Notebooks

---

### **M1** - First Year Master's (Master 1)
**Purpose:** Intermediate-level courses bridging pure mathematics with practical applications in data analysis and finance.

**Subdirectories & Contents:**

| Course | Purpose | Files |
|--------|---------|-------|
| **Analyse_de_données** | Exploratory data analysis, dimensionality reduction, preprocessing | Data analysis workflows and EDA implementations |
| **Linear_Model** | Linear regression, multiple regression, model diagnostics | Regression models and statistical inference |
| **Monte_Carlo** | Stochastic simulation, random sampling, variance reduction | Simulation implementations and applications |
| **Numerical_Method** | Advanced numerical methods for differential equations, optimization | Solver implementations and comparisons |
| **Numerical_optimisation** | Optimization algorithms: gradient descent, Newton's method, constraints | Algorithm implementations with convergence analysis |
| **Portfolio_Management** | Modern portfolio theory, Markowitz optimization, risk metrics | Portfolio analysis and optimization code |
| **Statistical_learning** | Supervised learning methods, classification, ensemble methods | ML algorithms and cross-validation implementations |

**Technologies:** Python (scikit-learn, pandas, NumPy), Jupyter Notebooks

---

### **M1_bis** - Alternative/Supplementary Courses
**Purpose:** Specialized topics and deeper dives into specific areas of interest during Master 1.

**Subdirectories & Contents:**

| Course | Purpose | Files |
|--------|---------|-------|
| **GLM** | Generalized Linear Models, logistic regression, Poisson regression | Advanced regression implementations |
| **Monte_Carlo** | Advanced Monte Carlo techniques, MCMC, Bayesian inference | Advanced stochastic methods |
| **Portfolio** | Advanced portfolio theory, factor models, trading strategies | Sophisticated portfolio analysis |

**Technologies:** Python (statsmodels, scikit-learn), Jupyter Notebooks

---

### **M2** - Second Year Master's (Master 2)
**Purpose:** Advanced specialization in Data Science, Machine Learning, and Finance. Cutting-edge techniques applied to real-world problems.

**Subdirectories & Contents:**

| Course | Subdirectories | Purpose |
|--------|-----------------|---------|
| **Deep_learning** | - | Neural networks, CNNs, RNNs, attention mechanisms, computer vision |
| **Enjeux_Climatique** | - | Climate change data analysis, climate modeling, environmental applications |
| **Machine_learning_1** | TP1/ | Complete ML pipeline: data preprocessing, feature engineering, model selection, hyperparameter tuning; includes practical datasets and business cases |
| **Portfolio_management** | TP1/ | Advanced portfolio optimization, risk management, factor models, performance attribution |
| **Reinforcement_learning** | - | MDPs, Q-learning, policy gradients, actor-critic algorithms, game playing |
| **Stat_Learn** | - | Statistical learning theory, kernel methods, SVMs, regularization techniques |
| **Visualisation_R** | tp1/, tp2/, tp3/ | Data visualization with R and ggplot2; publication-quality graphics and interactive dashboards |

**Key M2 Courses with Detailed Structure:**

#### Machine_learning_1
- **TP1/**: Main machine learning practical work
  - `2026_TP_1_M2_ISF.ipynb` - Full ML workflow notebook
  - `2026-M2_ISF_Cours_1_ADD.pdf` - Course materials and instructions
  - Data files (excluded from git): `base_modelisation_2025.csv`

#### Portfolio_management
- **TP1/**: Portfolio optimization practical exercises
  - `TP_1.ipynb` - Portfolio analysis and optimization
  - Data files (excluded from git): `close_cac40_historical.csv` (CAC 40 historical data)
  - `portef_v3_4_2_incomplete.py` - Portfolio model (incomplete for further development)

#### Visualisation_R
- **tp1/**: Introduction to ggplot2
  - `3-td_ggplot2---enonce.html` - Exercise instructions
  - `3-td_ggplot2 - enonce.Rmd` - R Markdown source
  - `tp1.Rproj` - RStudio project file
  - Data: `data/datafreMPTL.RData` (excluded from git)
  
- **tp2/**: Advanced graphics and spatial visualization
  - `4-td_graphiques---enonce.html` - Advanced exercise instructions
  - `4-td_graphiques - enonce.Rmd` - R Markdown source
  - `tp2.Rproj` - RStudio project file
  - Data directory (excluded from git):
    - `accidentsVelo.csv` - Bicycle accident statistics
    - `departements-francais.xlsx` - French administrative regions
    - `accidents-velos-*.json` - Schema and metadata files
    - `description-des-bases-de-donnees-annuelles-2021.pdf` - Database descriptions
  
- **tp3/**: Interactive visualizations and Shiny apps
  - `5-exemple_markdown.html` - Markdown example
  - `5-exemple_markdown.Rmd` - R Markdown source
  - `tp3.Rproj` - RStudio project file
  - Shiny apps:
    - `sh-first_app/app.R` - Basic Shiny application
    - `sh-black_scholes/app-enonce.R` - Black-Scholes calculator (exercise version)

**Technologies:** 
- Python: TensorFlow, PyTorch, scikit-learn, pandas, NumPy
- R: ggplot2, dplyr, tidyverse, Shiny
- Jupyter Notebooks, RStudio projects

---

## 📁 File Types Explained

### Common File Extensions

| Extension | Type | Purpose |
|-----------|------|---------|
| `.ipynb` | Jupyter Notebook | Interactive Python/R code with markdown documentation and outputs |
| `.Rmd` | R Markdown | R code with markdown documentation (compiled to HTML/PDF) |
| `.html` | Web Document | Exercise instructions and compiled output |
| `.py` | Python Script | Standalone Python implementations and utilities |
| `.R` | R Script | Standalone R implementations and Shiny apps |
| `.csv` | Data (Excluded) | Tabular data for analysis |
| `.xlsx` | Data (Excluded) | Excel spreadsheets with data |
| `.RData` | R Data (Excluded) | R workspace objects and data |
| `.Rproj` | RStudio Project | Project configuration (not committed) |

---

## 🚫 Data Privacy & Git Configuration

**Important:** Data files are excluded from version control for privacy and performance reasons.

### Excluded File Types:
- **Data files:** `*.csv`, `*.xlsx`, `*.xls`, `*.RData`, `*.rds`, `*.pkl`, `*.pickle`
- **IDE caches:** `.Rproj.user/`, `__pycache__/`, `.ipynb_checkpoints/`, `.vscode/`, `.idea/`
- **Large archives:** `*.zip`, `*.tar.gz`, `*.rar`
- **Temporary files:** `*.tmp`, `*.temp`, `*.log`, `*~`, `*.swp`
- **OS files:** `.DS_Store`, `Thumbs.db`

See `.gitignore` for complete list.

---

## 🛠️ Technologies & Tools Used

### Languages & Frameworks
- **Python**: scikit-learn, pandas, NumPy, SciPy, matplotlib, seaborn, TensorFlow, PyTorch
- **R**: ggplot2, dplyr, tidyverse, Shiny, ggplot2
- **Jupyter Notebooks**: Interactive computational documents
- **R Markdown**: Reproducible research documents
- **Statistics**: Statsmodels, scipy.stats

### Development Environments
- Jupyter Lab/Notebook for Python
- RStudio for R
- VS Code for general development

---

## 📚 How to Use This Repository

1. **For Python notebooks (.ipynb):**
   - Install dependencies: `pip install -r requirements.txt` (if present)
   - Open with: `jupyter notebook` or `jupyter lab`

2. **For R projects (.Rmd, .R):**
   - Install R and RStudio
   - Open `.Rproj` file in RStudio
   - Install packages as needed (usually prompted automatically)

3. **For learning:**
   - Start with L3 for foundational concepts
   - Progress to M1 for applications
   - M2 contains advanced specialized work

---

## 📝 Notes

- This is a personal academic archive documenting coursework from 2024-2026
- Each course contains practical exercises (TP = Travaux Pratiques in French)
- Code demonstrates application of theoretical concepts to real datasets
- Data files are excluded but notebooks document their structure and usage
- Some notebooks may be incomplete or contain exploratory analysis

---

**Last Updated:** November 30, 2026
