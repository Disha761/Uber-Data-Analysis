# Uber Data Analysis

## Project Overview
This project performs Exploratory Data Analysis (EDA) on Uber ride booking data from 2016 using Python. The objective is to explore ride patterns based on booking categories, purposes, time of day, weekdays, months, and trip distances.

## Dataset
The dataset contains the following columns:
- START_DATE
- END_DATE
- CATEGORY
- START
- STOP
- MILES
- PURPOSE

The original dataset contains 1,156 rows and 7 columns. After preprocessing and removing missing values, 413 rows remain for analysis.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Data Preprocessing
The following preprocessing operations were performed:
- Replaced missing values in the PURPOSE column with "NOT".
- Converted START_DATE and END_DATE into datetime format.
- Extracted date and hour information into separate columns.
- Categorized ride times into morning, afternoon, evening, and night.
- Removed rows containing missing values.

## Exploratory Data Analysis

The project explores six key questions:

1. **Ride Categories:** In which category are the most Uber rides booked?
2. **Ride Purposes:** For what purposes do people book Uber rides?
3. **Time of Day:** During which time period are rides booked most frequently?
4. **Monthly Analysis:** How does the maximum ride distance vary across months?
5. **Weekly Analysis:** On which days of the week are rides booked most frequently?
6. **Ride Distance:** What is the distribution of Uber ride distances?

## Visualizations

### 1. Ride Category
[![Ride Category](images/01_ride_category.png)](images/01_ride_category.png)

### 2. Ride Purpose
[![Ride Purpose](images/02_ride_purpose.png)](images/02_ride_purpose.png)

### 3. Time of Day
[![Time of Day](images/03_time_of_day.png)](images/03_time_of_day.png)

### 4. Monthly Ride Distance
[![Monthly Analysis](images/04_monthly_distance_lineplot.png)](images/04_monthly_distance_lineplot.png)

### 5. Weekly Ride Analysis
[![Weekday Rides](images/05_weekday_rides.png)](images/05_weekday_rides.png)

### 6. Ride Distance Distribution
[![Ride Distance](images/06_ride_distance_boxenplot.png)](images/06_ride_distance_boxenplot.png)

[![Distance Under 100 Miles](images/07_ride_distance_under_100_miles.png)](images/07_ride_distance_under_100_miles.png)

[![Distance Under 40 Miles](images/08_ride_distance_under_40_miles_boxenplot.png)](images/08_ride_distance_under_40_miles_boxenplot.png)

[![Distance Histogram](images/09_ride_distance_under_40_miles_histogram.png)](images/09_ride_distance_under_40_miles_histogram.png)
## Repository Structure

```text
Uber-Data-Analysis/
│
├── images/
│   ├── 01_ride_category.png
│   ├── 02_ride_purpose.png
│   ├── 03_time_of_day.png
│   ├── 04_monthly_distance_lineplot.png
│   ├── 05_weekday_rides.png
│   ├── 06_ride_distance_boxenplot.png
│   ├── 07_ride_distance_under_100_miles.png
│   ├── 08_ride_distance_under_40_miles_boxenplot.png
│   └── 09_ride_distance_under_40_miles_histogram.png
│
├── UberDataset (1).csv
├── Uber_Data_Analysis.ipynb
└── README.md
```
## How to Run

1. Clone or download this repository.
2. Install the required libraries:

   `pip install pandas numpy matplotlib seaborn jupyter`

3. Open `Uber_Data_Analysis.ipynb` in Jupyter Notebook or JupyterLab.
4. Run the notebook cells.

## Author
**Disha Joshi**
