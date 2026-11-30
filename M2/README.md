# M2 - Second Year Master's (Master 2)

## Overview

Second-year Master's level courses representing advanced specialization in Data Science, Machine Learning, and Finance. This level focuses on cutting-edge techniques, real-world applications, and specialized topics in modern machine learning, deep learning, reinforcement learning, and advanced financial analysis.

**Academic Year:** 2025-2026  
**Level:** Graduate (Master Year 2)  
**Primary Technologies:** Python (TensorFlow, PyTorch, scikit-learn), R (ggplot2, tidyverse), Jupyter Notebooks

---

## 📂 Directory Structure & Contents

### **Deep_learning**
**Purpose:** Neural networks, convolutional neural networks (CNNs), recurrent neural networks (RNNs), attention mechanisms, and applications to computer vision and natural language processing.

**Contents:**
- Deep learning implementations and theory
- Neural network architectures and training
- CNN applications
- RNN and sequence modeling
- Attention and transformer concepts

**Key Topics:**
- Neural network fundamentals and backpropagation
- Activation functions and layer types
- Optimization and training techniques
- Regularization methods (dropout, batch normalization)
- Convolutional Neural Networks (CNNs):
  - Convolution, pooling, fully connected layers
  - Architecture design (VGG, ResNet, etc.)
  - Transfer learning
  - Applications to image classification and detection
- Recurrent Neural Networks (RNNs):
  - LSTM and GRU cells
  - Sequence-to-sequence models
  - Applications to text and time series
- Attention mechanisms and transformers
- GANs (Generative Adversarial Networks) basics
- Autoencoders and unsupervised learning

**Technologies:** TensorFlow/Keras or PyTorch, Jupyter Notebook

---

### **Enjeux_Climatique** (Climate Change & Environmental Issues)
**Purpose:** Data analysis and modeling of climate systems, environmental data processing, climate change impacts, and sustainable development applications.

**Contents:**
- Climate datasets exploration and analysis
- Time series analysis of climate data
- Environmental indicators and metrics
- Climate modeling and prediction
- Policy and sustainability analysis

**Key Topics:**
- Climate data sources and preprocessing
- Time series analysis (trends, seasonality, autocorrelation)
- Climate indicators (temperature, precipitation, CO2)
- Global Circulation Models (GCM) data
- Paleoclimate data analysis
- Climate impact assessment
- Mitigation and adaptation strategies
- Renewable energy data analysis
- Carbon footprint analysis
- SDG (Sustainable Development Goals) metrics
- Environmental reporting and dashboards

**Technologies:** Python (pandas, numpy, matplotlib, xarray), Jupyter Notebook

---

### **Machine_learning_1** (Machine Learning Fundamentals & Applications)
**Purpose:** Comprehensive machine learning pipeline from data preparation through deployment, with practical business applications and case studies.

**Contents:**

#### **TP1/** - Main Machine Learning Practical Work
Complete end-to-end machine learning project workflow:

**Files:**
- `2026_TP_1_M2_ISF.ipynb` - Full ML workflow notebook
  - Data exploration and preprocessing
  - Feature engineering and selection
  - Model training and evaluation
  - Hyperparameter tuning
  - Ensemble methods
  - Business interpretation and insights
  
- `2026-M2_ISF_Cours_1_ADD.pdf` - Course materials, instructions, and theoretical background

- `base_modelisation_2025.csv` - **Data file** (excluded from git)
  - Main training dataset for the exercises
  - Contains features and target variable
  - Used for model development and validation

**Key Topics Covered:**
- Problem definition and data understanding
- Exploratory Data Analysis (EDA)
- Data cleaning and preprocessing
- Feature engineering techniques
- Handling imbalanced data
- Model selection framework
- Supervised learning models:
  - Linear models (linear/logistic regression)
  - Decision trees and random forests
  - Gradient boosting (XGBoost, LightGBM)
  - Support Vector Machines
  - Ensemble methods
- Cross-validation strategies
- Hyperparameter optimization
- Model evaluation metrics:
  - Regression: MAE, RMSE, R²
  - Classification: accuracy, precision, recall, F1, AUC-ROC
