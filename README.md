# Assignment #2

## Data Cleaning and Visualization

### Overview

This project analyzes approximately 170 days of realistic gym and fitness progress data.
The objective is to clean the dataset, perform exploratory data analysis (EDA), and create visualizations to answer key questions about weight trends and workout patterns.

---

### Dataset Description

The dataset includes daily records such as:

* Date
* Weight
* Workout duration
* Additional fitness-related metrics

The data represents a continuous fitness tracking period of around 170 days.

---

### Objectives

The analysis answers the following questions:

1. **Is the person's weight decreasing over time?**
2. **Which days of the week show the highest and lowest weight loss?**
3. **Does the person maintain a consistent workout routine throughout the week?**
4. **Do longer workout sessions correspond to greater weight loss?**

---

### Steps Performed

1. **Data Loading**

   * Imported dataset using Pandas
   * Inspected structure and data types

2. **Data Cleaning**

   * Checked for missing values
   * Fixed incorrect data types
   * Handled inconsistencies
   * Created additional useful columns (e.g., weekday)

3. **Exploratory Data Analysis**

   * Time-series visualization of weight
   * Weekly weight loss calculations
   * Workout duration analysis
   * Correlation analysis between workout duration and weight loss

4. **Data Visualization**

   * Line plots
   * Bar charts
   * Scatter plots

---

### 📈 Key Findings

* Weight trend over time was analyzed using time-series visualization.
* Weekly patterns in weight loss were identified.
* Workout consistency across weekdays was evaluated.
* The relationship between workout duration and weight loss was examined.

(See the notebook for detailed results and visualizations.)

---

### Technologies Used

* Python
* Pandas
* Matplotlib
* Jupyter Notebook

---

### Project Structure

```
assignment2-data-cleaning-visualization/
│
├── Python_3_Notebook.ipynb
├── README.md
└── dataset (if included)
```

---

### How to Run

1. Clone the repository:

```
git clone <repository-link>
```

2. Install required libraries:

```
pip install pandas matplotlib
```

3. Open the notebook:

```
jupyter notebook
```

---

### Author

Assignment submission for Data Cleaning and Visualization.
