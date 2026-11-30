# Portfolio Management - Advanced Topics

## Overview

Advanced coursework in portfolio theory, optimization, and risk management. This course extends foundational portfolio concepts from M1 with sophisticated techniques including factor models, risk attribution, backtesting, and algorithmic trading strategies.

**Academic Level:** Master 2  
**Primary Technology:** Python (NumPy, pandas, SciPy, scikit-learn)

---

## 📂 Directory Structure & Contents

### **TP1/** - Portfolio Optimization and Risk Management

Practical exercises in building and analyzing investment portfolios using real market data.

#### Files

**Notebooks:**
- **`TP_1.ipynb`** - Main portfolio optimization practical exercise
  - Portfolio construction and analysis
  - Risk metrics calculation and interpretation
  - Markowitz optimization implementation
  - Backtesting and performance analysis
  - Real-world portfolio scenarios

**Data:**
- **`close_cac40_historical.csv`** - Historical CAC 40 data (excluded from git)
  - Closing prices of CAC 40 index constituents
  - Time series spanning multiple years
  - Multiple assets for portfolio construction
  - Used for correlation and covariance calculations
  - Enables realistic portfolio backtesting

**Code:**
- **`portef_v3_4_2_incomplete.py`** - Portfolio management system (incomplete implementation)
  - Object-oriented portfolio management framework
  - Base classes for portfolio and asset management
  - Utility functions for calculations
  - Extensible architecture for custom strategies
  - Incomplete for educational purposes (opportunity for student extension)

---

## 📚 Learning Path & Topics

### Part 1: Portfolio Fundamentals Review
**Objectives:** Review and deepen understanding of basic portfolio concepts

**Topics:**
- Expected returns and risk (standard deviation, variance)
- Covariance and correlation matrices
- Asset correlation structure
- Portfolio return and volatility
- Risk-return tradeoff visualization
- Review of Markowitz theory from M1

**Output:** Correlation analysis and risk-return scatter plots

### Part 2: Advanced Portfolio Construction
**Objectives:** Build optimal portfolios using modern techniques

**Topics:**
- **Markowitz Mean-Variance Optimization:**
  - Efficient frontier calculation
  - Minimum variance portfolio (MVP)
  - Maximum Sharpe ratio portfolio
  - Tangency portfolio and Capital Allocation Line (CAL)

- **Constrained Optimization:**
  - Long-only constraints
  - Budget constraints (sum of weights = 1)
  - Bounds on individual positions
  - Sector or risk factor constraints
  - Tracking error constraints

- **Alternative Portfolio Constructions:**
  - Equally weighted portfolio
  - Risk parity portfolio (equal risk contribution)
  - Minimum correlation portfolio
  - Hierarchical risk parity
  - 1/N naive diversification

**Output:** Collection of optimized portfolios with different characteristics

### Part 3: Risk Measurement & Management
**Objectives:** Measure and manage portfolio risk comprehensively

**Topics:**
- **Traditional Risk Metrics:**
  - Variance and standard deviation
  - Semi-variance and downside deviation
  - Skewness and kurtosis effects
  - Coefficient of variation

- **Advanced Risk Metrics:**
  - Value-at-Risk (VaR) - parametric, historical, Monte Carlo
  - Conditional VaR (CVaR) or Expected Shortfall
  - Maximum drawdown and drawdown duration
  - Sortino ratio and Calmar ratio
  - Recovery factor

- **Factor Models:**
  - Single factor model (market model)
  - Multi-factor models (Fama-French)
  - Fundamental factor models
  - Statistical factor models
  - Factor risk attribution

- **Stress Testing & Scenario Analysis:**
  - Historical scenarios (past crises)
  - Hypothetical scenarios
  - Sensitivity analysis
  - Stress test results interpretation
  - Tail risk analysis

**Output:** Comprehensive risk report with VaR, stress tests, and factor exposures

### Part 4: Rebalancing & Dynamics
**Objectives:** Manage portfolio changes and rebalancing

**Topics:**
- **Rebalancing Strategies:**
  - Calendar-based rebalancing (monthly, quarterly, yearly)
  - Threshold-based rebalancing
  - Trigger-based rebalancing
  - Cost of rebalancing

- **Transaction Costs:**
  - Commission and bid-ask spreads
  - Market impact modeling
  - Slippage estimation
  - Tax implications

- **Dynamic Strategies:**
  - Constant-Weight Portfolio (CWP)
  - Buy-and-Hold Portfolio
  - Target-Date Funds
  - Volatility-Scaled strategies
  - Momentum and trend-following

**Output:** Rebalancing schedule and cost-benefit analysis

### Part 5: Performance Attribution
**Objectives:** Understand sources of portfolio returns and risks

**Topics:**
- **Performance Metrics:**
  - Absolute return
  - Relative return (vs benchmark)
  - Excess return and alpha
  - Information ratio
  - Tracking error
  - Treynor ratio and Jensen's alpha

- **Attribution Analysis (Brinson-Fachler):**
  - Allocation effect (over/underweighting sectors)
  - Selection effect (stock picking)
  - Interaction effects
  - Total effect decomposition

- **Risk Attribution:**
  - Marginal contribution to risk (MCR)
  - Component contribution to risk (CCR)
  - Risk decomposition by factor
  - Identification of risk sources

**Output:** Performance attribution report explaining returns

### Part 6: Backtesting & Strategy Validation
**Objectives:** Validate portfolio strategies using historical data

**Topics:**
- **Backtesting Methodology:**
  - Walk-forward analysis
  - Out-of-sample testing
  - Cross-validation approaches
  - Avoiding look-ahead bias
  - Overfitting detection

