# Analyzing Motorcycle Parts Sales

*Completed as a part of DataCamp's Associate Data Analyst in SQL career track.*

**[View Full Project on Kaggle](https://www.kaggle.com/code/dimanazli/analyzing-motorcycle-parts-sales)**

## Project Overview

This project analyzes wholesale sales data from a motorcycle parts company operating across three warehouses. The analysis focuses on calculating net revenue after payment fees and examining how revenue varies across product lines, months, and warehouse locations.

The goal is to provide a clearer understanding of wholesale revenue performance and identify the strongest-performing product categories, months, and warehouses.

## Business Problem

The company wants to better understand its wholesale revenue performance. Since different payment methods incur different transaction fees, the analysis focuses on net revenue rather than total sales.

## Dataset

The Motorcycle Parts Sales dataset contains 1,000 sales records covering June to August 2021.

It includes information about:
- Product lines and quantities sold.
- Wholesale and retail transactions.
- Three warehouse locations: North, Central, and West.
- Payment methods and associated fees.

The analysis focuses exclusively on wholesale orders.

## Tools & Technologies

- SQL (SQLite)
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Analysis & Key Findings

SQL was used to calculate net revenue by product line, month, and warehouse, accounting for payment fees.

Key findings include:

- **Product Line Performance:** Frame & body generated the highest overall net revenue ($39,083), followed by Suspension & traction. Miscellaneous recorded the lowest revenue ($15,590).


   <img width="1090" height="590" alt="__results___14_0 (1)" src="https://github.com/user-attachments/assets/b9efbd1e-ef34-449d-8c06-e4579494dd45" />
   

- **Monthly Performance:** August was the strongest month for wholesale net revenue, outperforming June and July.

  <img width="989" height="589" alt="__results___17_0 (2)" src="https://github.com/user-attachments/assets/145cf5d3-11e5-490f-b772-05336f6a10a5" />
  

- **Warehouse Performance:** Central generated the highest net revenue ($78,068), followed by North ($57,486) and West ($22,492).

  <img width="889" height="590" alt="__results___20_0 (2)" src="https://github.com/user-attachments/assets/a18f5105-5ad0-4615-be0f-7e019c786b75" />
  

- **Revenue Distribution:** Performance varied across product lines and warehouses, with some product categories contributing more strongly at particular locations.


---

**For the complete SQL queries, revenue calculations, visualizations, and detailed analysis, visit the [full Kaggle notebook](https://www.kaggle.com/code/dimanazli/analyzing-motorcycle-parts-sales).**
