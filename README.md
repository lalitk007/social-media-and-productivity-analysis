# Social Media and Productivity Analysis

**Exploring Digital Habits, Well-being, and Work Productivity using Python, Statistical Analysis, Data Visualization, and Machine Learning.**

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![Data Analytics](https://img.shields.io/badge/Field-Data%20Analytics-green)
![Machine Learning](https://img.shields.io/badge/Focus-Machine%20Learning-purple)

**Author:** Lalit Kumer  
**Project Type:** Data Analytics Mini Project

---

## 1. Project Overview

Social media has become an important part of everyday life and may influence work habits, productivity, sleep, stress, and overall well-being.

This project explores the relationship between daily social media usage and productivity using Python, statistical analysis, data visualization, and machine-learning techniques.

The analysis considers factors such as screen time, notifications, preferred platforms, sleep habits, stress levels, work hours, and digital well-being to identify patterns in actual and perceived productivity.

## 2. Problem Statement

Increasing social media usage has raised concerns about its relationship with productivity and digital well-being. Digital habits, sleep, stress, and work-related factors may also be associated with productivity.

This project aims to analyse these relationships and identify meaningful patterns using statistical and machine-learning methods.

## 3. Dataset Description

**Dataset:** [Social Media vs Productivity](https://huggingface.co/datasets/RON2105/Social_Media_vs_Productivity)

**Source:** Hugging Face Datasets  
**Dataset Repository:** `RON2105/Social_Media_vs_Productivity`

The dataset contains information related to social media usage, personal habits, work patterns, productivity, and well-being.

Key variable categories include:

- **Social Media Usage:** Daily usage, preferred platform, and notifications.
- **Demographics:** Age and other demographic information.
- **Work Patterns:** Job type and working hours.
- **Digital Habits:** Screen time before sleep, focus apps, and offline hours.
- **Well-being:** Sleep, stress, burnout, and digital well-being.
- **Productivity:** Actual productivity and perceived productivity.
- **Job Satisfaction:** Self-reported job satisfaction.

The notebook inspects the loaded dataset to verify its actual dimensions, columns, and data types.

## 4. Project Objectives

- Load, explore, clean, and prepare the dataset.
- Apply Python, NumPy, and Pandas for data analysis.
- Perform exploratory data analysis (EDA).
- Calculate descriptive statistics and detect outliers.
- Apply probability, distributions, sampling, and hypothesis testing.
- Analyse relationships between social media usage and productivity.
- Build and evaluate machine-learning models.
- Interpret findings and prepare a final analytical report.

## 5. Technologies and Libraries

| Technology | Purpose |
|---|---|
| Python | Programming and analysis |
| NumPy | Numerical computations |
| Pandas | Data manipulation |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| SciPy | Statistical tests |
| Statsmodels | Statistical analysis and regression |
| Scikit-learn | Machine learning |
| Jupyter Notebook | Interactive development |

## 6. Analysis and Methodology

### 6.1 Data Loading and Exploration
- Load the dataset.
- Examine rows, columns, data types, and dataset structure.
- Identify missing values and duplicate records.
- Review unique values and basic information.

### 6.2 Data Cleaning and Preparation
- Handle missing values.
- Remove duplicate records where appropriate.
- Correct data types.
- Identify inconsistent values.
- Prepare variables for statistical analysis and modelling.

### 6.3 Exploratory Data Analysis (EDA)
- Analyse social media usage patterns.
- Examine productivity across different groups.
- Explore relationships between digital habits and well-being.
- Identify trends using descriptive statistics and visualizations.

### 6.4 Descriptive Statistics and Outlier Analysis
- Mean, median, and mode.
- Variance and standard deviation.
- Quartiles and interquartile range (IQR).
- Skewness and kurtosis.
- Outlier detection using the IQR method.

### 6.5 Probability and Statistical Distributions
- Basic and conditional probability.
- Bayes' theorem.
- Normal distribution.
- Z-scores and Q-Q plots.

### 6.6 Correlation and Relationship Analysis
- Pearson correlation.
- Spearman rank correlation.
- Covariance.
- Correlation analysis between social media usage, productivity, and well-being variables.

### 6.7 Sampling and Central Limit Theorem
- Random sampling.
- Repeated sampling.
- Sample mean distributions.
- Central Limit Theorem (CLT).

### 6.8 Hypothesis Testing
- One-sample t-test.
- Independent Welch's t-test.
- Paired t-test.
- Chi-square goodness-of-fit test.
- Chi-square test of independence.
- One-way ANOVA.
- Confidence interval analysis.

### 6.9 Group-wise Productivity Analysis

Compare actual productivity across social-use bands, preferred platforms, job types, and digital-wellbeing groups using group sizes, means, medians, and box plots.

Apply ANOVA and chi-square tests to examine group differences and categorical associations. Check test assumptions and expected cell frequencies before interpreting results.

### 6.10 Regression and Machine Learning
- Baseline prediction.
- Simple linear regression.
- Multiple linear regression.
- Train-test split.
- Model evaluation using MAE, RMSE, and R².
- Actual versus predicted values.
- Residual analysis.

## 7. Key Areas of Analysis

The project focuses on understanding:

- Whether social media usage is associated with actual productivity.
- Differences between actual and perceived productivity.
- Relationships between screen time and sleep habits.
- Associations between notifications and productivity.
- Differences in productivity across preferred platforms and job types.
- Relationships between stress, burnout, and productivity.
- The role of digital well-being and offline activities.

## 8. Data Visualizations

The notebook uses visualizations to communicate patterns and relationships, including:

- Histograms and distribution plots.
- Box plots and violin plots.
- Bar charts and count plots.
- Scatter plots.
- Correlation heatmaps.
- Pair plots.
- Actual versus predicted plots.
- Regression and residual plots.

## 9. Machine Learning Evaluation

Regression models are evaluated using:

| Metric | Purpose |
|---|---|
| MAE | Measures average absolute prediction error |
| RMSE | Measures the square root of average squared prediction error |
| R² Score | Measures the proportion of target variance explained by the model |

The dataset is divided into training and testing sets to evaluate model performance on unseen observations.

## 10. Repository Structure

```text
social-media-and-productivity-analysis/
│
├── Social_Media_vs_Productivity_Data_Analytics_Mini_Project.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## 11. How to Run the Project

### Option 1: Google Colab

1. Open [Google Colab](https://colab.research.google.com/).
2. Upload the project notebook.
3. Run the notebook cells sequentially.
4. Ensure an internet connection is available for dataset loading.

### Option 2: Run Locally

**Step 1: Clone the repository**

```bash
git clone https://github.com/YOUR-USERNAME/social-media-and-productivity-analysis.git
```

**Step 2: Navigate to the project directory**

```bash
cd social-media-and-productivity-analysis
```

**Step 3: Install dependencies**

```bash
pip install -r requirements.txt
```

**Step 4: Launch Jupyter Notebook**

```bash
jupyter notebook
```

**Step 5:** Open the project notebook and run the cells sequentially.

## 12. Requirements

The project uses the following Python libraries:

```text
numpy
pandas
matplotlib
seaborn
scipy
statsmodels
scikit-learn
jupyter
```

Install them using:

```bash
pip install -r requirements.txt
```

## 13. Limitations

- The analysis depends on the quality and completeness of the available dataset.
- Self-reported information may contain reporting or measurement bias.
- Observational data cannot establish causal relationships.
- Statistical tests depend on their respective assumptions.
- Machine-learning performance depends on data quality, feature selection, and model configuration.
- Findings should be interpreted within the scope of the available dataset.

## 14. Conclusion

This project applies data analytics, statistical methods, visualization, and machine learning to explore the relationship between social media usage, digital habits, and work productivity.

It examines how different usage patterns and well-being factors are associated with actual and perceived productivity. The project also demonstrates an end-to-end analytical workflow, from data preparation and exploratory analysis to statistical testing, predictive modelling, and reporting.

The findings are intended to provide analytical insights into digital habits and productivity rather than establish cause-and-effect relationships.

## 15. References

- **Dataset:** [Social Media vs Productivity – Hugging Face](https://huggingface.co/datasets/RON2105/Social_Media_vs_Productivity)
- **Python Documentation:** https://docs.python.org/3/
- **NumPy Documentation:** https://numpy.org/doc/
- **Pandas Documentation:** https://pandas.pydata.org/docs/
- **Matplotlib Documentation:** https://matplotlib.org/stable/
- **Seaborn Documentation:** https://seaborn.pydata.org/
- **SciPy Documentation:** https://docs.scipy.org/doc/scipy/
- **Scikit-learn Documentation:** https://scikit-learn.org/stable/

---

**Developed by Lalit Kumer**  
