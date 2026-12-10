# 🎬 Netflix Data Cleaning Using Python, Pandas & NumPy

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning-150458)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Analysis-013243)
![Google Colab](https://img.shields.io/badge/Platform-Google%20Colab-orange)

## 📌 Project Overview

This project was completed as part of **Day 1 of my internship**. The objective was to explore, clean, and preprocess the Netflix Movies and TV Shows dataset using Python libraries, primarily Pandas and NumPy.

The project focuses on improving data quality, handling missing values, identifying duplicates, standardizing data, and preparing the dataset for further analysis.

## 🎯 Project Objectives

- Understand the structure of a real-world dataset.
- Identify and handle missing values.
- Detect duplicate records.
- Clean and standardize column names and text values.
- Convert date columns into appropriate formats.
- Extract meaningful features from existing columns.
- Perform numerical analysis using NumPy.
- Export the cleaned dataset for further use.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations and analysis |
| Google Colab | Development environment |
| Git & GitHub | Version control and project hosting |

## 📂 Dataset Information

The dataset contains information about Netflix movies and TV shows, including:

- Show ID
- Content Type
- Title
- Director
- Cast
- Country
- Date Added
- Release Year
- Rating
- Duration
- Genre
- Description

**Original dataset:** 8,807 records and 12 columns.

## 🔍 Data Cleaning Process

### 1. Data Exploration
- Loaded the CSV dataset using Pandas.
- Examined dataset structure using `head()`, `info()` and `describe()`.
- Checked column names and data types.

### 2. Missing Value Handling
- Identified missing values using `isnull()` and `sum()`.
- Handled missing values in director, cast, country, rating and duration columns.

### 3. Duplicate Detection
- Identified duplicate records.
- Checked duplicate show IDs.
- Removed duplicate show IDs where present.

### 4. Data Standardization
- Standardized column names.
- Removed unnecessary spaces.
- Normalized categorical values.

### 5. Date Processing
- Converted date columns into datetime format.
- Extracted year and month features.

### 6. Feature Engineering
- Separated duration into numerical values and units.
- Created additional columns for analysis.

### 7. NumPy Analysis
- Converted numerical columns into NumPy arrays.
- Calculated mean, median, minimum and maximum values.
- Analyzed movie and TV show counts.

## 📁 Project Structure

```text
Netflix-Data-Cleaning/
│
├── data/
│   ├── netflix_titles_raw.csv
│   └── netflix_final_cleaned.csv
│
├── notebooks/
│   └── Netflix_Data_Cleaning.ipynb
│
├── README.md
│
└── requirements.txt
```

## 📊 Project Results

- Explored 8,807 Netflix records.
- Identified missing values across dataset columns.
- Standardized text and categorical fields.
- Processed date and duration information.
- Created additional analytical features.
- Exported the cleaned dataset into CSV format.

## ▶️ How to Run This Project

**Step 1:** Clone the repository.

```bash
git clone https://github.com/YOUR_USERNAME/Netflix-Data-Cleaning-Internship-Day-1.git
```

**Step 2:** Navigate into the project folder.

```bash
cd Netflix-Data-Cleaning-Internship-Day-1
```

**Step 3:** Install dependencies.

```bash
pip install -r requirements.txt
```

**Step 4:** Open the notebook using Google Colab or Jupyter Notebook.

**Step 5:** Upload the original dataset and execute the notebook cells sequentially.

## 📚 Key Learning Outcomes

- Practical experience with Pandas and NumPy.
- Understanding real-world data quality issues.
- Learning data preprocessing techniques.
- Handling missing values and duplicates.
- Working with numerical arrays.
- Understanding the importance of clean data in data analytics.

## 🚀 Conclusion

This Day 1 internship task provided hands-on experience in data cleaning and preprocessing using Python. It helped strengthen my understanding of Pandas, NumPy, and practical data manipulation techniques.

**This is the beginning of my internship learning journey, with more projects and technical skills to explore!**

---

⭐ If you find this project useful, feel free to explore the repository.

**#Python #Pandas #NumPy #DataCleaning #DataAnalytics #Internship**
