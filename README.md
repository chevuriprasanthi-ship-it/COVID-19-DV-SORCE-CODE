# COVID-19 Data Visualization

## Project Overview

COVID-19 Data Visualization is a data analytics and interactive dashboard project developed under the Computer Science and Engineering (Artificial Intelligence and Machine Learning) department.

The project processes a COVID-19 dataset using Python and Pandas and presents the processed information through an interactive Streamlit dashboard. Plotly is used to generate interactive charts for analyzing COVID-19 cases, deaths, recoveries, and regional comparisons.

The application performs data loading, data validation, data cleaning, data transformation, KPI calculation, data visualization, filtering, and dashboard presentation.

---

## Project Objectives

The main objectives of the project are:

- Load COVID-19 data from a CSV dataset.
- Validate the availability and structure of the dataset.
- Standardize dataset column names.
- Handle invalid and missing numeric values.
- Remove duplicate records.
- Convert date fields into suitable formats.
- Generate year and month fields.
- Calculate COVID-19 Key Performance Indicators.
- Analyze confirmed cases over time.
- Analyze deaths and recoveries over time.
- Compare locations based on confirmed cases.
- Provide interactive date and location filters.
- Display the processed dataset.
- Allow users to download the cleaned dataset.

---

## Technologies Used

### Python

Python is used as the main programming language for implementing the complete data processing and dashboard application.

### Pandas

Pandas is used for:

- Reading the CSV dataset
- Cleaning data
- Converting data types
- Removing duplicate records
- Grouping data
- Aggregating COVID-19 values
- Data transformation

### NumPy

NumPy is included for numerical data processing and numerical operations.

### Plotly

Plotly is used to create interactive visualizations such as:

- Line charts
- Bar charts
- Time-series charts
- Location comparison charts

### Streamlit

Streamlit is used to develop the interactive dashboard interface.

---

## Project Workflow

The project follows the following workflow:

```text
COVID-19 Dataset
       |
       v
Data Loading
       |
       v
Data Validation
       |
       v
Data Cleaning
       |
       v
Data Transformation
       |
       v
KPI Calculation
       |
       v
Data Visualization
       |
       v
Interactive Dashboard
       |
       v
Analytical Insights
