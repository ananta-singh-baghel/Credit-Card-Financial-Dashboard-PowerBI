# Credit Card Financial Dashboard | Power BI + SQL

## Project Overview
A weekly credit card dashboard that provides insights into key performance metrics and trends, helping stakeholders monitor and analyze credit card operations effectively.

## Objective
To develop a comprehensive credit card weekly dashboard covering revenue, interest, transactions and customer behaviour.

## Tools Used
- **SQL (PostgreSQL)** – database creation and data import
- **Power BI Desktop** – data modeling and dashboards
- **CSV files** – source data

## Dataset
| File | Description |
|---|---|
| credit_card.csv | Card and transaction details |
| customer.csv | Customer demographic details |
| cc_add.csv | Additional card data (Week 53) |
| cust_add.csv | Additional customer data (Week 53) |

## Project Workflow
1. Prepared the CSV files
2. Created database `ccdb` and tables `cc_detail` and `cust_detail` in SQL
3. Imported CSV data using the COPY command (including Week 53 data)
4. Loaded the data into Power BI and built the data model
5. Designed two dashboard pages: **CC Transaction Report** and **CC Customer Report**

## Dashboards
### CC Transaction Report
![CC Transaction](Credit%20Card%20Financial%20Dashboard%202-Power%20BI.png)

### CC Customer Report
![CC Customer](Credit%20Card%20Financial%20Dashboard-Power%20BI.png)

## Key Insights (Week 53)
- Overall revenue is **57M**, total interest **8M**, transaction amount **46M**
- Male customers contribute more revenue (**31M**) than female (**26M**)
- **Blue and Silver** cards contribute **93%** of overall transactions
- **TX, NY and CA** contribute **68%** of revenue
- Overall activation rate is **57.5%**
- Overall delinquent rate is **6.06%**
- Week-over-week revenue increased by **28.8%**

## Dashboard Features
- KPI cards: Revenue, Total Interest, Amount, Count, Income, Customer Satisfaction Score
- Quarterly revenue and transaction count trend
- Revenue by card category, expenditure type, education, job and chip usage
- Customer analysis by age group, gender, marital status, dependents and state
- Slicers for week, quarter, gender, income group and card category

## How to Use
1. Run the SQL script in `sql/` to create tables and import data
2. Open the `.pbix` file in Power BI Desktop
3. Refresh the data to explore the dashboards

## Author
**Ananta Singh Baghel**

 LinkedIn: [ https://lnkd.in/p/dzhyrSe5 ]
