# Stochastic Interest Rate Modelling Using the CIR Model

An implementation, calibration, and extension of the Cox-Ingersoll-Ross (CIR) model for stochastic interest rate modelling and yield curve prediction.

## Project Overview

This project investigates whether the 3-month (3M) government bond yield can be used to reconstruct the rest of the yield curve.

The Cox-Ingersoll-Ross model is implemented and calibrated using historical yield data. Several extensions and benchmark models are evaluated to understand their predictive performance.

## Objectives

- Implement the CIR stochastic interest rate model.
- Calibrate model parameters using OLS, Maximum Likelihood Estimation (MLE), and a hybrid approach.
- Predict the yield curve using only the 3M yield.
- Explore multi-factor and jump-diffusion extensions.
- Evaluate predictive performance through walk-forward validation and out-of-sample testing.
- Analyse model limitations and parameter sensitivity.

## Mathematical Foundation

The CIR model describes the evolution of the short-term interest rate through the stochastic differential equation:

\[
dr_t = \kappa(\theta-r_t)dt+\sigma\sqrt{r_t}dW_t
\]

Where:

- κ: Speed of mean reversion
- θ: Long-run mean interest rate
- σ: Volatility parameter
- W: Standard Brownian motion

The Feller condition is also examined:

\[
2\kappa\theta \geq \sigma^2
\]

## Methodology

### 1. Data Engineering
- Load and clean historical yield curve data.
- Handle missing values, duplicate dates, and isolated outliers.
- Analyse yield movements across different maturities.

### 2. CIR Model Implementation
- Implement the CIR transition distribution.
- Derive bond pricing and yield equations.
- Validate theoretical formulas through Monte Carlo simulation.

### 3. Parameter Calibration
Three calibration approaches are investigated:
- Ordinary Least Squares (OLS)
- Maximum Likelihood Estimation (MLE)
- Hybrid calibration

### 4. Model Extensions
- Two-factor CIR model
- CIR++ deterministic shift extension
- Jump-diffusion extension

### 5. Model Validation
- Flat-curve benchmark
- Linear regression benchmark
- Walk-forward validation
- Out-of-sample testing
- Block-bootstrap analysis

## Key Findings

- Calibration methodology significantly influences CIR model performance.
- Hybrid calibration produces more plausible mean-reversion parameters than the standalone alternatives investigated.
- The two-factor CIR model achieves the lowest average validation error among the CIR-family models.
- CIR++ performs differently across validation and test periods, illustrating the importance of model selection without relying on test-set results.
- The two-factor model improves predictive performance modestly, but the bootstrap confidence interval does not establish statistically significant improvement.
- Prediction accuracy decreases at longer maturities when only the 3M yield is available.

## Critical Analysis

The project examines important limitations, including:

- Constant model parameters across changing interest-rate regimes.
- The inability of the standard CIR model to represent negative interest rates.
- Limited information about yield curve slope when only the 3M yield is observed.
- Parameter identification challenges in multi-factor models.
- Limitations of the available test period and maturity coverage.

## Technologies Used

- Python
- NumPy
- Pandas
- SciPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Repository Structure

```text
stochastic-interest-rate-modelling/
│
├── README.md
└── project1.ipynb
```

## How to Run

1. Clone this repository.
2. Install the required Python libraries.
3. Open `project1.ipynb` in Jupyter Notebook or Google Colab.
4. Run the notebook cells sequentially.

The notebook includes logic to retrieve the training and test datasets from the configured public Google Drive folder when local copies are unavailable.

## References

1. Cox, Ingersoll & Ross (1985). A Theory of the Term Structure of Interest Rates.
2. Longstaff & Schwartz (1992). Interest Rate Volatility and the Term Structure.
3. Duffie, Pan & Singleton (2000). Transform Analysis and Asset Pricing for Affine Jump-Diffusions.
4. Brigo & Mercurio (2001). A Deterministic-Shift Extension of Analytically-Tractable and Time-Homogeneous Short-Rate Models.

---

**Project Focus:** Quantitative Finance | Stochastic Processes | Interest Rate Modelling | Financial Econometrics | Machine Learning
## Results and Model Evaluation

The project evaluates multiple approaches to reconstructing the yield curve from the observed 3-month yield.

Models explored include:
- Flat-curve benchmark
- Linear regression
- Single-factor CIR model
- Hybrid CIR calibration
- Two-factor CIR model
- CIR++ extension

Model selection uses walk-forward validation within the training period. The test period is reserved for final out-of-sample evaluation.

## Limitations

- The CIR model assumes a particular stochastic structure for interest rates.
- Parameter stability over time is not guaranteed.
- A single 3-month yield provides limited information about the entire yield curve.
- The available test dataset has a narrower maturity range than the training dataset.
- More complex models may improve validation performance without necessarily improving out-of-sample generalisation.

## Technologies

Python · NumPy · Pandas · SciPy · Scikit-learn · Matplotlib · Jupyter Notebook
## Model Performance — Walk-Forward Validation

The models were compared using walk-forward validation, with performance evaluated across multiple yield-curve maturities.

| Model | Pooled R² | RMSE (bp) |
|---|---:|---:|
| Flat Curve Benchmark | 0.802 | 29.887 |
| Linear Regression | 0.789 | 30.813 |
| CIR — MLE Calibration | 0.744 | 33.959 |
| CIR — Hybrid Calibration | 0.882 | 23.041 |
| Two-Factor CIR | 0.920 | 19.024 |
| CIR++ | **0.932** | **17.511** |

### Key Findings

- CIR++ achieved the strongest validation performance, with a pooled R² of 0.932.
- Its RMSE of 17.511 basis points was approximately 41.4% lower than the flat-curve benchmark.
- Two-factor CIR also demonstrated strong predictive performance, achieving a pooled R² of 0.920.
- Single-factor CIR with MLE calibration underperformed the flat-curve benchmark, highlighting the importance of calibration methodology and model specification.
- The results suggest that incorporating additional model structure and calibration flexibility can improve yield-curve reconstruction.

*Note: These figures represent walk-forward validation results. Final out-of-sample test performance should be reported separately.*
