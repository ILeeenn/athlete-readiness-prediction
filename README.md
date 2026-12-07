
# Athlete Readiness Prediction

### Big Data Analytics & Machine Learning

A data-driven research project exploring the relationships
between sleep, physical activity, wellness indicators,
and athlete readiness using Apache Spark and machine learning.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?logo=apachespark&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-243447)
![Data Analytics](https://img.shields.io/badge/Data%20Analytics-527A91)

---

## Project Overview

Athlete readiness is influenced by multiple physiological
and lifestyle factors, including sleep quality, physical
activity, recovery, and overall well-being.

This project investigates how multi-source wearable and
wellness data can be transformed into meaningful analytical
insights and used to support readiness classification.

The project combines distributed data processing,
exploratory data analysis, statistical visualization,
and machine learning evaluation.

## Project Objectives

- Process and integrate multi-source health and wellness data.
- Assess data quality and identify relevant patterns.
- Explore relationships between physiological and
  wellness indicators.
- Evaluate multiclass machine learning models.
- Compare predictive performance across classification
  algorithms.
- Support data-driven approaches to athlete well-being.

## Dataset Overview

The project utilizes the PMData dataset, a multi-source
lifelogging dataset combining wearable device measurements
with self-reported wellness and activity information.

| Attribute | Description |
|---|---|
| Dataset | PMData |
| Participants | 16 |
| Collection Period | 5 months |
| Integrated Records | 1,521 before final filtering |
| Initial Features | 22 |
| Data Type | Multi-source longitudinal data |
| Analytical Task | Multiclass classification |

The original research data and processed datasets are
not included in this repository.

## Technical Methodology

The original project followed a structured analytical
workflow:

1. Multi-source data integration
2. Data cleaning and quality assessment
3. Exploratory data analysis
4. Statistical visualization
5. Feature preparation
6. Machine learning development
7. Model evaluation and comparison

Selected analytical utilities are provided in this
repository to demonstrate technical competencies.

## Machine Learning Models

The original academic experiment evaluated three
classification algorithms:

- Random Forest
- Decision Tree
- Logistic Regression

## Reported Model Performance

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Random Forest | 72% | 73% | 72% | 71% |
| Decision Tree | 66% | 68% | 66% | 65% |
| Logistic Regression | 62% | 61% | 62% | 59% |

Random Forest achieved the strongest overall performance
among the models reported in the original academic study.

These results represent the documented academic experiment.
They are not newly generated or independently reproduced
by the public portfolio code.

## Key Analytical Insights

- Sleep-related indicators exhibited meaningful
  statistical relationships.
- Sleep duration and overall sleep scores demonstrated
  a positive association.
- Readiness categories exhibited an imbalanced distribution.
- Ensemble-based classification demonstrated promising
  performance within the original experimental setting.

## Technical Skills Demonstrated

### Data Engineering

- Distributed data processing
- Multi-source data integration
- Data quality assessment
- Schema inspection
- Missing value analysis
- Duplicate detection

### Data Analytics

- Exploratory data analysis
- Descriptive statistics
- Correlation analysis
- Distribution analysis
- Data visualization

### Machine Learning

- Multiclass classification
- Ensemble learning
- Model comparison
- Performance evaluation
- Experimental analysis

## Technologies

| Technology | Application |
|---|---|
| Python | Programming and analytics |
| Apache Spark | Distributed data processing |
| PySpark | Data transformation and analysis |
| Spark MLlib | Machine learning |
| Pandas | Analytical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Google Colab | Original development environment |

## Repository Structure

    athlete-readiness-prediction/
    ├── README.md
    ├── data_preprocessing.py
    ├── readiness_analysis.py
    ├── requirements.txt
    ├── .gitignore
    └── visualizations/

## Research Limitations

The original study was conducted using data from a
limited number of participants. Class imbalance and
self-reported readiness measurements may also affect
the interpretation and generalizability of the results.

The reported performance should be interpreted within
the original experimental setting.

## Sustainable Development Goal

This project aligns with United Nations Sustainable
Development Goal 3: Good Health and Well-being.

It explores the potential of data-driven approaches
to support recovery awareness, informed training
decisions, and athlete well-being.

## Dataset Reference

PMData: A Lifelogging Dataset of Physical Activity
and Health Data.

Simula Research Laboratory.

https://datasets.simula.no/pmdata/

## Portfolio Scope

This repository is a curated technical portfolio
showcase of an academic research project.

It contains selected code samples, analytical utilities,
reported experimental results, and approved visualizations.

The complete source code, dataset integration logic,
feature engineering procedures, model development
pipeline, and detailed experimental configurations
are not publicly distributed.

The repository is not intended to reproduce the
complete original research implementation.

No open-source license is granted for the original
research implementation through this repository.
