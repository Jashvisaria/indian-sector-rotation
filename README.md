# Indian Sector Rotation Analysis

## Overview
A quantitative framework to detect Indian market regimes 
and identify which sectors outperform in each regime.
Built using 10 years of NSE sector index data (2014-2025).

## What This Project Does
- Detects market regime using a 3-factor scoring model
- Scores market from 0 (Strong Bear) to 3 (Strong Bull)
- Analyzes 9 NSE sector indices across each regime
- Calculates Sharpe ratio and win rate per sector per regime
- Identifies best defensive and aggressive sectors

## Key Findings
- Strong Bull regime: Realty and Metal lead (Sharpe 1.46, 1.38)
- Bear regime: Pharma and FMCG are most defensive
- Score 3 annualized return: 24.3% vs Score 0: -7.2%
- Model validated: Score 3 > Score 2 > Score 1 returns

## Regime Scoring Model
Each condition scores 1 point:
- Price above 200-day Moving Average
- 50-day MA above 200-day MA  
- 63-day return positive

Score 3 = Strong Bull
Score 2 = Bull  
Score 1 = Bear
Score 0 = Strong Bear

## Sectors Analyzed
Bank Nifty, IT, Pharma, FMCG, Auto, Metal, Energy, Realty

## Data Source
Yahoo Finance via yfinance library
NSE India sector indices (2014-2025)

## How To Run
1. Clone the repository
2. Install requirements: pip install -r requirements.txt
3. Open sector_rotation.ipynb in Jupyter
4. Run all cells

## Requirements
- Python 3.8+
- pandas
- numpy
- yfinance
- matplotlib
- statsmodels

## Author
Jash Visaria
BTech Data Science, NMIMS Mumbai
