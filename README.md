# Cubic Spline Interpolation of CO2 Concentration

This repository contains the source code and computational verifications for my **Linear Algebra II Project**. The project applies cubic spline interpolation to historical atmospheric CO2 concentration data (1850–2000) to estimate values for the years 1990 and 2010.

## Project Overview

- **Spline Boundary Conditions**: Implements Natural, Parabolic Runout, and Cubic Runout splines using a $5 \times 5$ tridiagonal matrix system.
- **Runge's Phenomenon**: Compares the best-performing spline against a global Degree-6 Lagrange interpolating polynomial to demonstrate the stability of piecewise interpolation over high-degree global polynomials during extrapolation.
- **Numerical Verification**: The provided code mathematically reproduces and verifies all key numerical tables (Table 1, Table 4, Table 6) and constants discussed in the project report.

## File Structure

- `MAT105_Cubic_Splines_Project.ipynb`: The primary **Jupyter Notebook** containing the complete, reproducible code. It is divided into logical parts:
  - **Part 1**: Solves the tridiagonal systems for the splines, generates Figure 1, and verifies the matrix determinants and coefficients.
  - **Part 2**: Evaluates the polynomial vs. spline comparison to generate Figure 2 and verifies the extrapolation error data.

## Usage
To reproduce all the numerical tables, verifications, and plots found in the report, simply open `MAT105_Cubic_Splines_Project.ipynb` in any Jupyter environment and **Run All Cells**.
