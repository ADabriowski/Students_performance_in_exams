# Students Performance in Exams Analysis 

Exploratory data analysis of Students Performance in Exams dataset from Kaggle.
The project covers data cleaning, EDA in Python and an interactive dashboard in Power BI.


## Dataset
- Source: [Kaggle - Students Performance in Exams](https://www.kaggle.com/datasets/spscientist/students-performance-in-exams)
- 1,000 Students
- 8 columns: gender, race/ethnicity, parental_level_of_education, lunch, test_preparation_course, math_score, reading_score, writing_score.


## Tools used
- Python 3 (pandas, matplotlib, seaborn)
- Jupyter Notebook
- Power BI Desktop


## Project structure
```
Students_performance_in_exams/
StudentsPerformance.csv              # raw dataset from Kaggle
Students_Performance.ipynb           # data cleaning and EDA
Students_Performance_cleaned.xlsx    # cleaned dataset exported for Power BI
Students_performance_PBI.pbix        # Power BI dashboard
```

## What I did

**1. Data cleaning**
- Dataset was great mantained and created, didn't need to do Data cleaning.

**2. Exploratory Data Analysis**
- Distribution of scores by gender
- Distribution of scores by test preparation course
- Correlation between scores
- Plotting average scores by parental education level

**3. Power BI Dashboard**
- 6 interactive visualizations on one page
- Slicer by gender used to separate charts


## Key findings
- Female students obtained better writing and reading scores
- Male students obtained better scores in math
- Students who completed the test preparation course score higher across all subjects 
- strong correlations between reading and writing scores
- Moderate correlation between math and writing/reading scores
- Parental level of education have impact on students scores
- In all of cases math scores are the lowest

## Dashboard preview
![Dashboard](Students_performance_dashboard.png)