- **Backtesting Metrics:**
  - Cumulative returns
  - Annualized returns
  - Sharpe ratio
  - Maximum drawdown
  - Win rate and profit factor
  - Calmar ratio

- **Statistical Tests:**
  - Significance of alpha
  - Stability of parameters
  - Robustness checks
  - Parameter sensitivity analysis

- **Implementation Issues:**
  - Realistic slippage and costs
  - Market impact on rebalancing
  - Liquidity constraints
  - Execution timing

**Output:** Backtest report with performance metrics and risk analysis

### Part 7: Real-World Considerations
**Objectives:** Understand practical challenges in portfolio management

**Topics:**
- **Practical Constraints:**
  - Liquidity limitations
  - Minimum position sizes
  - Sector and country limits
  - Diversification requirements

- **Financial Considerations:**
  - Tax efficiency
  - Fee impact analysis
  - Currency hedging decisions
  - Leverage and margin management

- **Behavioral & Operational:**
  - Investor risk tolerance
  - Drawdown tolerance
  - Governance and compliance
  - Monitoring and reporting
  - Emergency procedures

**Output:** Implementation guide for practical deployment

---

## 🛠️ Tools & Libraries

| Tool | Purpose |
|------|---------|
| **Python 3** | Programming language |
| **NumPy** | Numerical computing and matrix operations |
| **pandas** | Data manipulation and time series handling |
| **SciPy** | Optimization and scientific computing |
| **scikit-learn** | Machine learning and preprocessing |
| **Matplotlib** | Visualization and plotting |
| **Jupyter Notebook** | Interactive code environment |

**Optional:**
- **Plotly** - Interactive visualizations
- **Statsmodels** - Statistical modeling
- **Numba** - Performance optimization for calculations
- **cvxpy** - Convex optimization (alternative to scipy)

---

## 📊 Key Concepts & Formulas

### Portfolio Basics
- **Portfolio Return:** R_p = Σ(w_i × R_i)
- **Portfolio Variance:** σ²_p = Σ(w_i × w_j × Cov(i,j))
- **Sharpe Ratio:** (R_p - R_f) / σ_p

### Risk Metrics
- **Value-at-Risk (VaR):** Maximum expected loss at given confidence level
- **Conditional VaR:** Expected loss exceeding VaR
- **Maximum Drawdown:** Largest peak-to-trough decline
- **Tracking Error:** Standard deviation of active returns

### Optimization Objectives
- **Minimize Variance:** Subject to target return
- **Maximize Sharpe Ratio:** Maximum risk-adjusted return
- **Maximize Return:** Subject to max risk limit
- **Risk Parity:** Equal risk contribution per position

---

## 🚀 How to Use This Material

### Setup
1. Install required packages:
   ```bash
   pip install numpy pandas scipy scikit-learn matplotlib jupyter
   ```

2. Optional for advanced features:
   ```bash
   pip install plotly cvxpy
   ```

### Running the Notebook
1. Start Jupyter:
   ```bash
   jupyter notebook
   ```

2. Open `TP_1.ipynb`

3. Work through sequentially:
   - Execute cells to see portfolio results
   - Modify parameters to experiment
   - Apply techniques to new data

### Using the Portfolio Framework
1. Import from `portef_v3_4_2_incomplete.py`:
   ```python
   from portef_v3_4_2_incomplete import Portfolio, Asset
   ```

2. Create portfolio objects:
   ```python
   portfolio = Portfolio(weights, returns, covariance)
   ```

3. Extend with custom strategies

---

## 📈 Expected Outcomes

After completing this practical exercise, you should be able to:

✓ Build efficient portfolios using Markowitz optimization  
✓ Calculate and interpret risk metrics (VaR, Sharpe ratio, drawdown)  
✓ Implement factor models and attribution analysis  
✓ Design and backtest rebalancing strategies  
✓ Analyze real market data and extract insights  
✓ Understand practical constraints in portfolio management  
✓ Create visualizations for portfolio communication  
✓ Implement your own portfolio management system  
✓ Apply portfolio theory to investment decisions  

---

## 📚 Additional Resources

### Books & Papers
- "Modern Portfolio Theory and Investment Analysis" by Elton et al.
- "Asset Management: A Systematic Approach to Factor Investing" by Arnott et al.
- "Advances in Financial Machine Learning" by López de Prado

### Python Libraries
- SciPy optimization documentation
- Pandas time series analysis
- NumPy linear algebra

### Online Resources
- Fama-French data library
- Yahoo Finance data
- Financial data providers

---

## 📝 Notes

- Dataset spans multiple years of market data
- Real historical prices used for realistic analysis
- Notebook includes visualizations and performance charts
- Code emphasizes clarity and best practices
- Material assumes understanding of basic finance concepts
- Some sections marked incomplete for student extension
- Results depend on historical data and may not predict future performance
- Risk metrics reflect historical characteristics

---

## ✅ Checklist for Completion

- [ ] Run all notebook cells without errors
- [ ] Understand Markowitz optimization and efficient frontier
- [ ] Calculate and interpret risk metrics
- [ ] Implement factor models on CAC 40 data
- [ ] Design and backtest a rebalancing strategy
- [ ] Conduct performance attribution analysis
- [ ] Extend the incomplete portfolio framework
- [ ] Create visualizations explaining portfolio decisions

---

**Academic Level:** Master 2  
**Last Updated:** November 30, 2026  
**Estimated Completion Time:** 10-14 hours
