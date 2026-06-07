# Netflix Data Analysis

## Project Overview

This project analyzes Netflix Movies and TV Shows data using Python, Pandas, SQLite3, and Matplotlib. The objective is to explore Netflix's content library, identify content trends, analyze ratings, countries, and release patterns, and generate business insights through Exploratory Data Analysis (EDA).

---

## Tools & Technologies

- Python
- Pandas
- NumPy
- SQLite3
- Matplotlib
- Jupyter Notebook

---

## Dataset Information

- Dataset: Netflix Movies and TV Shows
- Records: 8,807
- Columns: 12

Key Columns:

- show_id
- type
- title
- director
- cast
- country
- date_added
- release_year
- rating
- duration
- listed_in
- description

---

## Project Workflow

### Phase 1: Data Understanding

- Dataset inspection
- Data types analysis
- Missing value analysis
- Duplicate value check

### Phase 2: Data Cleaning

- Handled missing values
- Converted date columns to datetime format
- Created year_added feature
- Prepared dataset for analysis

### Phase 3: SQLite Integration

- Created SQLite database
- Imported dataset into SQLite
- Performed SQL queries for analysis

### Phase 4: Exploratory Data Analysis

- Movies vs TV Shows
- Top 10 Countries by Content
- Content Added Over Time
- Rating Distribution
- Release Year Trend

### Phase 5: SQL Analysis

- Content count by type
- Top countries by content
- Top release years
- Top ratings
- Top directors

---

## Key Insights

- Movies significantly outnumber TV Shows on Netflix.
- The United States contributes the largest share of Netflix content.
- Netflix experienced rapid content growth between 2016 and 2020.
- TV-MA and TV-14 are among the most common content ratings.
- Most titles were released in recent years, highlighting Netflix's focus on modern content.

---

## Project Structure

```text
Netflix_Data_Analysis/
│
├── data/
│   └── netflix_titles.csv
│
├── database/
│   └── netflix.db
│
├── notebooks/
│   └── Netflix_EDA_Project.ipynb
│
├── outputs/
│
├── README.md
└── requirements.txt
```

---

## Skills Demonstrated

- Data Cleaning
- Exploratory Data Analysis (EDA)
- SQL Queries
- SQLite Database Management
- Data Visualization
- Business Insight Generation
- Python Programming

---

## Author

**Aayushi Shah**

Aspiring Data Analyst | Python | SQL | Power BI | Excel | Data Visualization