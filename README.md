# OLA Ride-Hailing Operations & Booking Analytics

**SQL | PostgreSQL | Data Analytics | Business Intelligence**

## 📌 Project Overview

This project focuses on analyzing OLA ride-booking data using PostgreSQL to uncover meaningful insights into booking performance, customer behaviour, driver performance, ride cancellations and revenue trends.

The objective is to transform raw ride-booking data into actionable business insights using SQL queries, aggregations and analytical techniques.

The analysis explores key operational questions that can help ride-hailing businesses understand their performance and identify opportunities for improvement.

## 🎯 Business Problem

Ride-hailing platforms generate large volumes of booking data every day. Analyzing this data is essential to understand customer preferences, monitor driver performance, evaluate revenue and improve operational efficiency.

This project uses SQL to investigate:

- How many bookings are successfully completed?
- Which vehicle categories have the highest average ride distance?
- What are the major reasons for ride cancellations?
- Who are the most frequent customers?
- How do customers rate different vehicle categories?
- What is the total booking value from successful rides?
- Why are certain rides marked as incomplete?

## 🛠️ Tech Stack

| Technology | Purpose                                   |
| ---------- | ----------------------------------------- |
| PostgreSQL | Database management and SQL analysis      |
| SQL        | Data querying and analysis                |
| CSV        | Dataset storage and data import           |
| GitHub     | Project documentation and version control |

## 📂 Dataset Description

The dataset contains ride-level booking information, including:

- Booking ID
- Customer ID
- Vehicle Type
- Booking Status
- Ride Distance
- Driver Rating
- Customer Rating
- Booking Value
- Payment Method
- Cancellation Reasons
- Incomplete Ride Status

## 📊 Analysis Performed

### 1. Booking Analysis

- Retrieved all successful bookings.
- Identified booking status patterns.
- Analyzed incomplete rides and their associated reasons.

### 2. Vehicle Performance Analysis

- Calculated average ride distance for each vehicle category.
- Identified maximum and minimum driver ratings for Prime Sedan bookings.
- Compared average customer ratings across vehicle categories.

### 3. Customer Behaviour Analysis

- Identified the top 5 customers based on booking frequency.
- Analyzed customer-related ride cancellations.

### 4. Driver Performance Analysis

- Analyzed driver cancellation reasons.
- Evaluated driver ratings for specific vehicle categories.

### 5. Revenue Analysis

- Calculated the total booking value from successfully completed rides.

## 💻 SQL Concepts Applied

- SELECT, WHERE and ORDER BY
- GROUP BY and aggregate functions
- COUNT(), SUM(), AVG(), MAX() and MIN()
- ROUND() and LIMIT
- Conditional filtering
- Data analysis and KPI calculations
- PostgreSQL numeric casting

## 📁 Repository Structure

```text
OLA-Data-Analysis-with-SQL/
│
├── OLA SQL Project.sql
├── Ola Ride.csv
├── Ola Ride SQL Project.pdf
├── Ola Ride SQL Project.pptx
├── Ola Ride SQL.docx
├── project story.pdf
└── README.md
```

## ⚙️ How to Run the Project

1. Clone this repository:

   ```bash
   git clone https://github.com/aksharabayyapu/-OLA-Data-Analysis-with-SQL.git
   ```

2. Open PostgreSQL using pgAdmin or your preferred SQL editor.

3. Create a database for the project.

4. Import the CSV dataset into a table named `ride_data`.

5. Open `OLA SQL Project.sql`.

6. Execute the queries to perform the analysis.

7. Review the query outputs and interpret the findings.

## 💡 Key Learning Outcomes

- Developed practical SQL querying and data analysis skills.
- Gained experience working with structured ride-booking datasets.
- Learned to analyze customer and driver behaviour.
- Practised calculating business performance metrics.
- Understood how data analysis supports operational and business decision-making.

## 🚀 Future Enhancements

- Develop an interactive Power BI dashboard.
- Perform deeper revenue and customer segmentation analysis.
- Identify monthly and seasonal booking trends.
- Analyze cancellation rates across vehicle categories.
- Create advanced SQL views and stored procedures.
- Build automated reporting for business KPIs.

## 📚 Project Reference

Tutorial: [GeeksforGeeks – OLA Data Analysis with SQL](https://www.geeksforgeeks.org/sql/ola-data-analysis-with-sql/)

## 👩‍💻 Author

**Akshara Bayyapu**

GitHub: [@aksharabayyapu](https://github.com/aksharabayyapu)
