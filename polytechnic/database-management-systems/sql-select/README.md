# 11 - SQL: Basic SELECT

## Overview

This topic introduces Structured Query Language (SQL) and the statements used to retrieve data from relational databases.

It also introduces SQL commands for manipulating and defining database structures.

## Key Areas

### 1. Introduction to SQL

SQL is used to interact with relational databases.

The lecture introduces SQL and its role in querying and managing relational data.

### 2. Basic SELECT Statements

The basic form of a query is:

```sql
SELECT employee_name, department
FROM employees;
```

`SELECT` lists the columns to return and `FROM` identifies the table. Columns can be qualified by table name or alias when joins involve more than one table.

### 3. Filtering and Sorting Results

Use `WHERE` to filter rows and `ORDER BY` to control the order of the result:

```sql
SELECT employee_name, salary
FROM employees
WHERE department = 'Engineering'
ORDER BY salary DESC;
```

SQL does not guarantee that a query result will use a particular order unless `ORDER BY` is specified.

### 4. Data Manipulation Language

The lecture introduces DML statements used to modify database contents:
- `INSERT`
- `UPDATE`
- `DELETE`

### 5. Data Definition Language

The material introduces DDL statements used to define database structures, including:
- `CREATE`
- `ALTER`

## Related Practical

**Practical 11 - SQL Simple SELECT**

Students connect to a MySQL database using MySQL Workbench and practise writing basic SELECT queries against the ORDER database.

## Key Takeaway

SQL provides a standard way to retrieve, manipulate and define data in relational database systems.

## 12 - SQL: Advanced SELECT

## Overview

This topic builds on basic SQL querying by introducing aggregate functions, grouping and subqueries.

It focuses on retrieving summarised information from relational databases.

## Key Areas

### 1. Aggregate Functions

The lecture introduces five aggregate functions:
- `COUNT`
- `SUM`
- `AVG`
- `MIN`
- `MAX`

These functions operate on sets of rows to produce summarised values.

### 2. GROUP BY

The `GROUP BY` clause groups rows based on one or more attributes.

Aggregate functions can then be applied to each group.

For example, this query reports the number of employees in each department:

```sql
SELECT department, COUNT(*) AS employee_count
FROM employees
GROUP BY department;
```

### 3. HAVING

The `HAVING` clause is used to filter groups based on conditions involving grouped or aggregated results.

### 4. Subqueries

A subquery is a query nested within another SQL statement.

The lecture introduces subqueries as a way to use the results of one query within another query.

For example:

```sql
SELECT employee_name
FROM employees
WHERE salary > (
    SELECT AVG(salary)
    FROM employees
);
```

The inner query returns the average salary once, and the outer query returns employees with a salary above that value.

## Related Practical

**Practical 12 - SQL Advanced SELECT and Subqueries**

The practical uses the ORDER database to practise:
- Aggregate functions.
- Grouping with `GROUP BY`.
- Filtering groups with `HAVING`.
- Subqueries for retrieving related results.

## Key Takeaway

Advanced SELECT features allow queries to summarise, group and analyse data beyond simple row retrieval.

## Personal Research

This section contains supplementary information researched independently to expand on the original course material.

A relational result set is not guaranteed to have a visible order unless the query specifies `ORDER BY`. Aggregate functions ignore null values for most individual-column calculations, but `COUNT(*)` counts rows. These rules should be checked against the database product and the selected column in a multi-column or join query.

### References

- [MySQL 8.4 Reference Manual: SELECT Syntax](https://dev.mysql.com/doc/refman/8.4/en/select.html)
- [PostgreSQL 18 Documentation: SELECT](https://www.postgresql.org/docs/current/sql-select.html)