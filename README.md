# Global Cancer Patients – Exploratory Data Analysis (EDA)

## About the Project

This project focuses on Exploratory Data Analysis (EDA) of a global cancer patient dataset containing **50,000 patient records from 2015 to 2024**.

The objective is to explore patterns and relationships between cancer severity, patient demographics, lifestyle habits, environmental factors, treatment costs, and survival outcomes.

The project also uses statistical analysis and machine learning techniques to investigate factors associated with cancer severity and patient survival.

## Project Objectives

### 1. Exploratory Data Analysis

- Understand the dataset and its structure.
- Identify missing values and duplicate records.
- Analyze cancer distribution across countries and age groups.
- Explore relationships between lifestyle factors and cancer severity.
- Visualize trends using graphs.

### 2. Statistical Analysis

- Analyze relationships between risk factors and cancer severity.
- Perform correlation analysis using Pearson and Spearman methods.
- Use statistical tests such as Shapiro-Wilk, ANOVA, and Kruskal-Wallis tests.
- Examine relationships between treatment costs and survival years.
- Investigate interactions between selected risk factors.

### 3. Machine Learning

- Apply Random Forest Regression.
- Explore feature importance.
- Use train-test splitting for model evaluation.
- Apply GridSearchCV for hyperparameter tuning.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| NumPy | Numerical operations |
| Pandas | Data manipulation |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| SciPy | Statistical testing |
| Scikit-learn | Machine learning |
| Statsmodels | Statistical modelling |
| Jupyter Notebook | Interactive analysis |

## Project Structure

```text
cancer_data_EDA/
│
├── main.ipynb
├── global_cancer_patients_2015_2024.csv
├── problem_statement.txt
├── requirements.txt
└── README.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/SoumyaJain1407/cancer_data_EDA.git
```

### 2. Navigate to the project folder

```bash
cd cancer_data_EDA
```

### 3. Create a virtual environment

```bash
python3 -m venv .venv
```

### 4. Activate the virtual environment (macOS)

```bash
source .venv/bin/activate
```

### 5. Install the required libraries

```bash
python3 -m pip install -r requirements.txt
```

### 6. Open the project in VS Code

Open the project folder in VS Code, then open `main.ipynb`.

Select the Python interpreter from the `.venv` environment. If prompted, select or install the Jupyter kernel, then run the notebook cells in order.

## How to Run

1. Install Python and VS Code.
2. Install the dependencies using `requirements.txt`.
3. Open `main.ipynb`.
4. Select the project's virtual environment as the notebook kernel.
5. Run the notebook cells sequentially.
6. Explore the visualizations, statistical results, and machine learning outputs.

## Learning Outcomes

Through this project, I explored:

- Data cleaning and preprocessing.
- Exploratory Data Analysis.
- Data visualization.
- Statistical hypothesis testing.
- Correlation and regression analysis.
- Machine learning using Random Forest.
- Model evaluation and hyperparameter tuning.


