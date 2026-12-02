# Week 13 - Hotel Booking Demand Analytics

## Project Overview
This project analyzes hotel booking data from City Hotels and Resort Hotels using Python. The main goal is to understand booking patterns, customer behaviour, cancellation rates, and room pricing.

## Dataset
Hotel Booking Demand Dataset containing 119,390 records and 32 columns.

Dataset: Hotel Booking Demand (Kaggle)

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Tasks Performed

### 1. Dataset Exploration
- Loaded the hotel booking dataset.
- Displayed first and last five records.
- Checked rows, columns, and data types.
- Generated statistical summaries.
- Analyzed lead time and reservation status.

### 2. Data Cleaning
- Identified missing values.
- Handled missing values in country, agent, and company.
- Removed duplicate records.
- Checked invalid values.

### 3. Feature Engineering
Created two new columns:
- total_stay_duration
- total_guests

### 4. Reservation Analytics
- Calculated total reservations.
- Analyzed canceled and non-canceled bookings.
- Calculated overall cancellation percentage.
- Compared cancellation rates between City Hotels and Resort Hotels.
- Studied the relationship between lead time and cancellations.

### 5. Outlier Detection
Used the IQR method to identify outliers in:
- Lead Time
- Average Daily Rate (ADR)

Outliers were retained because they may represent genuine booking behaviour and pricing differences.

## Output
- Cleaned hotel booking dataset.
- Data analysis results.
- Cancellation percentage comparison.
- Lead time and ADR visualizations.
- New engineered features.

## Conclusion
This project helps understand hotel reservation patterns, cancellation behaviour, and pricing variations. The analysis can support better booking management and revenue planning.
