# Market_Size_of_EV-s
# 🚗 Market Size Analysis of Electric Vehicles (EVs)

## 📌 Project Overview

The **Market Size Analysis of Electric Vehicles (EVs)** is a Data Analytics project developed using Python. The primary objective is to analyze electric vehicle registration data and understand the growth, distribution, and adoption patterns of electric vehicles across different geographical locations in the United States.

This project focuses on identifying popular EV manufacturers, vehicle models, electric vehicle types, geographical distribution, and electric driving ranges through data cleaning, exploratory data analysis (EDA), and data visualization.

The analysis provides meaningful insights into the EV market and helps understand potential business opportunities in the electric vehicle industry.

---

## 🎯 Project Objectives

- Analyze electric vehicle registration data to understand EV market distribution.
- Identify the most popular electric vehicle manufacturers and models.
- Compare Battery Electric Vehicles (BEV) and Plug-in Hybrid Electric Vehicles (PHEV).
- Analyze EV registrations across different cities and counties.
- Examine electric driving ranges of different vehicle models.
- Understand Clean Alternative Fuel Vehicle (CAFV) eligibility.
- Generate meaningful insights through exploratory data analysis and visualization.
- Support data-driven decisions related to EV market opportunities and charging infrastructure planning.

---

## 📂 Dataset Information

**Dataset Name:** Electric Vehicle Population Data

**Dataset Domain:** Electric Vehicle Industry

**Geographical Coverage:** Washington State, United States

The dataset contains information about registered electric vehicles, including their manufacturers, models, registration locations, electric ranges, and vehicle classifications.

### Important Dataset Columns

| Column Name | Description |
|---|---|
| County | County where the vehicle is registered |
| City | City of vehicle registration |
| State | Registered state |
| Postal Code | Location postal code |
| Model Year | Vehicle manufacturing model year |
| Make | Vehicle manufacturer |
| Model | Electric vehicle model |
| Electric Vehicle Type | BEV or PHEV classification |
| CAFV Eligibility | Clean Alternative Fuel Vehicle eligibility |
| Electric Range | Maximum electric driving range in miles |
| Base MSRP | Manufacturer's suggested retail price |
| Legislative District | Legislative district information |
| DOL Vehicle ID | Vehicle identification reference |
| Vehicle Location | Geographical location |
| Electric Utility | Electricity provider |
| 2020 Census Tract | Census geographical information |

---

## 🛠️ Technologies & Libraries Used

The project uses Python and its data analytics libraries to perform data processing, analysis, and visualization.

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Scikit-learn | Machine learning library |