- Business case applications
- Model interpretation (SHAP values, feature importance)

**Technologies:** Python (scikit-learn, pandas, numpy, matplotlib, seaborn), Jupyter Notebook

**Course Code:** M2 ISF (Information, Systèmes, Finances)

---

### **Portfolio_management** (Advanced Portfolio Management)
**Purpose:** Advanced portfolio optimization, risk management, factor models, performance attribution, and algorithmic trading strategies.

**Contents:**

#### **TP1/** - Portfolio Optimization and Risk Management

**Files:**
- `TP_1.ipynb` - Portfolio optimization practical exercises
  - Portfolio construction and rebalancing
  - Risk metrics calculation
  - Optimization algorithms
  - Backtesting strategies
  - Performance analysis
  
- `close_cac40_historical.csv` - **Data file** (excluded from git)
  - Historical CAC 40 index closing prices
  - Time series from multiple years
  - Used for portfolio analysis and backtesting
  
- `portef_v3_4_2_incomplete.py` - Portfolio model implementation
  - Incomplete portfolio management system
  - Framework for further development
  - Modular structure for extensions
  - Base classes and utilities

**Key Topics Covered:**
- Advanced Markowitz optimization
- Risk factor models (single factor, multi-factor)
- Black-Litterman model
- Risk budgeting and contribution
- Value-at-Risk (VaR) and Conditional VaR (CVaR)
- Stress testing and scenario analysis
- Portfolio rebalancing strategies
- Transaction costs and market impact modeling
- Performance attribution (Brinson-Fachler)
- Algorithmic trading:
  - Strategy backtesting framework
  - Walk-forward analysis
  - Out-of-sample testing
  - Sharpe ratio optimization
- Risk management practices
- Portfolio constraints and practical implementation

**Technologies:** Python (NumPy, pandas, SciPy, scikit-learn), Jupyter Notebook

---

### **Reinforcement_learning** (Reinforcement Learning Algorithms)
**Purpose:** Markov Decision Processes, Q-learning, policy gradient methods, actor-critic algorithms, and applications to game playing and control systems.

**Contents:**
- RL fundamentals and MDP framework
- Value iteration and policy iteration
- Q-learning implementations
- Policy gradient methods
- Actor-critic algorithms
- Applications and experiments

**Key Topics:**
- Markov Decision Process (MDP) framework
- States, actions, rewards, and transitions
- Bellman equations
- Value functions and policy functions
- Dynamic programming approaches
- Model-free learning:
  - Q-learning and temporal difference (TD) learning
  - SARSA and expected SARSA
  - Function approximation
- Policy optimization:
  - Policy gradient methods (REINFORCE)
  - Actor-critic methods
  - Proximal Policy Optimization (PPO)
  - Trust Region Policy Optimization (TRPO)
- Exploration vs exploitation tradeoff
- Applications:
  - Game playing (Atari, Go)
  - Robot control
  - Autonomous navigation
  - Resource management
- Practical considerations and hyperparameter tuning

**Technologies:** Python (NumPy, TensorFlow/PyTorch), Jupyter Notebook, Optional: OpenAI Gym

---

### **Stat_Learn** (Statistical Learning - Advanced)
**Purpose:** Advanced statistical learning theory including kernel methods, support vector machines, regularization techniques, and theoretical foundations of machine learning.

**Contents:**
- Kernel methods theory and implementation
- Support Vector Machines (SVM)
- Regularization approaches
- Statistical learning theory
- Dimension reduction techniques
- Advanced ensemble methods

**Key Topics:**
- Kernel methods and kernel tricks
- Positive definite kernels
- Kernel ridge regression
- Support Vector Machines (SVM):
  - Linear and non-linear SVM
  - Soft margin and hard margin
  - Kernel selection
  - Multi-class SVM
- Regularization:
  - Ridge regression (L2)
  - LASSO (L1)
  - Elastic Net
  - Regularization path algorithms
- Statistical learning theory:
  - VC dimension
  - Rademacher complexity
  - Generalization bounds
  - Concentration inequalities
- Dimension reduction:
  - Principal Component Analysis (PCA)
  - Partial Least Squares (PLS)
  - Feature selection
