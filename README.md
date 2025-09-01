# Portfolio Optimization Using Deep Reinforcement Learning

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Python](https://img.shields.io/badge/python-3.8+-blue.svg)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.6+-orange.svg)
![Last Update](https://img.shields.io/badge/last%20update-September%202025-green.svg)

A comparative study between Modern Portfolio Theory and Deep Reinforcement Learning approaches for financial portfolio optimization.

## Overview

This project explores the application of Deep Reinforcement Learning techniques for optimizing financial portfolios. By comparing traditional approaches like Modern Portfolio Theory (MPT) with advanced Deep RL algorithms using Convolutional Neural Networks (CNNs), we demonstrate significant improvements in risk-adjusted returns.

## Key Features

- **Deep Reinforcement Learning framework** for dynamic portfolio allocation
- **CNN architecture** to capture temporal dependencies in market data
- **Comparative analysis** with Modern Portfolio Theory (Markowitz model)
- **Backtesting framework** using historical stock market data (2005-2020)
- **Performance metrics** including Sharpe ratio, volatility, and maximum drawdown

## Results

Our Deep RL agent outperforms traditional methods:

| Metric | RL Agent | Equal Weight Strategy |
|--------|----------|----------------------|
| Total Return (%) | 22.64 | 12.84 |
| Volatility (%) | 12.43 | 10.94 |
| Sharpe Ratio | 4.04 | 2.65 |
| Maximum Drawdown (%) | 5.28 | 3.24 |
| Sortino Ratio | 7.38 | 4.02 |

## Dataset

The model is trained and tested on historical data for 16 S&P 500 stocks from 2005 to 2020, carefully selected to represent different economic sectors with low correlation.

## Installation and Usage

```bash
# Clone the repository
git clone https://github.com/hajji-achraf/portfolio-optimization-deep-rl.git
cd portfolio-optimization-deep-rl

# Install dependencies
pip install -r requirements.txt

# Run the model
python src/train.py
