# CIR Interest Rate Model

This project implements the calibration and simulation of the Cox-Ingersoll-Ross (CIR) interest rate model using EURIBOR 3M data.

The notebook estimates the CIR parameters from historical monthly EURIBOR observations, simulates future interest rate paths using a semi-truncated Euler scheme, and compares the standard CIR model with an extended version including deterministic ECB-related jumps.

## Project Overview

The objective is to model short-term interest rate dynamics in the euro area using the CIR stochastic process:

- calibration of the CIR model from EURIBOR 3M data;
- estimation of the mean-reversion speed, long-term mean, and volatility;
- verification of the Feller condition;
- Monte Carlo simulation of future rate paths;
- comparison between a standard CIR model and a CIR model with ECB-type jumps;
- analysis of low-rate probabilities, especially below the 1% threshold.

## Methodology

The project uses an Euler discretization of the CIR model and transforms the calibration problem into an ordinary least squares regression.

The standard CIR model is then simulated using a semi-truncated Euler scheme to avoid numerical issues when simulated rates become close to zero.

A second model adds deterministic quarterly jumps intended to represent the impact of ECB monetary policy meetings.

## Data

The calibration uses monthly EURIBOR 3M observations from January 2023 to November 2024.

Spot EURIBOR rates dated 28 November 2024 are also used as initial market inputs.

## Technologies Used

- Python
- NumPy
- SciPy
- Matplotlib
