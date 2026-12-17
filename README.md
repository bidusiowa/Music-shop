# Chinook Music Store – SQL Sales Data Analysis

## Project Description

This project presents an analysis of sales data from the Chinook music store using SQL and an SQLite database. The analysis was carried out in a Jupyter Notebook environment. Its goal is to explore sales results, customer behavior, product popularity, and differences between markets and employees.

The notebook contains SQL queries together with a description of the results and brief business conclusions. The project shows how a relational database can be used to answer practical analytical questions.

## Analysis Goals

- identify the countries and cities generating the highest sales value;
- determine the most popular music genres in the USA and in individual states;
- compare sales by artist and by audio format;
- analyze the performance of employees serving customers;
- identify customers with the highest total purchase value;
- analyze monthly sales results;
- identify tracks that have not been purchased.

## Scope of the Analysis

The notebook includes queries covering the following topics:

1. **Sales by country** – total invoice value by billing country.
2. **Genre popularity in the USA** – number of tracks sold and sales value by genre.
3. **Employee performance** – number of invoices handled and total sales value assigned to a given employee's customers.
4. **Most valuable customers** – number of orders and total purchase amount.
5. **Audio formats** – number of tracks sold and sales value by format.
6. **Artist sales** – number of tracks sold and sales value by artist.
7. **Most popular genres in US states** – use of the `ROW_NUMBER()` window function.
8. **Most popular artists in US states** – use of the `RANK()` window function, which allows ties to be taken into account.
9. **Comparison of employees no. 3 and no. 5** – analysis of sales, number of customers, genres, and locations served.
10. **Monthly sales** – number of orders, total sales, and average order value.
11. **Tracks with no sales** – identification of catalog items that do not appear on any invoice.
12. **Sales by city** – city ranking based on invoice value.
13. **Customer with the highest purchase value** – identification of the customer generating the highest total revenue.

## Key Findings

Based on the results and comments contained in the notebook:

- **Prague** achieved the highest total sales value among the analyzed cities.
- **Helena Holy** is the customer with the highest total purchase value.
- **January 2010** was the best month in terms of total sales: 7 orders with a total value of **USD 52.62**.
- **1519 tracks**, i.e. **43.36% of the catalog**, have not been purchased.
- **IRON MAIDEN** ranked first in artist popularity in three US states.
- In the comparison of employees no. 3 and no. 5, **Steve Johnson** achieved higher sales results than **Jane Peacock**; Rock dominated among the analyzed genres.

These results refer to the data and the aggregation method used in the notebook.

## Technology Stack

| Technology / Tool | Purpose |
|---|---|
| **Python** | notebook runtime and support for analytical tools |
| **Jupyter Notebook / JupyterLab** | interactive environment for working with code, queries, and result descriptions |
| **SQL** | filtering, joining, grouping, and aggregating data |
| **SQLite** | Chinook relational database |
| **JupySQL** | running SQL queries directly in notebook cells |
| **SQLAlchemy** | database connection layer |
| **pandas** | analytical library installed in the project environment |

## Database

The project uses the sample **Chinook** database, which represents the operations of a digital music store. It contains, among other things, information about customers, employees, invoices, invoice items, tracks, albums, artists, genres, and media types.

The analysis uses the following tables, among others:

- `customers`
- `employees`
- `invoices`
- `invoice_items`
- `tracks`
- `albums`
- `artists`
- `genres`
- `media_types`

## Running the Project

1. Clone the repository or download the project files.
2. Install the required packages:

   ```bash
   pip install jupyter jupysql sqlalchemy pandas
   ```

3. Place the Chinook database file (`chinook.db`) in a location of your choice.
4. Open the notebook `Chinook project.ipynb` in Jupyter Notebook or JupyterLab.
5. In the first cells of the notebook, load the SQL extension and set up the database connection. Adjust the path to your own file location:

   ```python
   %load_ext sql
   %sql sqlite:///path/to/chinook.db
   ```

6. Run the cells one by one, from top to bottom.

> **Important:** the database path saved in the notebook may be a local path from the author's computer. Before sharing the project, replace it with a relative path or a setup instruction suitable for the repository user. The database file itself does not have to be included in the repository — if you do not share it, describe where it can be downloaded from.

## Repository Structure

Example structure:

```text
chinook-sql-analysis/
│
├── Chinook project.ipynb
├── README.md
└── data/
    └── chinook.db        # optional, if you can share the database
```

## Skills Demonstrated in the Project

- writing SQL queries for data analysis;
- joining tables using `JOIN`;
- aggregating data using `GROUP BY` and functions such as `SUM()`, `COUNT()`, and `AVG()`;
- filtering data using `WHERE`;
- sorting and limiting results;
- using subqueries and common table expressions (CTE, `WITH`);
- using the window functions `ROW_NUMBER()` and `RANK()`;
- drawing business conclusions from query results;
- documenting analysis in a Jupyter Notebook.

## Limitations and Interpretation Notes

- Employee sales indicators describe the value of invoices and the number of transactions assigned to customers, not the full effectiveness of an employee's work.
- An artist ranking based on the number of tracks sold is not the same as a ranking by revenue.
- `ROW_NUMBER()` selects one record per ranking position, while `RANK()` may assign the same position to several records in the event of a tie.
- Sales by city and country are based on the billing data from invoices (`BillingCity`, `BillingCountry`).
- The conclusions apply to the specific Chinook dataset and should not be treated as a description of the real music market.

## Project Status

Analytical / portfolio project – exploration of sales data using SQL and SQLite.
