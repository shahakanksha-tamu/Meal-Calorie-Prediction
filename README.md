# Meal Calorie Prediction — CSE 633 Machine Learning

**Institution:** Texas A&M University

## Overview

This project estimates **lunch caloric intake** from **multimodal** sensing and behavior data: meal **photographs** (before breakfast and before lunch), **continuous glucose (CGM)** traces, **demographics**, **microbiome-style** tabular features, and **breakfast-related** signals. The task is framed as **regression** on a longitudinal cohort (**36+ participants**, multiple days per person). Ground truth comes from nutrition labels (lunch calories).

For **problem setup, full methodology, figures, ablations, and discussion**, see the project report: [`meal_calorie_prediction_report.pdf`](meal_calorie_prediction_report.pdf).

## Approach (summary)

- **Data:** Modalities were aligned and merged at **subject–day** resolution, with standard cleaning, exploratory analysis, and train/validation/test handling as described in the report and notebook.
- **Preprocessing:** Images were resized and augmented; tabular fields were imputed, scaled, and encoded; CGM was prepared as sequences matched to each example.
- **Model:** A **PyTorch** architecture **fuses** a **convolutional** encoder for the two image streams, an **LSTM** for CGM, and **fully connected** layers for tabular inputs, then predicts a **single calorie value** per example. **Root mean squared relative error (RMSRE)** is used as the primary training metric (definition and rationale in the report).
- **Training:** The network is trained in **stages** (backbone and heads per the implementation) with monitoring on a validation split; **test-set** evaluation follows the course or dataset protocol in the report.

Implementation details, layer wiring, and training code live in [`meal_calorie_prediction.ipynb`](meal_calorie_prediction.ipynb).

## Results (reported)

The following numbers are taken from **`meal_calorie_prediction_report.pdf`** (primary metric: **RMSRE**).

| Split        | RMSRE |
| ------------ | ----- |
| Validation   | 0.33  |
| Test         | 0.36  |

Learning curves, hyperparameter studies, and additional context appear in the **report** and the **executed notebook**.

## Repository contents

| Item | Description |
| ---- | ----------- |
| [`meal_calorie_prediction_report.pdf`](meal_calorie_prediction_report.pdf) | Full write-up: methods, experiments, and results |
| [`meal_calorie_prediction.ipynb`](meal_calorie_prediction.ipynb) | Code, training, and inference |
