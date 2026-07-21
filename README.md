# SMART Survey Processing Pipeline and Machine Learning-Based Mortality Prediction

## Overview

This repository contains the complete implementation of a SMART Survey
processing pipeline and machine learning workflow for mortality
prediction.

## Objectives

-   Organize and classify SMART survey files
-   Convert mortality sections to CSV
-   Build household-level datasets
-   Produce a final analysis dataset
-   Train and compare four machine learning models
-   Generate a professional report

## Repository Structure

``` text
Data-Science-Final-Project/
├── Stage1/
├── Stage2/
├── Stage3/
├── Stage4/
├── Machine_Learning/
├── Models/
├── Reports/
├── Figures/
├── README.md
└── requirements.txt
```

## Pipeline

### Stage 1

-   Remove duplicates
-   Rename surveys
-   Classify surveys
-   Create inventory

### Stage 2

-   Extract mortality data
-   Export CSV files

### Stage 3

-   Household aggregation
-   Person-time computation

### Stage 4

-   Clean and merge surveys
-   Produce final dataset

## Machine Learning

Models: 1. Logistic Regression 2. Random Forest 3. Support Vector
Machine (SVM) 4. XGBoost

Evaluation: - Accuracy - Precision - Recall - F1-Score - ROC-AUC -
Confusion Matrix

## Author

Abdiwahab Mire

## License

Academic Use Only
