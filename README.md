# Operational Anomaly Detection in Ship Engine Sensor Data

## Overview

This project explores how **unsupervised anomaly detection** can be used to identify unusual operational behaviour in ship engine sensor data when **labelled fault events are unavailable**.

Using **19,535 observations across six engine sensor variables**, I compared statistical and machine learning approaches to detect potential anomalies and evaluated where methods agreed to improve confidence in anomaly identification.

A key focus of this work was not simply selecting one best model, but designing a **consensus-based anomaly detection workflow** that increases trust in results when working with unlabelled operational datasets.

---

## Business Problem

Reliable ship engine performance is essential for safe and efficient maritime operations. Engine faults can lead to downtime, safety risks, operational disruption, and increased maintenance costs.

The challenge is that **not all outliers represent real operational problems**. For example, high engine RPM may be normal during acceleration, but **high RPM combined with elevated coolant pressure and lubricant temperature** may indicate abnormal operating conditions.

This project investigates how anomaly detection can help identify these early warning signals and support **proactive maintenance decisions**.

---

## Dataset

The dataset contains **19,535 observations** and six operational sensor features:

* Engine RPM
* Lubricating Oil Pressure
* Fuel Pressure
* Coolant Pressure
* Lubricating Oil Temperature
* Coolant Temperature

### Data quality checks

* No missing values
* No duplicate records
* Exploratory analysis performed using descriptive statistics, histograms, boxplots, and percentile analysis

Based on operational expectations, anomaly prevalence was assumed to fall within **1–5%** of total observations.

---

## Approach

The workflow followed a structured comparison framework:

**EDA → Feature scaling → Model comparison → PCA visualisation → Overlap analysis → Operational interpretation**

The objective was to compare different anomaly detection philosophies and understand:

* which methods were most stable
* how sensitive they were to parameter tuning
* where methods consistently agreed on anomalous behaviour

---

## Methods Compared

### 1) Interquartile Range (IQR)

A statistical baseline method used to detect feature-level outliers based on spread and percentile thresholds.

**Result:**
Detected **422 anomalies (2.16%)**

**Strength:**
Simple and interpretable baseline

**Limitation:**
Limited ability to capture multi-feature anomaly interactions

---

### 2) One-Class SVM

A novelty detection method that learns the boundary of normal operating behaviour and flags observations outside that boundary.

**Result:**
Detected **611–5,863 anomalies**, depending on hyperparameter settings

**Strength:**
Captured complex anomaly patterns

**Limitation:**
Highly sensitive to parameter tuning

---

### 3) Isolation Forest

A tree-based ensemble anomaly detection model that isolates unusual observations based on how quickly they separate from normal patterns.

**Result:**
Detected **587 anomalies (3%)**

**Strength:**
Stable, robust, and operationally consistent

**Limitation:**
Still requires validation for business relevance

---

## Cross-Method Consensus Analysis

To improve confidence in anomaly detection, I compared overlap between methods:

| Method overlap                   | Common anomalies |
| -------------------------------- | ---------------: |
| All three methods                |           **68** |
| IQR + One-Class SVM              |               98 |
| IQR + Isolation Forest           |              185 |
| One-Class SVM + Isolation Forest |              214 |

### Key insight

The **68 observations identified by all three methods** are strong candidates for true anomalies.

This demonstrates that **consensus across multiple methods can increase anomaly confidence** when labelled ground truth is unavailable.

---

## Results & Recommendation

**Isolation Forest** delivered the most stable single-model performance, consistently detecting anomalies within the expected operational range while maintaining robustness across parameter settings.

However, the strongest practical insight from this project is:

> **Combining multiple anomaly detection approaches improves confidence and reliability when working with complex unlabelled operational datasets.**

For real-world deployment, I would recommend:

* Isolation Forest as primary detection model
* consensus-based anomaly scoring as validation layer
* domain expert review for operational relevance
* continuous threshold refinement as new data becomes available

---

## Tech Stack

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* PCA visualisation
* Google Colab

---

## Repository Structure

```text
operational-anomaly-detection/
│
├── notebooks/
│   └── anomaly_detection.ipynb
│
├── reports/
│   └── project_report.pdf
│
├── images/
│   └── visualisations/
│
└── README.md
```

---

## What I Learned

This project strengthened my understanding of:

* unsupervised anomaly detection
* model comparison in unlabelled settings
* operational interpretation of anomalies
* consensus-based confidence scoring
* designing practical decision-support workflows beyond model selection
