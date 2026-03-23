# Titanic Survival Analysis

## Project Overview
This project analyzes the famous Titanic dataset to understand what factors influenced passenger survival. The analysis includes data cleaning, exploratory data analysis, and visualizations to identify patterns in survival rates.

## Dataset
The dataset contains 891 passenger records with features including:
- **Survival**: 0 = No, 1 = Yes
- **Pclass**: Passenger class (1st, 2nd, 3rd)
- **Sex**: Gender
- **Age**: Age in years
- **SibSp**: Number of siblings/spouses aboard
- **Parch**: Number of parents/children aboard
- **Fare**: Ticket fare
- **Embarked**: Port of embarkation (C = Cherbourg, Q = Queenstown, S = Southampton)

## Key Findings

### 1. Gender Impact
- **Females**: 74.20% survival rate
- **Males**: 18.89% survival rate
- Women were **3.9x more likely** to survive than men

### 2. Class Impact
- **1st Class**: 62.96% survival rate
- **2nd Class**: 47.28% survival rate
- **3rd Class**: 24.24% survival rate
- 1st class passengers were **2.6x more likely** to survive than 3rd class

### 3. Age Impact
- **Children (0-12)**: 57.97% survival rate
- **Teens (13-18)**: 42.86% survival rate
- **Adults (19-35)**: 35.33% survival rate
- **Middle Age (36-60)**: 40.00% survival rate
- **Seniors (60+)**: 22.73% survival rate
- Children were **2.6x more likely** to survive than seniors

### 4. Combined Insights (Class + Gender)
| Class | Women Survival | Men Survival |
|-------|---------------|--------------|
| 1st Class | 96.8% | 36.9% |
| 2nd Class | 92.1% | 15.7% |
| 3rd Class | 50.0% | 13.5% |

**Most vulnerable group**: 3rd Class Men (13.5% survival)
**Safest group**: 1st Class Women (96.8% survival)

## Visualizations
1. **gender_survival.png** - Bar chart showing survival by gender
2. **class_survival.png** - Bar chart showing survival by passenger class
3. **age_distribution.png** - Histograms of age distribution
4. **combined_survival.png** - Grouped bar chart by class and gender
5. **age_group_survival.png** - Bar chart showing survival by age group

## Technologies Used
- **Python 3.x**
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computations
- **Matplotlib** - Data visualization
- **Seaborn** - Statistical data visualization
- **Jupyter Notebook** - Interactive development

## How to Run This Project

### Prerequisites
pip install pandas numpy matplotlib seaborn jupyter

### Steps
1. Clone this repository
2. Open Jupyter Notebook
3. Run `titanicdataset.ipynb`
4. View the visualizations in the `titanic_visualizations` folder

## Files in This Repository
- `titanicdataset.ipynb` - Complete analysis notebook
- `titanic_cleaned.csv` - Cleaned dataset
- `titanic_analysis_summary.txt` - Text summary of findings
- `titanic_analysis_report.html` - Interactive HTML report
- `titanic_visualizations/` - Folder containing all PNG visualizations

## Conclusion
This analysis reveals that **gender, socioeconomic class, and age** were the most significant factors affecting survival on the Titanic. The "women and children first" protocol is clearly visible in the data, along with class-based disparities in access to lifeboats.

## Author
Vishw

## Date
March 23, 2026
