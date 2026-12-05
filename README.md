# ☕ Coffee Sales Analysis

### MySQL | SQL Data Analytics Project

## 📌 Project Overview
The **Coffee Sales Analysis Project** is a SQL-based data analytics project developed using MySQL.
The objective is to analyze sales performance, customer purchasing behavior, product performance, and city-wise market opportunities.
The project uses SQL queries to solve practical business questions and generate meaningful insights for data-driven decision-making.

## 🎯 Project Objectives
- Analyze coffee sales and revenue.
- Identify top-performing products.
- Understand customer purchasing patterns.
- Compare city-wise sales performance.
- Calculate monthly sales growth.
- Estimate coffee consumers across cities.
- Identify potential cities for business expansion.

## 🛠️ Tools & Technologies
| Tool            | Purpose                          |
| --------------- | -------------------------------- |
| MySQL 8.0+      | Database Management              |
| MySQL Workbench | Query Execution                  |
| SQL             | Data Analysis                    |
| CSV             | Dataset Files                    |
| Microsoft Word  | Business Questions Documentation |

## 🗂️ Project Structure
Coffee-Sales-MySQL-Analysis/
│
├── README.md
│
├── data/
│   ├── city.csv
│   ├── customers.csv
│   ├── products.csv
│   └── sales.csv
│
├── sql/
│   └── Coffee_Sales_Analysis_Notes.sql
│
├── Documentation/
│   ├── Coffee_Questions.docx
│
└── screenshots/
    └── MySQL_Coffee_Sales_Project_Screenshots.pdf

## 🗄️ Database Structure

The project contains four relational tables:
| Table       | Description                                           |
| ----------- | ----------------------------------------------------- |
| `city`      | City information, population and estimated rent       |
| `customers` | Customer details and city ID                          |
| `products`  | Product details and prices                            |
| `sales`     | Sales date, product, customer and transaction details |

**Table Relationships**
- `city.city_id` → `customers.city_id`
- `customers.customer_id` → `sales.customer_id`
- `products.product_id` → `sales.product_id`

## 📊 Business Questions Solved
This project addresses 10 practical business questions:

| No. | Analysis                                     |
| --- | -------------------------------------------- |
| 01  | Estimate coffee consumers in each city       |
| 02  | Calculate Q4 2023 total revenue              |
| 03  | Analyze product-wise sales count             |
| 04  | Calculate average sales per customer by city |
| 05  | Analyze city population and coffee consumers |
| 06  | Identify top 3 selling products in each city |
| 07  | Calculate unique coffee-purchasing customers |
| 08  | Compare average sales with estimated rent    |
| 09  | Calculate monthly sales growth               |
| 10  | Identify top 3 cities by sales performance   |

## 💻 MySQL Skills Demonstrated
- SELECT, WHERE, ORDER BY
- GROUP BY, HAVING, DISTINCT
- INNER JOIN, LEFT JOIN
- Aggregate Functions: SUM, AVG, COUNT
- CTEs and Subqueries
- Window Functions: DENSE_RANK, LAG
- Date Functions: DATE_FORMAT
- CASE, ROUND and NULLIF

## 📸 Project Screenshots
The screenshots folder contains MySQL query execution and result outputs, providing visual evidence of the analysis.

## ⚙️ How to Run
1. Install MySQL 8.0 or above.
2. Open MySQL Workbench.
3. Create a project database.
4. Create the required tables.
5. Import the CSV files in this order:
   - city.csv
   - customers.csv
   - products.csv
   - sales.csv
6. Open the SQL script.
7. Execute the queries and review the results.

## ⚠️ Analysis Assumptions
- Coffee consumers are estimated using 25% of the city population.
- Each sales record is counted as one unit because there is no separate quantity column.
- Product IDs 1–14 are treated as coffee products for the relevant customer analysis.
- Estimated rent is taken from the city dataset.

## 👨‍💻 Author
**Abhishek Yadav**

Aspiring Data Analyst
**Skills:** SQL | MySQL | Python | Excel | Power BI
&#x20; Feel free to explore the SQL queries, datasets, and project documentation.
\</p>
