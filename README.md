
# Cruise Booking & Revenue Intelligence Analysis

## Project Overview

This project focuses on Exploratory Data Analysis (EDA) of cruise booking data to understand booking patterns, revenue trends, customer behaviour, and differences across cruise companies.

Using Python, the project explores cruise booking records, identifies trends, examines relationships between numerical variables, and generates meaningful business insights through statistical analysis and data visualization.

## Project Objectives

- Understand cruise booking and revenue data.
- Analyze booking patterns across cruise companies.
- Explore revenue distribution across routes, packages, and suite types.
- Compare booking trends across different companies.
- Examine relationships between passenger count, stay duration, and booking revenue.
- Analyze revenue patterns across booking sources and guest countries.
- Identify unusual observations using statistical techniques.
- Perform statistical hypothesis testing.
- Develop a baseline machine learning model for revenue prediction.

## Dataset Overview

- **Total Records:** 77,040
- **Cruise Companies:** 8
- **Domain:** Cruise Booking and Revenue Analytics

The dataset contains information about:
- Cruise companies
- Booking and travel details
- Cruise routes
- Passenger information
- Stay duration
- Booking packages
- Suite types
- Booking sources
- Guest countries
- Booking revenue

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn

## Analysis Performed

1. Data inspection and understanding
2. Data cleaning and preprocessing
3. Missing value and duplicate checks
4. Data validation and consistency checks
5. Translation of Spanish column names and category values into English
6. Univariate analysis
7. Bivariate analysis
8. Multivariate analysis
9. Cruise company and route analysis
10. Package and suite type analysis
11. Booking source and guest country analysis
12. Correlation analysis
13. Statistical hypothesis testing using Kruskal-Wallis
14. Outlier detection using the IQR method
15. Revenue normalization per passenger-night
16. Linear Regression modelling with 5-fold cross-validation

## Key Findings

- Stay duration showed a strong positive correlation with booking revenue (approximately 0.711).
- Passengers per booking showed a positive correlation with revenue (approximately 0.588).
- Cunard Line recorded the highest average booking revenue, approximately $7,922.
- Disney Cruise Line recorded an average booking revenue of approximately $2,047.
- IQR-based outlier detection identified 4,450 high-revenue bookings, representing approximately 5.8% of the dataset.
- Around 73% of the identified high-revenue outliers were associated with Cunard Line.
- High-revenue observations were retained because they may represent genuine premium cruise bookings.
- Linear Regression achieved an R² score of approximately 0.955 using 5-fold cross-validation.

## Conclusion

This project explores cruise booking and revenue patterns through comprehensive exploratory data analysis, focusing on cruise companies, routes, passenger behaviour, booking characteristics, and revenue distribution.

The analysis combines data cleaning, statistical testing, correlation analysis, outlier detection, and baseline machine learning to identify meaningful patterns and understand the factors associated with cruise booking revenue.

---

**Project Type:** Exploratory Data Analysis (EDA) and Predictive Modelling  
**Domain:** Cruise Booking and Revenue Analytics
