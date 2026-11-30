# L3 - Third Year (Licence 3)

## Overview

Third-year university courses (Licence 3) covering foundational mathematics, probability, and statistics. This level provides essential theoretical background needed for advanced studies in data science and machine learning.

**Academic Year:** 2024-2025  
**Level:** Undergraduate (Year 3)  
**Primary Technologies:** Python (NumPy, SciPy), Jupyter Notebooks

---

## 📂 Directory Structure & Contents

### **Analyse_matricielle** (Linear Algebra & Matrix Analysis)
**Purpose:** Linear algebra theory, matrix operations, eigenvalue problems, and applications to solving systems of equations.

**Contents:**
- Jupyter notebooks with mathematical implementations
- Exercises on matrix properties, determinants, eigenvalues/eigenvectors
- Applications to linear transformations and system solving

**Key Topics:**
- Vector and matrix operations
- Matrix decomposition (LU, QR, SVD)
- Eigenvalue and eigenvector computation
- Rank and basis concepts
- Applications to solving Ax = b systems

---

### **Analyse_multidimensionnelle** (Multidimensional Analysis)
**Purpose:** Extension of single-variable calculus to multiple dimensions, including optimization and differential geometry.

**Contents:**
- Notebooks covering multivariable calculus
- Partial derivatives, gradients, and Jacobians
- Optimization techniques and constrained optimization
- Applications to real-world problems

**Key Topics:**
- Partial derivatives and directional derivatives
- Gradient and divergence
- Hessian matrices and curvature
- Constrained optimization (Lagrange multipliers)
- Introduction to manifolds and differential geometry

---

### **EDO** (Équations Différentielles Ordinaires - Ordinary Differential Equations)
**Purpose:** Theory and numerical methods for solving ordinary differential equations (ODEs).

**Contents:**
- **TP1 - Representation and Euler Methods**
  - `TP1_representationEDO_EulerExp.ipynb` - Euler's method implementations
  - Solving first and second-order ODEs
  - Explicit and implicit Euler schemes
  
- **TP2 - Lotka-Volterra Systems**
  - `TP2_systemes_LV.ipynb` - Predator-prey models
  - Systems of coupled ODEs
  - Phase plane analysis and stability
  
- **TP3 - Numerical Schemes**
  - `TP3_schemas_numeriques_A_DUROUSSEAU (1).ipynb` - Comparison of numerical schemes
  - Runge-Kutta methods
  - Stability and convergence analysis
  - Error analysis and adaptive step sizing

**Key Topics:**
- First and second-order ODEs
- Euler's method and improvements
- Runge-Kutta methods (RK2, RK4)
- Systems of ODEs
- Stability, convergence, and error analysis
- Applications to predator-prey systems (Lotka-Volterra)

---

### **Equations_aux_dérivées_partielles** (Partial Differential Equations)
**Purpose:** Theory and numerical methods for solving partial differential equations (PDEs).

**Contents:**
- Notebooks implementing numerical PDE solvers
- Finite difference methods for spatial discretization
- Time integration schemes

**Key Topics:**
- Classification of PDEs (hyperbolic, parabolic, elliptic)
- Wave equation and solutions
- Heat equation and diffusion
- Poisson equation and boundary value problems
- Finite difference discretization
- Stability and convergence (CFL conditions)
- Explicit and implicit schemes

---

### **Méthode_numérique** (Numerical Methods)
**Purpose:** Comprehensive course in numerical analysis covering interpolation, root finding, integration, and linear system solving.

**Contents:**
- Notebooks implementing core numerical algorithms
- Comparisons of different methods
- Error analysis and convergence studies

**Key Topics:**
- Polynomial interpolation (Lagrange, Newton)
- Root finding methods (bisection, Newton-Raphson, secant method)
- Numerical integration (trapezoidal rule, Simpson's rule, Gaussian quadrature)
- Solving linear systems (Gaussian elimination, LU decomposition)
- Eigenvalue problems
- Nonlinear equations and optimization

---

### **Probabilité** (Probability Theory)
**Purpose:** Foundational probability theory including random variables, distributions, and limit theorems.

**Contents:**
- **TP1 to TP5**: Five practical exercises covering probability concepts
  - `TP1.ipynb` - Introduction to probability and combinatorics
  - `TP2.ipynb` - Random variables and distributions
  - `TP3.ipynb` - Joint distributions and independence
  - `TP4.ipynb` - Limit theorems and convergence
  - `TP5.ipynb` - Applications and simulations

**Key Topics:**
- Probability spaces and events
- Random variables (discrete and continuous)
- Common distributions (uniform, normal, exponential, Poisson, binomial)
- Expectation, variance, covariance
- Conditional probability and independence
- Law of large numbers
- Central limit theorem
- Stochastic processes basics

---

### **Statistique** (Statistics)
**Purpose:** Descriptive and inferential statistics, hypothesis testing, and estimation theory.

**Contents:**
- **TP1** and related practical exercises
  - Data exploration and descriptive statistics
  - Hypothesis testing
  - Confidence intervals
  - Regression basics

**Key Topics:**
- Descriptive statistics (mean, variance, quantiles)
- Sample and population concepts
- Point estimation and properties of estimators
- Confidence intervals and interval estimation
- Hypothesis testing (Type I/II errors, p-values)
- Parametric and non-parametric tests
- Introduction to linear regression
- Maximum likelihood estimation

---

## 📊 File Structure Summary

```
L3/
├── Analyse_matricielle/
│   └── [Jupyter notebooks with matrix operations]
├── Analyse_multidimensionnelle/
│   └── [Notebooks on multivariable calculus]
├── EDO/
│   ├── TP1_representationEDO_EulerExp.ipynb
│   ├── TP2_systemes_LV.ipynb
│   └── TP3_schemas_numeriques_A_DUROUSSEAU.ipynb
├── Equations_aux_dérivées_partielles/
│   └── [PDE solver implementations]
├── Méthode_numérique/
│   └── [Numerical algorithm implementations]
├── Probabilité/
│   ├── TP1.ipynb
│   ├── TP2.ipynb
│   ├── TP3.ipynb
│   ├── TP4.ipynb
│   └── TP5.ipynb
├── Statistique/
│   ├── TP1.ipynb
│   └── [Additional statistical exercises]
└── README.md (this file)
```

---

## 🛠️ Technologies & Tools

| Tool | Purpose |
|------|---------|
| **Python 3** | Programming language for implementations |
| **NumPy** | Numerical computing and array operations |
| **SciPy** | Scientific computing (optimization, linear algebra, integration) |
| **Matplotlib** | Visualization and plotting |
| **Jupyter Notebook** | Interactive computational documents |

---

## 🚀 How to Use

1. **Install dependencies:**
   ```bash
   pip install numpy scipy matplotlib jupyter
   ```

2. **Run notebooks:**
   ```bash
   jupyter notebook
   ```
   Then navigate to any `.ipynb` file and open it.

3. **Recommended learning order:**
   - Start with **Analyse_matricielle** and **Analyse_multidimensionnelle** for linear algebra foundations
   - Progress to **Probabilité** for probability theory
   - **Statistique** builds on probability concepts
   - **EDO** and **Equations_aux_dérivées_partielles** apply calculus and linear algebra
   - **Méthode_numérique** provides computational methods for solving equations

---

## 📝 Notes

- All exercises are in French (original course language)
- TP stands for "Travaux Pratiques" (Practical Work)
- Notebooks contain both theory and implementation
- Some exercises may reference course materials not included in this repository
- Code focuses on understanding concepts rather than production optimization

---

**Academic Level:** Undergraduate (Année 3)  
**Last Updated:** November 30, 2026
