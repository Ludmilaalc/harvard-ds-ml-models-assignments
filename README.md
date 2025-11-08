# Harvard — Data Science: Building Machine Learning Models

This repository contains an activity completed as part of the course:

**Data Science: Building Machine Learning Models**  
Harvard University — Instructor: Rafael Irizarry

---

## 🎯 Objective

Analyze how well a simple classification rule can predict student gender using the `reported_heights` dataset, and evaluate:

- **Prevalence**
- **Sensitivity (True Positive Rate)**
- **Specificity (True Negative Rate)**
- **Overall Accuracy**

Additionally, using the `iris` dataset (versicolor vs virginica), we:
- Tested models based on **single features**
- Optimized **cutoff thresholds**
- Evaluated performance on **training vs test sets**
- Explored **overfitting** when tuning to training data only

---

## 📁 Main Notebook

- `prevalence_sensitivity_specificity_analysis_R.ipynb`

This notebook includes data preparation, cutoff optimization, metric calculation, and final model evaluation.

---

## 🧠 Key Concepts

- Binary classification
- Train/test splits with `createDataPartition()`
- Confusion matrix interpretation
- Sensitivity vs Specificity trade-offs
- Impact of **prevalence** on model evaluation
- Overfitting from optimizing on training data only

---

## 🛠 Tools and Libraries

| Tool / Package | Purpose |
|---|---|
| **R** | Main language |
| `dslabs` | Access to `reported_heights` dataset |
| `dplyr` | Data manipulation |
| `lubridate` | Date parsing and filtering |
| `caret` | Train/test partitioning and evaluation metrics |

---

## 👩‍💻 Author

**Ludmila A. Lucas de Carvalho**

---

*This work is part of the HarvardX / Harvard Data Science Professional Certificate.*
