# IBM_Cognos_Netflix_Dashboard

# Netflix Content Analysis Dashboard

## Project Overview
This project focuses on analysing Netflix content using Python and IBM Cognos Analytics. The original Netflix dataset is cleaned and prepared using Python before being used to create an interactive dashboard in IBM Cognos.

## Tools & Technologies
- Python
- Pandas
- Pathlib
- IBM Cognos Analytics
- CSV Dataset

## Project Methodology
1. Collected the Netflix titles dataset (`netflix_titles.csv`).
2. Loaded the dataset using Python and Pandas.
3. Removed duplicate records using `show_id`.
4. Cleaned text columns and handled missing values.
5. Converted date information and extracted year and month.
6. Extracted numeric duration values and duration units.
7. Exported the cleaned dataset as `netflix_cleaned.csv`.
8. Imported the prepared data into IBM Cognos Analytics.
9. Created an interactive dashboard for data analysis.

## Dashboard Features
- Total Netflix Titles KPI
- Movies KPI
- TV Shows KPI
- Movies vs TV Shows Pie Chart
- Netflix Content Added Over Time Line Chart
- Content Distribution by Rating Bar Chart
- Type, Country and Release Year Filters

## Project Objective
The main objective is to transform raw Netflix data into meaningful information through data cleaning, analysis and visualisation.

## Student Details
- **Name:** Mahi Garg
- **Roll Number:** 2601940039
- **University:** KR Mangalam University
- **Course:** MCA – Artificial Intelligence & Machine Learning
- **Subject:** Data Visualisation

## Conclusion
This project demonstrates the use of Python for data preparation and IBM Cognos Analytics for interactive dashboard development. It provides a visual understanding of Netflix content distribution and trends.
