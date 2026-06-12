# Homework 1 — Foundations of Machine Learning

**Course:** DATA 2060: Machine Learning — From Theory to Algorithms  
**Institution:** Brown University  
**Term:** Fall 2024

---

## Overview

This assignment establishes the mathematical and computational foundations that underlie the machine learning algorithms studied throughout the course. It is divided into a written portion and a coding portion.

### Problem 1: Bayes' Rule

An application of Bayes' Theorem to conditional probability problems. The problems explore the relationship between prior knowledge, likelihoods, and posterior probabilities — a framework that recurs implicitly in nearly every ML algorithm covered in the course, and explicitly in Bayesian classifiers.

### Problem 2: Linear Algebra Review

A review of core linear algebra concepts: matrix multiplication (including cases of dimensional incompatibility), the matrix transpose, determinants and their geometric interpretation, and eigendecomposition. The final part involves constructing a matrix from a given set of eigenpairs using the relation $A = P \Lambda P^{-1}$.

### Coding Assignment: NumPy and Matplotlib

An introduction to two foundational Python libraries for scientific computing and data visualization:

- **NumPy** — vectorized array and matrix operations including `arange`, `zeros`, `ones`, `eye`, `hstack`, `vstack`, `matmul`, `transpose`, and boolean masking
- **Matplotlib** — scatter plots and line plots with axis labels, titles, and legends using the `pyplot` API
- **scikit-learn** — loading standard benchmark datasets (the Iris dataset) for visualization exercises

---

## Repository Structure

```
HW-01/               ← this public wrapper repo
├── README.md        ← you are here
└── src/             ← private submodule (source code)
```

The `src/` directory is a Git submodule pointing to a **private** repository that contains the assignment notebook and submission. Navigating into `src/` on GitHub will return a 404 — this is intentional.

> **A note on academic integrity:** The source code for this assignment is kept private to protect the integrity of Brown University's DATA 2060 course. Future students may be asked to complete the same or similar problems, and making solutions publicly available would undermine that. If you are a recruiter or collaborator and would like to review the code, please reach out directly and I am happy to grant access.

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Python 3.12 | Primary language |
| NumPy 2.0 | Numerical computing |
| Matplotlib 3.9 | Data visualization |
| scikit-learn 1.5 | Dataset loading |
| Jupyter Notebook | Interactive development |