- Advanced ensembles:
  - Boosting theory
  - Bagging and stochastic models
  - Stacked generalization

**Technologies:** Python (scikit-learn, pandas, numpy), Jupyter Notebook

---

### **Visualisation_R** (Data Visualization with R)
**Purpose:** Professional data visualization using R and ggplot2, creating publication-quality graphics, interactive visualizations, and web dashboards.

**Contents:**

#### **tp1/** - Introduction to ggplot2 and Grammar of Graphics

**Files:**
- `3-td_ggplot2---enonce.html` - Exercise instructions (compiled HTML)
- `3-td_ggplot2 - enonce.Rmd` - R Markdown source (editable)
- `tp1.Rproj` - RStudio project file
- `style.css` - Custom styling for HTML output
- `manchot.png` - Example visualization (reference image)
- `data/datafreMPTL.RData` - **Data file** (excluded from git)
  - R data object with exercise dataset

**Topics:**
- Grammar of graphics principles (Wilkinson)
- ggplot2 fundamentals
- Aesthetic mappings (aes)
- Geometric layers (geom_point, geom_line, geom_bar, etc.)
- Statistical layers and transformations
- Coordinate systems and scales
- Faceting for multi-panel plots
- Themes and customization
- Color palettes and scales
- Publication-quality figures
- Common plot types:
  - Scatter plots
  - Line plots and time series
  - Histograms and distributions
  - Bar plots and grouped data
  - Box plots
  - Heat maps

#### **tp2/** - Advanced Graphics and Spatial Visualization

