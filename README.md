# Applied Statistics Assessment – December 2026

**Author**: Orla Woods

## Project Overview

This repository contains my Applied Statistics assessment for December 2026.

The project investigates and analyses the Iris dataset, which contains measurements of 150 iris flowers across three species: Setosa, Versicolor and Virginica.

The analysis focuses on petal length and petal width, using descriptive statistics, data visualisation and statistical hypothesis testing to investigate differences and relationships within the dataset.

## Dataset

The Iris dataset contains the following measurements:

Sepal length (cm)
Sepal width (cm)
Petal length (cm)
Petal width (cm)

There are 150 observations, comprising 50 flowers from each of the three species.

The dataset was obtained from the Seaborn GitHub repository.

A copy of the dataset is included in the repository in the data folder.

## Analysis

The assessment is divided into four main problems:

Exploring Petal Length: Histograms, normal distribution curves, Q-Q plots, means and standard deviations.
Correlation Between Petal Length and Petal Width: Pearson correlation coefficients, scatter plots and linear regression.
Comparing Species Using t-Tests: Levene's test for equality of variances and independent-samples t-tests.
Comparing Species Using ANOVA: One-way ANOVA, Welch's ANOVA and Games-Howell post-hoc comparisons.

The analysis uses Python libraries to perform statistical calculations, create visualisations and interpret the results.

## Repository Structure

applied-statistics/
│
├── README.md
├── requirements.txt
├── AGENTS.md
├── problems.ipynb
│
└── data/
    └── iris.csv

## Technologies and Libraries

The project uses Python and the following libraries:

NumPy – numerical calculations.
Pandas – data handling and analysis.
SciPy – statistical tests and calculations.
Matplotlib – data visualisation.
Seaborn – statistical plots.
Pingouin – Games-Howell post-hoc testing.

## Running the Notebook
Clone or download this repository.
Install the required Python packages using:

`pip install -r requirements.txt`

Open the Jupyter notebook:

`jupyter notebook`

Open `problems.ipynb` and run the cells in order.
 
## References

References to statistical methods, Python libraries and other sources are provided as hyperlinks within the Jupyter notebook, alongside the relevant explanations and code.

## AI Assistance and Project Guidelines

This project uses AI as a learning and programming aid to support understanding, debugging and improvement of code.

The repository includes an AGENTS.md file containing guidelines for AI assistance when working on this assessment.

These guidelines are intended to:

Support independent learning and problem-solving.
Explain statistical concepts and unfamiliar code.
Assist with debugging and improving student-written code.
Provide guidance and small code examples where appropriate.
Encourage understanding of the methods and code used in the assessment.

AI assistance is used to support the development of the assessment rather than replace independent work. The final submission should reflect the student's own understanding and development.

The AGENTS.md file also provides guidance on writing style, code readability, mathematical notation and keeping explanations clear and concise.
