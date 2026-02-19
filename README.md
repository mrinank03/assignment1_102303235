# Assignment-1: PDF Learning using Roll-Number-Parameterized Non-Linear Model

**Name:** Mrinank  
**Roll Number:** 102303235  

---

## Overview

This assignment learns the parameters of a Gaussian-like probability density function on a non-linearly transformed version of the NO2 feature from the India Air Quality dataset.

---

## Files

| File | Description |
|------|-------------|
| `assignment1_102303235.ipynb` | Main notebook with all steps |
| `data.csv` | India Air Quality dataset (place in same folder) |
| `results_102303235.csv` | Output: learned parameters λ, μ, c |
| `histogram_102303235.png` | Histogram of transformed variable z |

---

## Setup

Install dependencies:
```bash
pip install numpy pandas matplotlib scipy
```

Place `data.csv` (from Kaggle) in the **same folder** as the notebook, then run all cells top to bottom.

---

## Methodology

### Step 1 — Transformation

Each NO2 value `x` is transformed to `z` using:

```
z = T_r(x) = x + a_r * sin(b_r * x)
```

For roll number r = 102303235:
- `a_r = 0.05 * (r mod 7) = 0.05 * 6 = 0.30`
- `b_r = 0.3 * (r mod 5 + 1) = 0.3 * 1 = 0.30`

### Step 2 — PDF Parameter Estimation

The target PDF is:

```
p_hat(z) = c * exp(-λ * (z - μ)²)
```

This is a Gaussian form. Parameters are estimated via **Maximum Likelihood Estimation (MLE)**:

- `μ = sample mean of z`
- `λ = 1 / (2 * sample variance of z)`
- `c = 1 / (σ * sqrt(2π))`

A secondary **curve fitting** step (scipy `curve_fit`) is also run as a cross-check.

### Step 3 — Output

Results are saved to `results_102303235.csv` and the histogram to `histogram_102303235.png`.

---

## Results

### Learned Parameters

| Parameter | Value |
|-----------|-------|
| **Roll Number** | 102303235 |
| **Name** | Mrinank |
| **a_r** | 0.30000 |
| **b_r** | 0.30000 |
| **μ (mu)** | 25.7993 |
| **λ (lambda)** | 0.001460 |
| **c** | 0.02156 |

### Visualization

![Histogram of Transformed Variable z](histogram_102303235.png)

The histogram shows the distribution of the transformed NO2 data with the fitted Gaussian-like PDF overlaid.

---

## Dataset

**India Air Quality Data**  
Source: https://www.kaggle.com/datasets/shrutibhargava94/india-air-quality-data
