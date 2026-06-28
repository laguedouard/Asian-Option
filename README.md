# Asian Option Pricing

This project focuses on the pricing of an Asian option under the Black-Scholes model.

## Project Overview

An Asian option is a financial derivative whose payoff depends on the average value of the underlying asset over a given period. Unlike a standard European option, the payoff is based on the average price of the asset, which reduces the impact of short-term volatility.

The goal of this project is to estimate the value of an Asian call option using two different approaches:

- A **log-normal approximation** of the average asset price
- A **Monte Carlo simulation method** with numerical integration techniques

## Methods

### 1. Log-normal approximation

The arithmetic average of the underlying asset is approximated by a log-normal distribution with the same expectation and variance.

The option price is then estimated using:

- Analytical computation of the first two moments
- Transformation between normal and log-normal parameters

### 2. Monte Carlo method

The price is computed by simulating multiple trajectories of the underlying asset following the Black-Scholes dynamics.

Two discretization methods are compared:

- Rectangle method
- Trapezoidal method

The convergence and numerical errors are analyzed depending on the number of time steps.

## Files

- `asian_option.ipynb` : Python notebook containing the simulations and results
- `Asian_Option_Report.pdf` : Detailed mathematical report

## Model

The underlying asset follows:

\[
dS_t = rS_tdt + \sigma S_tdW_t
\]

under the risk-neutral probability.

## Results

The project compares:

- Accuracy of both integration methods
- Convergence speed
- Computational cost
- Variance of Monte Carlo estimators

The trapezoidal method generally provides better accuracy for coarse discretizations, while the rectangle method is faster.

## Requirements

Python packages:

```bash
numpy
matplotlib
scipy
jupyter
