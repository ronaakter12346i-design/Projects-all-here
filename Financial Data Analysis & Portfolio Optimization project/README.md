# Financial Data Analysis & Portfolio Optimization

A quantitative finance project that evaluates 5-year historical daily market data for payment technology leaders (**Visa**, **Mastercard**, and **PayPal**) to construct an optimal investment portfolio using **Modern Portfolio Theory (MPT)** and **Monte Carlo Simulations** in Python.

---

## Executive Summary

This project implements an end-to-end quantitative data pipeline:
1. **Data Acquisition & Preprocessing:** Downloaded 5 years of daily Adjusted Close prices via `yfinance`, handled non-trading market gaps using forward-fill (`.ffill()`), and normalized asset prices to a 1.0 baseline.
2. **Asset Metrics Evaluation:** Computed key individual performance metrics including Cumulative Return, Annual Return, Annualized Volatility, and the Sharpe Ratio (\\(R_f = 1.0\%\\)).
3. **Monte Carlo Simulation:** Executed 10,000 randomized asset weight configurations (\\(\sum w_i = 1.0\\)) using the historical covariance matrix (\\(\Sigma\\)).
4. **Efficient Frontier Mapping:** Identified the **Max Sharpe (Optimal)** portfolio and **Minimum Volatility (Min Risk)** portfolio allocations.

---

## Tech Stack & Dependencies

* **Language:** Python 3.x
* **Data Processing:** `pandas`, `numpy`
* **Financial Data Retrieval:** `yfinance`
* **Data Visualization:** `matplotlib`, `seaborn`, `plotly`
* **Development Environment:** Google Colab / Jupyter Notebook

---

## Optimal Portfolio Allocation Results

| Portfolio Category | Visa (`V`) | Mastercard (`MA`) | PayPal (`PYPL`) | Expected Return | Annual Volatility | Sharpe Ratio |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Max Sharpe (Optimal)** | **52.4%** | **47.6%** | **0.0%** | **~15.0%** | **~17.8%** | **0.79** |
| **Min Volatility (Min Risk)** | **61.2%** | **38.8%** | **0.0%** | **~14.5%** | **~17.4%** | **0.78** |

### Key Takeaways:
* **Mastercard (`MA`)** achieved the highest individual Sharpe ratio (**0.74**).
* **PayPal (`PYPL`)** exhibited negative Sharpe ratio (**-0.15**) and high volatility (~36.2%), resulting in **0.0% allocation** in both optimal portfolios.
* **Growth Strategy:** Recommends 52% Visa + 48% Mastercard for maximum risk-adjusted performance.

---

## 📂 Project Structure

```text
├── notebooks/
│   └── Financial_Portfolio_Optimization_V_MA_PYPL.ipynb  # Main Python Notebook
├── docs/
│   └── Final_Project_Report.pdf                           # Complete Written Report
├── presentation/
│   ├── Financial_Portfolio_Optimization_Presentation.pptx # Editable Slides
│   └── Presentation_Slides.pdf                            # Slide Deck PDF
└── README.md                                              # Project Overview
How to Run
Open the Jupyter Notebook in Google Colab or local Jupyter environment:
jupyter notebook notebooks/Financial_Portfolio_Optimization_V_MA_PYPL.ipynb
Install necessary dependencies:
pip install pandas numpy yfinance matplotlib seaborn plotly
Run all cells sequentially to reproduce the data pipeline, performance metrics, Monte Carlo simulations, and Efficient Frontier scatter plots.
