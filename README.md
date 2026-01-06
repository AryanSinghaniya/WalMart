# 🛒 Walmart Sales Data Analysis

<div align="center">

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![SQL](https://img.shields.io/badge/SQL-MySQL%20%7C%20PostgreSQL-orange.svg)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green.svg)
![Status](https://img.shields.io/badge/Status-Active-success.svg)

**An End-to-End Data Analysis Project using Python, SQL, and Business Intelligence**

[Features](#-features) • [Installation](#-installation) • [Usage](#-usage) • [SQL Analysis](#-sql-analysis) • [Results](#-results-and-insights)

</div>

---

## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Architecture](#-project-architecture)
- [Installation](#-installation)
- [Usage](#-usage)
- [Data Pipeline](#-data-pipeline)
- [SQL Analysis](#-sql-analysis)
- [Results and Insights](#-results-and-insights)
- [Project Structure](#-project-structure)
- [Business Questions Solved](#-business-questions-solved)
- [Future Enhancements](#-future-enhancements)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🎯 Project Overview

This project is an **end-to-end data analysis solution** designed to extract critical business insights from Walmart sales data. The project demonstrates proficiency in:

- **Data Engineering**: ETL processes, data cleaning, and transformation
- **Database Management**: Working with both MySQL and PostgreSQL
- **Business Analytics**: Solving real-world business problems using SQL
- **Python Programming**: Data manipulation and analysis using Pandas

The project analyzes **10,000+ sales transactions** across multiple Walmart branches, providing insights into sales trends, customer behavior, payment preferences, and profitability metrics.

---

## ✨ Features

- 🔄 **Automated Data Pipeline**: From raw data to clean, analysis-ready datasets
- 🧹 **Comprehensive Data Cleaning**: Handles duplicates, missing values, and data type conversions
- 📊 **Advanced SQL Analysis**: Complex queries including CTEs, window functions, and aggregations
- 💾 **Dual Database Support**: Compatible with both MySQL and PostgreSQL
- 📈 **Business Intelligence**: Answers 9+ critical business questions
- 📝 **Well-Documented**: Clear code structure with detailed comments
- 🔍 **Reproducible**: Complete setup instructions and requirements

---

## 🛠️ Tech Stack

**Languages & Libraries:**
- Python 3.8+
- Pandas
- NumPy
- SQLAlchemy

**Databases:**
- MySQL
- PostgreSQL

**Tools:**
- Visual Studio Code
- Jupyter Notebook
- Git & GitHub
- Kaggle API

---

## 🏗️ Project Architecture

```
Data Source (Kaggle) → Python (ETL) → Cleaned Data → MySQL/PostgreSQL → SQL Analysis → Business Insights
```

---

## 📥 Installation

### Prerequisites

- Python 3.8 or higher
- MySQL Server (optional)
- PostgreSQL Server (optional)
- Kaggle Account (for data download)

### Step 1: Clone the Repository

```bash
git clone https://github.com/AryanSinghaniya/WalMart.git
cd WalMart
```

### Step 2: Install Required Libraries

```bash
pip install -r requirements.txt
```

### Step 3: Set Up Kaggle API (Optional)

1. Create a Kaggle account at [kaggle.com](https://www.kaggle.com/)
2. Go to Account Settings → API → Create New API Token
3. Place the downloaded `kaggle.json` in:
   - **Windows**: `C:\Users\<username>\.kaggle\`
   - **macOS/Linux**: `~/.kaggle/`

### Step 4: Configure Database (Optional)

Update database credentials in the notebook if you plan to use MySQL or PostgreSQL.

---

## 🚀 Usage

### Running the Jupyter Notebook

1. Open the project in VS Code or Jupyter:
   ```bash
   jupyter notebook project.ipynb
   ```

2. Run cells sequentially to:
   - Load and explore the data
   - Clean and preprocess the data
   - Perform feature engineering
   - Export cleaned data
   - Connect to databases (optional)

### Running SQL Queries

1. Load the cleaned data (`walmart_clean_data.csv`) into your SQL database
2. Execute queries from `MySQL Queries.sql` to perform analysis

---

## 🔄 Data Pipeline

### 1. **Data Acquisition**
   - Source: Kaggle Walmart Sales Dataset (10,000+ records)
   - Downloaded using Kaggle API or manually

### 2. **Data Exploration**
   - Initial inspection using `.info()`, `.describe()`, `.head()`
   - Understanding data structure and statistics

### 3. **Data Cleaning**
   - ✅ Removed duplicate records
   - ✅ Handled missing values
   - ✅ Converted data types (e.g., currency to float)
   - ✅ Standardized column names to lowercase

### 4. **Feature Engineering**
   - Created `total` column: `unit_price × quantity`
   - Prepared data for advanced SQL analysis

### 5. **Data Loading**
   - Exported cleaned data to CSV
   - Loaded into MySQL and PostgreSQL databases

### 6. **SQL Analysis**
   - Executed complex queries to solve business problems
   - Generated actionable insights

---

## 🔍 SQL Analysis

The project includes 9+ complex SQL queries addressing critical business questions:

### Query Highlights

1. **Payment Method Analysis**: Transaction counts and quantities by payment type
2. **Category Ratings by Branch**: Highest-rated categories using window functions
3. **Busiest Days Analysis**: Peak transaction days per branch
4. **Revenue Analysis**: Total quantities sold per payment method
5. **City-wise Category Performance**: Min, max, and average ratings
6. **Profitability Analysis**: Total profit by category
7. **Payment Preferences**: Most common payment method per branch
8. **Shift Analysis**: Sales categorized by Morning, Afternoon, Evening shifts
9. **Year-over-Year Comparison**: Revenue decrease ratio (2022 vs 2023)

**Advanced SQL Techniques Used:**
- Common Table Expressions (CTEs)
- Window Functions (RANK, PARTITION BY)
- Aggregations (SUM, AVG, COUNT)
- Date Functions (DAYNAME, YEAR, HOUR)
- Joins and Subqueries

---

## 📊 Results and Insights

### Key Findings

#### 💳 Payment Method Insights
- Identified most popular payment methods across branches
- Analyzed transaction volumes by payment type
- Determined preferred payment methods per branch

#### 🏪 Branch Performance
- Identified busiest days for each branch
- Analyzed sales performance by shift (Morning/Afternoon/Evening)
- Compared year-over-year revenue trends

#### 📦 Category Analysis
- Discovered highest-rated categories per branch
- Calculated profitability by product category
- Evaluated category performance across different cities

#### 💰 Profitability
- Calculated total profit margins by category
- Identified most profitable product categories
- Analyzed revenue trends across time periods

#### 👥 Customer Behavior
- Peak shopping hours and days
- Rating patterns across cities and categories
- Payment preference trends

---

## 📁 Project Structure

```
WalMart/
│
├── Walmart.csv                 # Raw data file (10K+ records)
├── walmart_clean_data.csv      # Cleaned and processed data
├── project.ipynb               # Jupyter notebook with Python analysis
├── MySQL Queries.sql           # SQL queries for business analysis
├── requirements.txt            # Python dependencies
├── README.md                   # Project documentation
└── .gitignore                  # Git ignore file
```

---

## 💡 Business Questions Solved

1. **What are the different payment methods, and how many transactions and items were sold with each?**
2. **Which category has the highest average rating in each branch?**
3. **What is the busiest day of the week for each branch based on transaction volume?**
4. **How many items were sold through each payment method?**
5. **What are the average, minimum, and maximum ratings for each category in each city?**
6. **What is the total profit for each category?**
7. **What is the most frequently used payment method in each branch?**
8. **How are sales distributed across different shifts (Morning, Afternoon, Evening)?**
9. **Which branches experienced the highest revenue decrease from 2022 to 2023?**

---

## 🚀 Future Enhancements

- 📊 **Dashboard Integration**: Build interactive dashboards using Power BI or Tableau
- 🤖 **Predictive Analytics**: Implement machine learning models for sales forecasting
- ⚡ **Real-time Processing**: Add streaming data pipeline for real-time insights
- 📱 **API Development**: Create REST API for data access
- 🔔 **Alert System**: Automated alerts for anomaly detection
- 📈 **Time Series Analysis**: Advanced forecasting using ARIMA or Prophet
- 🌐 **Web Application**: Interactive web interface for non-technical users

---

## 🤝 Contributing

Contributions are welcome! If you'd like to improve this project:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- **Data Source**: [Walmart Sales Dataset on Kaggle](https://www.kaggle.com/najir0123/walmart-10k-sales-datasets)
- **Inspiration**: Real-world business intelligence and data analytics practices
- **Tools**: Thanks to the open-source community for amazing tools and libraries

---

## 📧 Contact

**Aryan Singhaniya**

- GitHub: [@AryanSinghaniya](https://github.com/AryanSinghaniya)
- Project Link: [https://github.com/AryanSinghaniya/WalMart](https://github.com/AryanSinghaniya/WalMart)

---

<div align="center">

**⭐ If you found this project helpful, please give it a star! ⭐**

Made with ❤️ by Aryan Singhaniya

</div>