**Files:**
- `4-td_graphiques---enonce.html` - Advanced exercise instructions
- `4-td_graphiques - enonce.Rmd` - R Markdown source
- `tp2.Rproj` - RStudio project file
- `style.css` - Styling configuration
- **data/** directory (excluded from git):
  - `accidentsVelo.csv` - Bicycle accident statistics in France
    - Geographic locations
    - Time and severity data
    - Used for geographic visualization
  - `departements-francais.xlsx` - French administrative regions
    - Geographic boundaries and identifiers
    - Used for choropleth maps
  - `accidents-velos-schema.json` - Data schema
  - `accidents-velos-tableschema.json` - Detailed schema
  - `description-des-bases-de-donnees-annuelles-2021.pdf` - Database documentation

**Topics:**
- Geographic visualization
- Choropleths and heat maps
- Spatial data handling
- Interactive visualization elements
- Combining multiple data sources
- Complex data transformations with dplyr
- Annotation and labeling
- Multi-layer compositions
- Advanced color techniques
- Animation basics
- Real-world dataset integration

#### **tp3/** - Interactive Visualizations and Shiny Applications

**Files:**
- `5-exemple_markdown.html` - Markdown example output
- `5-exemple_markdown.Rmd` - R Markdown source
- `tp3.Rproj` - RStudio project file
- `style.css` - Styling
- **sh-first_app/app.R** - Basic Shiny application
  - Simple interactive dashboard
  - User input and reactive outputs
  - Foundational Shiny patterns
- **sh-black_scholes/app-enonce.R** - Black-Scholes calculator (exercise version)
  - Financial application example
  - Input controls for option pricing
  - Real-time calculations
  - Educational tool for finance students

**Topics:**
- Shiny framework basics
- Reactive programming
- UI components (inputs, outputs)
- Server logic
- Rendering functions
- Event handling
- Dynamic content
- Layouts and navigation
- Styling Shiny apps
- Deployment considerations
- Financial calculation applications

**Technologies:** R, RStudio, ggplot2, dplyr, tidyverse, Shiny

---

## 📊 File Structure Summary

```
M2/
├── README.md (this file)
├── .gitignore
│
├── Deep_learning/
│   └── [Neural network implementations and theory]
│
├── Enjeux_Climatique/
│   └── [Climate data analysis and modeling]
│
├── Machine_learning_1/
│   ├── README.md
│   ├── .gitignore
│   └── TP1/
│       ├── 2026_TP_1_M2_ISF.ipynb
│       ├── 2026-M2_ISF_Cours_1_ADD.pdf
│       └── base_modelisation_2025.csv (excluded)
│
├── Portfolio_management/
│   ├── README.md
│   ├── .gitignore
│   └── TP1/
│       ├── TP_1.ipynb
│       ├── portef_v3_4_2_incomplete.py
│       └── close_cac40_historical.csv (excluded)
│
├── Reinforcement_learning/
│   └── [RL algorithm implementations]
│
├── Stat_Learn/
│   └── [Advanced statistical learning methods]
│
└── Visualisation_R/
    ├── README.md
    ├── .gitignore
    ├── tp1/
    │   ├── 3-td_ggplot2---enonce.html
    │   ├── 3-td_ggplot2 - enonce.Rmd
    │   ├── tp1.Rproj
    │   ├── style.css
    │   ├── manchot.png
    │   └── data/ (excluded)
    │
    ├── tp2/
    │   ├── 4-td_graphiques---enonce.html
    │   ├── 4-td_graphiques - enonce.Rmd
    │   ├── tp2.Rproj
    │   ├── style.css
    │   └── data/ (excluded)
    │
    └── tp3/
        ├── 5-exemple_markdown.html
        ├── 5-exemple_markdown.Rmd
        ├── tp3.Rproj
        ├── style.css
        ├── sh-first_app/
        │   └── app.R
        └── sh-black_scholes/
            └── app-enonce.R
```

---

## 🛠️ Technologies & Tools

### Python Stack
| Tool | Purpose |
|------|---------|
| **TensorFlow/Keras** | Deep learning framework |
| **PyTorch** | Alternative deep learning framework |
| **scikit-learn** | Machine learning algorithms |
| **pandas** | Data manipulation |
| **NumPy** | Numerical computing |
| **SciPy** | Scientific computing |
| **Matplotlib/Seaborn** | Visualization |
| **Jupyter Notebook** | Interactive code environment |

### R Stack
| Tool | Purpose |
|------|---------|
| **ggplot2** | Data visualization (grammar of graphics) |
| **dplyr** | Data manipulation |
| **tidyverse** | Collection of R packages for data science |
| **Shiny** | Interactive web applications |
| **RStudio** | IDE for R |

---

## 📚 Curriculum Structure

**Prerequisites:**
- Solid understanding of L3 mathematical foundations
- Practical experience with M1 techniques
- Familiarity with Python and/or R

**Specialization Paths:**

1. **Machine Learning Path:**
   - Machine_learning_1 → Stat_Learn → Deep_learning

2. **Finance Path:**
   - Portfolio_management → Machine_learning_1 (applications)

3. **Visualization & Communication Path:**
   - Visualisation_R → Machine_learning_1 (dashboard creation)

4. **Advanced Methods Path:**
   - Reinforcement_learning → Deep_learning (combination)

---

## 🚀 How to Use

### Python Notebooks
1. Install dependencies:
   ```bash
   pip install tensorflow pytorch scikit-learn pandas numpy scipy matplotlib jupyter
   ```

2. Run Jupyter:
   ```bash
   jupyter notebook
   ```

### R Projects
1. Install R and RStudio
2. Open `.Rproj` file in RStudio
3. Install packages (RStudio will prompt):
   ```r
   install.packages(c("ggplot2", "dplyr", "tidyverse", "shiny"))
   ```

### Running Shiny Apps
```r
shiny::runApp("path/to/app.R")
```

---

## 📝 Notes

- All exercises are in English (except original French course materials)
- TP stands for "Travaux Pratiques" (Practical Work)
- Courses use real-world datasets where possible
- Code demonstrates concepts with practical implementations
- Some exercises may reference external datasets (excluded from git for privacy)
- Material assumes strong mathematical and programming background
- Code focuses on clarity and understanding with practical best practices
- Many notebooks are reference implementations for further study

---

## 🎯 Learning Outcomes

By completing M2 level coursework, you will:
- Master advanced machine learning and deep learning techniques
- Understand statistical learning theory and its practical applications
- Develop portfolio management and financial analysis skills
- Create professional data visualizations
- Apply reinforcement learning to complex problems
- Understand climate and environmental data analysis
- Implement and deploy machine learning solutions

---

**Academic Level:** Graduate (Master Year 2 - Specialization)  
**Last Updated:** November 30, 2026
