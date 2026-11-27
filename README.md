# Airbnb Data Analysis and Exploratory Data Analysis (EDA)

## 1. Project Overview

This project focuses on analysing Airbnb listing data to understand pricing patterns, room types, neighbourhood distribution, and other important factors related to Airbnb properties.

The project uses Python libraries such as Pandas, NumPy, Matplotlib, and Seaborn to perform data preprocessing, statistical analysis, and data visualization.

## 2. Objectives

- To understand and explore the Airbnb dataset.
- To clean the dataset by handling missing and duplicate values.
- To perform data transformation using Pandas and NumPy.
- To calculate statistical measures such as mean, median, and standard deviation.
- To analyse room types and neighbourhood distributions.
- To visualize data using different charts and graphs.
- To identify relationships between numerical features using correlation analysis.

## 3. Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- VS Code
- Git and GitHub

## 4. Project Structure

```text
AirBnb_Data_Insights/
│
├── Airbnb_Open_Data.csv
├── Cleaned_Airbnb.csv
├── Airbnb_Preprocessing.ipynb
├── Airbnb_EDA.ipynb
└── README.md
```

## 5. Data Preprocessing

The following preprocessing techniques are performed:

- Removing unnecessary columns.
- Removing duplicate records.
- Identifying and handling missing values.
- Converting price and service fee columns into numeric format.
- Handling invalid numerical values.
- Applying median imputation for missing numerical values.
- Encoding categorical data.
- Applying logarithmic transformation to price.

## 6. Exploratory Data Analysis (EDA)

The following analysis techniques are used:

- Dataset overview using `head()` and `shape`.
- Statistical summary using `describe()`.
- Mean, median, standard deviation, minimum, and maximum calculations.
- Room type distribution using `value_counts()`.
- Neighbourhood analysis.
- GroupBy analysis to calculate average prices by room type.
- Correlation matrix to understand relationships between numerical columns.

## 7. Data Visualizations

The project includes the following visualizations:

1. Histogram – Airbnb Price Distribution
2. Bar Chart – Room Type Distribution
3. Box Plot – Price by Room Type
4. Scatter Plot – Price vs Number of Reviews
5. Heatmap – Correlation between Numerical Features

## 8. How to Run the Project

**Step 1:** Clone the repository or download the project files.

**Step 2:** Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

**Step 3:** Open the project folder in VS Code.

**Step 4:** Open the Jupyter Notebook files.

**Step 5:** Run the preprocessing notebook first to generate `Cleaned_Airbnb.csv`.

**Step 6:** Run the EDA notebook to view the statistical analysis and visualizations.

## 9. Conclusion

Through this project, I learned how to perform data preprocessing and exploratory data analysis using Python. I also understood how statistical measures and visualizations help in identifying patterns, analysing Airbnb prices, and understanding the distribution of listings across different room types and neighbourhoods.

This project helped me improve my practical knowledge of Pandas, NumPy, Matplotlib, and Seaborn.

---

**Project Type:** MCA Data Science Practical  
**Domain:** Data Analysis and Exploratory Data Analysis