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
The following visualizations were created using Matplotlib and Seaborn:
- Count plots
- Bar plots
- Line plots
- Box plots
- Boxen plots
- Histograms

## Repository Structure

```text
Uber-Data-Analysis/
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