### Python Libraries

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
```

---

## ⚙️ Project Workflow

The project follows a structured data analytics workflow.

1. **Data Collection:** Obtaining the Electric Vehicle Population dataset.
2. **Data Loading:** Importing the dataset using Python and Pandas.
3. **Data Understanding:** Exploring the dataset structure, columns, data types, and statistical information.
4. **Data Cleaning:** Identifying missing values, handling duplicates, and performing preprocessing.
5. **Exploratory Data Analysis:** Analyzing EV manufacturers, models, vehicle types, and geographical distributions.
6. **Data Visualization:** Creating charts and graphs using Matplotlib.
7. **Insights Generation:** Identifying EV market patterns and potential business opportunities.

---

## 🧹 Data Cleaning & Preprocessing

Data cleaning is an important stage of this project because it helps improve data quality and reliability.

The following operations were performed:

- Loaded the dataset using Pandas.
- Inspected dataset structure using `head()`, `info()`, and `describe()`.
- Checked missing values using `isnull().sum()`.
- Handled missing categorical values using mode-based replacement where appropriate.
- Identified duplicate records using `duplicated()`.
- Removed duplicate records using `drop_duplicates()`.
- Reviewed the cleaned dataset and its columns.

### Sample Python Code

**1. Loading the Dataset**

```python
df = pd.read_csv('Electric_Vehicle_Population_Data.csv')
```

**2. Understanding the Dataset**

```python
df.head()
df.info()
df.shape
df.describe()
```

**3. Checking Missing Values**

```python
df.isnull().sum()
```

**4. Identifying Duplicate Records**

```python
df.duplicated().sum()
```

**5. Removing Duplicate Records**

```python
df.drop_duplicates(inplace=True)
```

---

## 📊 Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand the dataset and identify important patterns and trends in the electric vehicle market.

### Key Areas of Analysis

**1. Electric Vehicle Type Analysis**

- Analyzed Battery Electric Vehicles (BEV).
- Analyzed Plug-in Hybrid Electric Vehicles (PHEV).
- Compared the distribution of different EV types.

**2. Manufacturer Analysis**

- Identified manufacturers with higher vehicle registrations.
- Compared EV registration counts across different manufacturers.
- Examined the competitive distribution of the EV market.

**3. Vehicle Model Analysis**

- Identified popular electric vehicle models.
- Compared model registration counts.
- Examined popular models across the five cities with the highest EV registrations.

**4. Geographical Analysis**

- Analyzed EV registrations by city and county.
- Identified locations with higher EV adoption.
- Examined geographical distribution patterns.

**5. Electric Range Analysis**

- Examined electric driving ranges.
- Compared vehicle range information across different models.
- Explored the relationship between vehicle characteristics and electric range.

**6. CAFV Eligibility Analysis**

- Examined Clean Alternative Fuel Vehicle eligibility categories.
- Analyzed the distribution of vehicles across eligibility classifications.

---

## 📈 Data Visualization

Matplotlib was used to represent analytical findings through charts and graphs.

The visualization analysis focuses on:

- Electric Vehicle Type Distribution.
- EV Manufacturer Registration Comparison.
- Popular Electric Vehicle Models.
- City-wise EV Registration Distribution.
- Electric Range Analysis.
- CAFV Eligibility Distribution.

These visualizations make it easier to understand EV market patterns and communicate analytical findings.

---

## 💡 Key Business Insights & Applications

The analysis provides a foundation for understanding the electric vehicle market and identifying potential business opportunities.

| Analysis | Business Application |
|---|---|
| Manufacturer distribution | Competitor analysis |
| Popular EV models | Product and market strategy |
| City-wise EV registrations | Charging station planning |
| Electric vehicle types | Market segmentation |
| Electric driving range | Customer preference analysis |
| CAFV eligibility | Clean energy policy analysis |

### Real-World Business Applications

- **Automotive Companies:** Understand popular manufacturers and vehicle models.
- **Charging Infrastructure Providers:** Identify locations with higher EV registrations.
- **Government Organizations:** Understand EV adoption patterns for policy planning.
- **Market Research Teams:** Analyze market distribution and identify potential opportunities.
- **Business Analysts:** Convert registration data into meaningful business insights.

---

## 📁 Repository Structure

```text
Market_Size_of_EV-s/
│
├── Market_Size_of_EV's.ipynb
│   └── Python notebook containing data cleaning,
│       exploratory data analysis and visualizations.
│
├── Market_Size_of_EV's.ipynb - Colab.pdf
│   └── PDF version of the executed notebook.
│
└── README.md
    └── Project documentation.
```

---

## ▶️ How to Run This Project

Follow these steps to run the project on your local machine.

### Step 1: Clone the Repository

```bash
git clone https://github.com/shaikashraf2000/Market_Size_of_EV-s.git
```

### Step 2: Navigate to the Project Folder

```bash
cd Market_Size_of_EV-s
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Open the Notebook

Open `Market_Size_of_EV's.ipynb` and execute the cells to explore the data cleaning, analysis, and visualization process.

**Note:** Ensure the original dataset is available in the appropriate project directory before executing the notebook.

---

## 📚 Skills Demonstrated

Through this project, I demonstrated practical knowledge of:

- Python Programming
- Pandas Data Manipulation
- NumPy Fundamentals
- Data Cleaning and Preprocessing
- Handling Missing Values
- Duplicate Identification and Removal
- Exploratory Data Analysis (EDA)
- Statistical Analysis
- Data Visualization
- Business and Market Analysis
- Data-Driven Decision Making

---

## 🚀 Future Enhancements

The project can be extended with additional analytical capabilities:

- Develop an interactive Power BI dashboard for EV market analysis.
- Perform advanced statistical analysis of EV adoption trends.
- Implement machine learning models to forecast future EV registrations.
- Analyze year-wise EV adoption and growth rates.
- Build geographical visualizations to identify potential charging station locations.
- Perform deeper market-share analysis across manufacturers.

---

## 👨‍💻 Author

**Shaik Ashraf**

Aspiring Data Analyst | Python | SQL | Excel | Power BI

- **GitHub:** [shaikashraf2000](https://github.com/shaikashraf2000)
- **LinkedIn:** [Shaik Ashraf](https://www.linkedin.com/in/shaik-ashraf-830156275/)

---

## ⭐ Conclusion

The Market Size Analysis of Electric Vehicles project demonstrates how Python-based data analytics can be used to understand the electric vehicle industry.

By performing data cleaning, exploratory data analysis, and visualization, this project helps identify EV registration patterns, manufacturer distribution, popular vehicle models, and geographical adoption trends.

The project provides practical experience in transforming raw datasets into meaningful information that can support business analysis and data-driven decision-making.

**If you find this project useful, feel free to explore the repository and share your feedback!**
