# Automobile Dataset Analysis – Week 11

## Project Overview

This project focuses on cleaning and preprocessing an Automobile Dataset using Python in Google Colab.

The main objective is to handle missing values, convert data types, create new features, and perform basic statistical analysis to prepare the dataset for further visualization and analysis.

## Dataset

- **Dataset Name:** Automobile Dataset
- **Source:** Kaggle
- **Input File:** `Automobile_data.csv`
- **Output File:** `automobile_cleaned.csv`

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Tasks Performed

### Task 1: Import and Load Dataset
- Imported the required Python libraries.
- Uploaded the automobile CSV dataset.
- Loaded the dataset using Pandas.
- Displayed the first and last five records.
- Checked dataset dimensions and column names.

### Task 2: Dataset Inspection
- Examined dataset information using `info()`.
- Generated statistical summaries using `describe()`.
- Identified numerical and categorical columns.

### Task 3: Missing Value Detection
- Replaced `?` symbols with NaN values.
- Identified missing values in each column.
- Calculated missing value percentages.
- Identified columns with more than 20% missing values.

### Task 4: Missing Value Treatment
Handled missing values in the following columns:
- Horsepower
- Peak RPM
- Bore
- Stroke
- Price

Used manufacturer-wise median imputation and overall median as a fallback.

### Task 5: Data Type Conversion
Converted the required columns into numerical data types:
- Horsepower – Integer
- Peak RPM – Float
- Price – Float
- Bore – Float
- Stroke – Float

### Task 6: Feature Engineering – Power-to-Weight Ratio

Created a new feature called `power_to_weight_ratio`.

**Formula:**

Power-to-Weight Ratio = (Horsepower / Curb Weight) × 1000

This feature helps compare vehicle power relative to its weight.

### Task 7: Feature Engineering – Combined MPG

Created a new feature called `combined_mpg`.

**Formula:**

Combined MPG = (City MPG + Highway MPG) / 2

This feature represents the average of city and highway fuel efficiency.

### Task 8: Body Style Analysis

Grouped automobiles based on body style and calculated average values for:
- Horsepower
- Engine Size
- Curb Weight
- Price
- Combined MPG

### Task 9: Engine Location Analysis

Grouped automobiles based on engine location and calculated average values for:
- Horsepower
- Engine Size
- Curb Weight
- Price

### Task 10: Data Validation and Export
- Checked remaining missing values.
- Identified duplicate records.
- Removed duplicate records.
- Verified the newly created features.
- Exported the cleaned dataset as `automobile_cleaned.csv`.

## Project Output

The final cleaned dataset is:

`automobile_cleaned.csv`

This file is used as the input dataset for **Week 12 – Automobile Data Visualization, Performance & Pricing Trade-Offs**.

## How to Run the Project

1. Open Google Colab.
2. Create a new notebook.
3. Copy the Week 11 Python code into separate cells.
4. Run the cells in order.
5. Upload `Automobile_data.csv` when prompted.
6. Execute all remaining cells.
7. Download the generated `automobile_cleaned.csv` file.

## Conclusion

This project demonstrates the importance of data cleaning and preprocessing in data analysis. Missing values were handled, numerical data types were converted, and new features were created.

The cleaned dataset is now ready for further statistical analysis and visualization in Week 12.

---

**Project:** Automobile Dataset Analysis  
**Week:** 11  
**Subject:** Data Visualization
