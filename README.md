# 🏎️ Formula One Performance Analysis

A machine learning and statistical analysis project that investigates the factors influencing Formula 1 race performance. This project combines data engineering, predictive modeling, simulation techniques, and statistical inference to analyze how drivers, constructors, and race conditions contribute to final race results.

---

## 📖 Overview

Formula 1 is a highly complex environment in which race outcomes emerge from the interaction between multiple factors, including driver skill, constructor performance, qualifying sessions, and circuit characteristics.

The objective of this project is to build a reproducible data science pipeline capable of:

* cleaning and integrating multiple Formula 1 datasets;
* engineering predictive features from historical race data;
* training machine learning models to predict race finishing positions;
* estimating race outcome probabilities through Monte Carlo simulation;
* quantifying the relative influence of drivers and constructors using statistical models;
* identifying drivers who consistently outperform or underperform model expectations.

The project was developed as an academic study focusing on interpretable machine learning and statistical modeling.

---

## 🎯 Project Objectives

### Objective 1 — Race Position Prediction

Develop predictive models capable of estimating the finishing position of each driver before a race.

Models evaluated:

* XGBoost Regressor
* Random Forest Regressor

Evaluation metrics:

* R²
* MAE
* RMSE

Additionally, Monte Carlo simulations are employed to estimate victory probabilities for individual races.

---

### Objective 2 — Driver vs Constructor Influence

Investigate the relative importance of drivers and constructors using linear regression techniques.

The analysis estimates coefficient weights associated with each participant, providing an interpretable comparison between driver and constructor influence.

---

### Objective 2.5 — Mixed Effects Model

Extend the previous analysis using Mixed Effects Models (Hierarchical Linear Models).

Random effects are introduced for:

* Driver
* Constructor
* Circuit

This allows the variance explained by each component to be quantified independently.

---

### Objective 3 — Residual Analysis

Analyze prediction residuals to identify drivers who systematically outperform or underperform the model's expectations.

Negative residuals indicate drivers who achieved better finishing positions than predicted.

---

## 📂 Repository Structure

```text
formula-one-performance-analysis/
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── external/
│
├── docs/
│
├── notebooks/
│   ├── 01_dataset_cleaning.ipynb
│   ├── 02_objective_1.ipynb
│   ├── 03_objective_2.ipynb
│   ├── 04_objective_2_5.ipynb
│   └── 05_objective_3.ipynb
│
├── results/
│   ├── figures/
│   ├── models/
│   └── tables/
│
├── src/
│
├── README.md
├── requirements.txt
├── environment.yml
├── LICENSE
└── CITATION.cff
```

---

## 📊 Dataset

The project uses historical Formula 1 race data composed of multiple relational tables, including:

* races
* results
* qualifying
* drivers
* constructors

These datasets are merged into a single analytical dataset through a dedicated preprocessing pipeline.

The final processed dataset is exported as:

```text
f1_dataset_pronto_para_modelo.csv
```

---

## ⚙️ Workflow

1. Data cleaning and preprocessing
2. Feature engineering
3. Model training
4. Model evaluation
5. Monte Carlo simulation
6. Statistical interpretation
7. Residual analysis

---

## 🧠 Technologies

* Python
* Pandas
* NumPy
* Scikit-Learn
* XGBoost
* Statsmodels
* Matplotlib
* Jupyter Notebook

---

## 📈 Machine Learning Pipeline

The project follows the workflow below:

```text
Raw Data
      │
      ▼
Data Cleaning
      │
      ▼
Feature Engineering
      │
      ▼
Train/Test Split
      │
      ▼
Machine Learning Models
      │
      ▼
Evaluation
      │
      ├────────► Monte Carlo Simulation
      │
      ├────────► Mixed Effects Model
      │
      └────────► Residual Analysis
```

---

## 🚀 Reproducibility

Clone the repository:

```bash
git clone https://github.com/leonardomilanez/formula-one-performance-analysis.git
```

Create the environment:

```bash
conda env create -f environment.yml
```

Activate the environment:

```bash
conda activate formula-one-performance-analysis
```

Install additional packages (if necessary):

```bash
pip install -r requirements.txt
```

---

## 📄 License

This project is distributed under the MIT License.

See the LICENSE file for more information.

---

## 📚 Citation

If this repository contributes to your research, please consider citing it using the metadata provided in the `CITATION.cff` file.

---

## 👨‍💻 Author

**Leonardo Milanez da Cunha Prado**

Computer Sciences undergraduate with interests in:

* Machine Learning
* Data Science
* Statistical Modeling
* Artificial Intelligence
* Software Engineering

---

## ⭐ Acknowledgements

This project was developed for academic purposes and aims to demonstrate reproducible practices in data science, machine learning, and statistical analysis applied to Formula One race performance.
