# PostgreSQL Notes – Contents

- [PostgreSQL](#postgresql)
  - [Data Types of PostgreSQL](#data-types-of-postgresql)
- [Working PostgreSQL](#working-postgresql)
- [Why choose PostgreSQL over other SQL Databases.](#why-choose-postgresql-over-other-sql-databases)
- [Applications](#applications)
- [PostgreSQL - Database](#postgresql---database)
- [PostgresSQL Alter](#postgressql-alter)
- [PostgreSQL Data Types](#postgresql-data-types)
- [PostgreSQL - SELECT](#postgresql---select)
- [PostgreSQL - ORDER BY Clause](#postgresql---order-by-clause)
- [PostgreSQL - WHERE Clause](#postgresql---where-clause)
- [PostgreSQL - FETCH Clause](#postgresql---fetch-clause)
- [PostgreSQL - IN operator](#postgresql---in-operator)
- [PostgreSQL - HAVING clause](#postgresql---having-clause)
- [PostgreSQL - GROUP BY Clause](#postgresql---group-by-clause)
- [PostgreSQL - LIKE Operator](#postgresql---like-operator)
- [PostgreSQL - BETWEEN Operator](#postgresql---between-operator)
- [PostgreSQL - CREATE TABLE](#postgresql---create-table)
- [PostgreSQL - SELECT INTO](#postgresql---select-into)
- [PostgreSQL - ALTER TABLE](#postgresql---alter-table)
- [PostgreSQL - INSERT](#postgresql---insert)
- [PostgreSQL - UPDATE Statement](#postgresql---update-statement)
- [PostgreSQL - DELETE Statement](#postgresql---delete-statement)
- [PostgreSQL - Upsert Statement](#postgresql---upsert-statement)
- [PostgreSQL - Transactions](#postgresql---transactions)
- [ACID Properties](#acid-properties)
- [Types of PostgreSQL Transactions](#types-of-postgresql-transactions)
- [PostgreSQL Commit Command](#postgresql-commit-command)
- [PostgreSQL - Primary Key](#postgresql---primary-key)
- [PostgreSQL - Foreign Key](#postgresql---foreign-key)
- [PostgreSQL - CHECK Constraint](#postgresql---check-constraint)
- [PostgreSQL - UNIQUE Constraint](#postgresql---unique-constraint)
- [PostgreSQL - NOT NULL Constraint](#postgresql---not-null-constraint)
- [JOINS](#joins)
  - [Types of Joins](#types-of-joins)
  - [5. SCHEMA](#5-schema)
  - [1. CREATE SCHEMA](#1-create-schema)
  - [2. DROP SCHEMA](#2-drop-schema)
  - [3. ALTER SCHEMA](#3-alter-schema)
- [Functions](#functions)
  - [Function Overloading](#function-overloading)
  - [Drop Function](#drop-function)
  - [MAX Function](#max-function)
  - [MIN Function](#min-function)
  - [SUM Function](#sum-function)
  - [COUNT Function](#count-function)
  - [EXTRACT Function](#extract-function)
  - [REPLACE Function](#replace-function)
  - [Block Structure](#block-structure)
  - [Variable](#variable)
- [Procedures](#procedures)
  - [Stored Procedures](#stored-procedures)
- [Triggers](#triggers)
  - [CREATE TRIGGER](#create-trigger)
  - [DROP Trigger](#drop-trigger)
  - [Disabling a Trigger](#disabling-a-trigger)
  - [Enabling a Trigger](#enabling-a-trigger)
- [Indexes](#indexes)
  - [CREATE INDEX](#create-index)
  - [List Indexes](#list-indexes)
  - [UNIQUE Index](#unique-index)

<details><summary><h1 id="postgresql">PostgreSQL</h1></summary>
Postgresql is an open-source relational database management system (RDBMS) that stores and manages data in structured tables using SQL.

Designed to manage structured data with high reliability and cosistency.
Supports advanced SQL features, transactions, indexes, and stored procedures.
Handles relational, JSON, array, and custom data types efficiently.
Used by banking, e-commerce, healthcare, and enterprise applications to manage large volumes of data securely.

<details><summary> <h5 id="data-types-of-postgresql">Data Types of PostgreSQL </h5></summary>
| Category | Data Types | Description |
|----------|------------|-------------|
| Numeric Types | Integer, BIG INT, DECIMAL | Store numeric values |
| Character Types |	VARCHAR, TEXT |	Store text and strings |
| Date and Time Types |	DATE, TIMESTAMP | Store date and time values |
| Boolean Type | Boolean | Store TRUE, FALSE or NULL |
| JSON Types | JSON, JSONB | Store JSON documents |
</details>

<details>
<summary><h3 id="working-postgresql">Working PostgreSQL</h3></summary>
- Stores data in tables using a row-based structure.
- Uses a relational model to manage and organize data.
- Records transactions in write-ahead logs (WAL) for durability and recovery.
- Employs Multi-Version concurrency control (MVCC) to handle concurrent transactions.
- Ensures data cosistency, reliability and high performance.
</details>

<details>
<summary><h3 id="why-choose-postgresql-over-other-sql-databases">Why choose PostgreSQL over other SQL Databases.</h3></summary>
- Open source and Free: PostgreSQL is completely free to use and has a strong developer community.
- Advanced SQL Support: Supports complex queries, joins, subqueries, views stored procedures and triggers.
- Acid Compliance: Ensure reliable and secure transactions with data integrity.
- JSON Support: Can store and query JSON data efficiently, making it suitable for odern applications.
- Extensible: User can create custom functions, data types and extensions.
- High Performance: Optimized for handling large datasets and complex workloads.
- Multi-Language Support: Works with popular programming languages such as Python, Java, C/C++, C#, Node.js, Go, Ruby, Perl and Tcl.
</details>

<details>
<summary><h3 id="applications">Applications</h3></summary>
- Enterprise Application: Used in large business system requiring realiability.
- Data Analytics and Warehousing: Stores and processes large volumes of data for analysis.
- Financial Systems: Supports Banking and Financial applications with strong transaction management.
- Geographic Information Systems (GIS): Handles spatial and location-based data using PostGIS.
- Web Applications: Powers dynamic websites and web services.
</details>

<details>
<summary><h3 id="postgresql---database"><h3>PostgreSQL - Database</h3></summary>
Creating a database in PostgreSQL allows users to store, organize and manage related data in a separate database environment.

- Supports multiple databases on one server.
- Contains tables, views and other database objects.

1. Create Database
```
CREATE DATABASE mydatabase;
```

2. Restore Database
```
pg_restore -U postgres -d dvdrental C:\Users\sample_database\dvdrental.tar
```
</details>

<details>
<summary><h3 id="postgressql-alter">PostgresSQL Alter </h3></summary>
PostgreSQL ALTER DATABASE command modifies the properties of an existing database, such as its name, owner, configuration settings or connection limits. It helps administrators manage and update database settings without recreating the database.

- Modifies database properties and settings.
- Supports administrative tasks such as renaming databases and changing ownership.

1. Rename Database
```
ALTER DATABASE database_name
RENAME TO new_database_name;
```

2. Change Database Owner
```
ALTER DATABASE database_name
OWNER TO new_owner;
```

3. Change the Default Tablespace
```
ALTER DATABASE database_name
SET TABLESPACE tablespace_name;
```

4. Set the Connection Limit
```
ALTER DATABASE database_name
CONNECTION LIMIT limit;
```
</details>

<details>
<summary><h3 id="postgresql-data-types">PostgreSQL Data Types</h3></summary>

1. Numeric Types

| Name | Description |
|---|---|
| `smallint` | 2-byte integer |
| `integer` | 4-byte integer |
| `bigint` | 8-byte integer |
| `decimal(p,s)` | Exact numeric value with precision and scale |
| `numeric(p,s)` | Exact numeric value with precision and scale |
| `real` | 4-byte floating-point number |
| `double precision` | 8-byte floating-point number |
| `serial` | Auto-incrementing integer |
| `bigserial` | Auto-incrementing large integer |

2. Monetary Type

| Name | Description |
|---|---|
| `money` | Fixed-point type used for storing currency values |

3. Character Types

| Name | Description |
|---|---|
| `char(n)` | Fixed-length character type |
| `varchar(n)` | Variable-length character type with a maximum length of n |
| `text` | Variable-length character type with no specific length limit |

4. Binary Types

| Name | Description |
|---|---|
| `bytea` | Stores binary data as a byte array |

5. Date/Time Types

| Name | Description |
|---|---|
| `date` | Stores calendar dates |
| `time` | Stores time of day |
| `timestamp` | Stores date and time without time zone |
| `timestamptz` | Stores date and time with time zone |
| `interval` | Represents a span of time |

6. Boolean Types

| Name | Description |
|---|---|
| `boolean` | Stores true, false or NULL values |

7. Enumerated Types

| Name | Description |
|---|---|
| `enum` | User-defined type with a fixed set of values |

8. Geometric Types

| Name | Description |
|---|---|
| `point` | Represents a point in 2D space |
| `line` | Represents an infinite line |
| `lseg` | Represents a line segment |
| `box` | Represents a rectangular box |
| `path` | Represents an open or closed path |
| `polygon` | Represents a polygon |

9. Other Data Types

| Name | Description |
|---|---|
| `UUID` | Stores 128-bit universally unique identifiers |
| `JSON` | Stores JSON data as text |
| `JSONB` | Stores JSON data in binary-optimized format |
| `INET` | Stores IPv4 or IPv6 addresses |
| `CIDR` | Stores network blocks |
| `MACADDR` | Stores MAC addresses |
</details>

<details>
<summary><h3 id="postgresql---select">PostgreSQL - SELECT</h3></summary>
The SELECT statement in PostgreSQL is used to retrieve data from one or more tables. It allows you to fetch specific columns or all columns.

- Supports filtering with the WHERE clause.
- Can be combined with ORDER BY, GROUP BY, HAVING and LIMIT.

```
CREATE TABLE books (
    book_id INTEGER PRIMARY KEY,
    book_title VARCHAR(100),
    category VARCHAR(50),
    price INTEGER
);

INSERT INTO books (book_id, book_title, category, price)
VALUES
(101, 'Python Basics', 'Programming', 650),
(102, 'SQL Essentials', 'Database', 550),
(103, 'Data Structures', 'Programming', 700),
(104, 'Digital Marketing', 'Marketing', 500),
(105, 'Machine Learning', 'AI', 900);
```

1. Retrieve all columns
```
SELECT * FROM books;
```

2. Retrieve Specific Columns
```
SELECT book_title, price FROM books;
```

3. Retrieve Data Using WHERE Clause
```
SELECT book_title, price FROM books WHERE price > 600;
```

4. Retrieve Data Using ORDER BY
```
SELECT * FROM books ORDER BY price DESC;
```
</details>

<details> 
<summary><h3 id="postgresql---order-by-clause">PostgreSQL - ORDER BY Clause</h3></summary>
```
CREATE TABLE Product (
    ProductID SERIAL PRIMARY KEY,
    Name VARCHAR(50) NOT NULL,
    ProductNumber VARCHAR(25) NOT NULL,
    Color VARCHAR(15),
    StandardCost NUMERIC NOT NULL,
    ListPrice NUMERIC NOT NULL,
    Size VARCHAR(5),
    Weight DECIMAL(8,2),
    DaysToManufacture INTEGER NOT NULL
);
```

1. Sort Data in ascending order
```
SELECT ProductID, Name, ListPrice
FROM Production.Product
ORDER BY ListPrice ASC;
```

2. Sort Data in Descending Order
```
SELECT ProductID, Name, ListPrice
FROM Production.Product
ORDER BY ListPrice DESC;
```

3. Sort by Multiple Columns
```
SELECT ProductID, Name, Color, ListPrice
FROM Production.Product
ORDER BY Color ASC, ListPrice DESC;
```

4. Use ORDER BY with a WHERE Clause
```
SELECT ProductID, Name, Color, ListPrice
FROM Production.Product
WHERE Color = 'Black'
ORDER BY ListPrice ASC;
```

5. Use ORDER BY with LIMIT
```
SELECT ProductID, Name, ListPrice
FROM Production.Product
ORDER BY ListPrice DESC
LIMIT 5;
```
</details>

<details>
<summary><h3 id="postgresql---where-clause">PostgreSQL - WHERE Clause</h3></summary>
The WHERE clause in PostgreSQL is used to filter rows based on a specified condition. It returns only the records that satisfy the condition, making it easier to retrieve specific data from a table.

- Can be used with SELECT, UPDATE and DELETE statements.
- Supports comparison, logical and special operators.
- Allows multiple conditions using AND, OR and NOT.

1. Using WHERE with a Comparison Operator
```
SELECT * FROM production.product
WHERE ListPrice > 1000;
```

2. Using WHERE with a String Condition
```
SELECT * FROM production.product
WHERE Color = 'Black';
```

3. Using WHERE with Multiple Conditions
```
SELECT * FROM production.product
WHERE Color = 'Black'
AND ListPrice > 500;
```

4. Using WHERE with UPDATE
```
UPDATE production.product
SET ListPrice = 1500
WHERE ProductID = 1;
```
</details>

<details>
<summary><h3 id="postgresql---fetch-clause">PostgreSQL - FETCH Clause</h3></summary>
The PostgreSQL FETCH clause is an essential feature for controlling and managing the number of rows returned in our SQL queries. It provides a standardized approach for limiting results, similar to the LIMIT clause but with more flexibility and compatibility across different database systems.

1. Fetching the First 10 Rows
```
SELECT * FROM Product
ORDER BY ProductID ASC
LIMIT 10;
```

2. Fetching Rows with OFFSET
```
SELECT * FROM Product
OFFSET 5;
```
</details>

<details> 
    <summary><h3 id="postgresql---in-operator">PostgreSQL - IN operator</h3></summary>
The IN operator in PostgreSQL is used to check whether a value matches any value in a specified list. It provides a simple way to compare a column against multiple values without using multiple OR conditions.

- Can be used with SELECT, UPDATE and DELETE statements.
- Can also be used with a subquery.

1. Using the PostgreSQL IN Operator with a List of Numbers
```
SELECT * FROM production.product
WHERE ProductID IN (1, 3, 5);
```

2. Using IN with NOT
```
SELECT * FROM production.product
WHERE ListPrice NOT IN (20, 80, 1200);
```
</details>

<details>
    <summary><h3 id="postgresql---having-clause">PostgreSQL - HAVING clause</h3></summary>
The HAVING clause in PostgreSQL filters grouped records after the GROUP BY clause is applied. It is used to filter groups based on aggregate conditions.

- Filters grouped records based on aggregate conditions.
- Supports aggregate functions such as COUNT(), SUM(), AVG(), MIN() and MAX().

1. HAVING with COUNT()
```
SELECT Color, COUNT(*) AS total_products
FROM Product
GROUP BY Color
HAVING COUNT(*) > 1;
```

2. HAVING with SUM()
```
SELECT Color, SUM(ListPrice) AS total_price
FROM Product
GROUP BY Color
HAVING SUM(ListPrice) > 1000;
```

3. HAVING with AVG()
```
SELECT Color, AVG(ListPrice) AS average_price
FROM Product
GROUP BY Color
HAVING AVG(ListPrice) > 100;
```

4. HAVING with WHERE
```
SELECT Color, COUNT(*) AS total_products
FROM production.product
WHERE ListPrice > 20
AND Color = 'Black'
GROUP BY Color
HAVING COUNT(*) > 1;
```

5. HAVING with Multiple Conditions
```
SELECT Color,
       COUNT(*) AS total_products,
       AVG(ListPrice) AS average_price
FROM production.product
GROUP BY Color
HAVING COUNT(*) > 1
AND AVG(ListPrice) > 100;
```
</details>

<details>
    <summary><h3 id="postgresql---group-by-clause">PostgreSQL - GROUP BY Clause</h3></summary>
PostgreSQL GROUP BY clause divides rows into categories based on one or more column values, making it easier to calculate summary information for each category.

- Creates separate result sets for each category.
- Works with aggregate functions like COUNT(), SUM(), AVG(), MIN() and MAX().

1. Group Rows Without an Aggregate Function
```
SELECT CountryRegionCode
FROM Sales.SalesTerritory
GROUP BY CountryRegionCode;
```

2. Calculate Total Sales for Each Region
```
SELECT
    st.Name AS region,
    SUM(so.TotalDue) AS total_sales
FROM Sales.SalesOrderHeader so
JOIN Sales.SalesTerritory st
    ON so.TerritoryID = st.TerritoryID
GROUP BY st.Name
ORDER BY total_sales DESC;
```

3. Count the Number of Sales by Each Sales Person
```
SELECT
    SalesPersonID,
    COUNT(*) AS total_sales
FROM Sales.SalesOrderHeader
WHERE SalesPersonID IS NOT NULL
GROUP BY SalesPersonID
ORDER BY total_sales DESC;
```

4. Group by Multiple Columns
```
SELECT
    TerritoryID,
    Status,
    COUNT(*) AS total_orders,
    SUM(TotalDue) AS total_sales
FROM Sales.SalesOrderHeader
GROUP BY TerritoryID, Status
ORDER BY TerritoryID, Status;
```
</details>

<details>
    <summary><h3 id="postgresql---like-operator">PostgreSQL - LIKE Operator</h3></summary>
The PostgreSQL LIKE operator searches for a specified pattern in a text value. It is commonly used with wildcard characters to perform flexible string matching in SQL queries.

- Matches text based on a specified pattern.
- Supports wildcard characters (% and _) for flexible searches.

1. Find Names Starting with 'Jen'
```
SELECT ProductID, Name, Color, ListPrice
FROM production.product
WHERE Name LIKE 'M%';
```

2. Find Product Names Containing 'Bike'
```
SELECT ProductID, Name, Color, ListPrice
FROM production.product
WHERE Name LIKE '%Bike%';
```

3. Use Both % and _ Wildcards
```
SELECT ProductID, Name, Color, ListPrice
FROM production.product
WHERE Name LIKE 'M___';
```

4. Find Product Names That Do Not Start with 'M'
```
SELECT ProductID, Name, Color, ListPrice
FROM production.product
WHERE Name NOT LIKE 'M%';
```
</details>

<details>
    <summary><h3 id="postgresql---between-operator">PostgreSQL - BETWEEN Operator</h3></summary>
The BETWEEN operator in PostgreSQL is used to filter rows where a column value falls within a specified range. The range is inclusive, meaning both the starting and ending values are included in the result.

- Can be used with numeric, text and date values.
- Can be combined with clauses such as WHERE, ORDER BY and LIMIT.

1. Use BETWEEN with Numeric Values
```
SELECT ProductID, Name, ListPrice
FROM Product
WHERE ListPrice BETWEEN 100 AND 1000;
```

2. Use NOT BETWEEN
```
SELECT ProductID, Name, ListPrice
FROM Product
WHERE ListPrice NOT BETWEEN 100 AND 1000;
```

3. Use BETWEEN with Text Values
```
SELECT ProductID, Name, Color
FROM production.product
WHERE Name BETWEEN 'A' AND 'M';
```

4. Use BETWEEN with ORDER BY
```
SELECT ProductID, Name, ListPrice
FROM production.product
WHERE ListPrice BETWEEN 100 AND 1000
ORDER BY ListPrice DESC;
```
</details>

<details>
    <summary><h3 id="postgresql---create-table">PostgreSQL - CREATE TABLE</h3></summary>
The CREATE TABLE statement in PostgreSQL is used to create a new table in a database by defining its structure.

- Defines column names and their data types.
- Supports constraints to maintain data integrity
- Organizes data in a structured format for storing records.

1. Create Table
```
CREATE TABLE Department (
    DepartmentID SERIAL NOT NULL,
    Name VARCHAR(50) NOT NULL,
    GroupName VARCHAR(50) NOT NULL,
    ModifiedDate TIMESTAMP NOT NULL DEFAULT NOW()
);
```
</details>

<details>
    <summary><h3 id="postgresql---select-into">PostgreSQL - SELECT INTO</h3></summary>
The PostgreSQL SELECT INTO statement allows users to create a new table directly from the result set of a query. This command is ideal for duplicating or organizing data from an existing table into a new one for further analysis. SELECT INTO does not return data to the client but saves it in a new table, allowing for streamlined data handling and improved query performance.

1. Creating a Permanant table
```
SELECT *
INTO department_permanent
FROM Department;
```

2. Creating a Temporary Table
```
SELECT *
INTO TEMP TABLE department_temp
FROM Department;
```
</details>

<details>
    <summary><h3 id="postgresql---alter-table">PostgreSQL - ALTER TABLE</h3></summary>
The ALTER TABLE statement in PostgreSQL is used to modify the structure of an existing table without deleting the existing data.

- Modifies table structure by adding, modifying, dropping, or renaming columns and tables.
- Adds or removes constraints such as PRIMARY KEY, FOREIGN KEY, UNIQUE and CHECK.

1. Add a new column
```
ALTER TABLE Department
ADD COLUMN Description VARCHAR(100);
```

2. Rename a Column
```
ALTER TABLE Department
RENAME COLUMN description TO department_description;
```

3. Change the Data Type of a Column
```
ALTER TABLE Department
ALTER COLUMN groupname TYPE VARCHAR(100);
```

4. Rename the Table
```
ALTER TABLE Department
RENAME TO department_details;
```

5. Add a CHECK Constraint
```
ALTER TABLE humanresources.department_details
ADD CONSTRAINT check_department_id
CHECK (departmentid > 0);
```

6. Drop a Column
```
ALTER TABLE Department_details
DROP COLUMN department_description;
```

7. Truncate a Table
```
TRUNCATE TABLE Department;
```

8. COPY TABLE with data
```
CREATE TABLE department_copy AS
SELECT *
FROM Department;
```

9. Copy table structure only
```
CREATE TABLE department_structure AS
SELECT *
FROM Department
WITH NO DATA;
```

10. Copy data into an existing table
```
INSERT INTO department_copy
SELECT *
FROM Department;
```
</details>

<details>
    <summary><h3 id="postgresql---insert">PostgreSQL - INSERT</h3></summary>P
```
CREATE TABLE ProductCategory (
    ProductCategoryID SERIAL PRIMARY KEY,
    Name VARCHAR(50) NOT NULL,
    rowguid UUID DEFAULT gen_random_uuid(),
    ModifiedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

1. Insert a Single Row
```
INSERT INTO ProductCategory (Name)
VALUES ('Electronics');
```

2. Insert Multiple Rows
```
INSERT INTO ProductCategory (Name)
VALUES
    ('Furniture'),
    ('Clothing'),
    ('Accessories'),
    ('Stationery');
```

3. Insert Values into Selected Columns
```
INSERT INTO ProductCategory (ProductCategoryID, Name)
VALUES (10, 'Sports');
```

4. Insert Multiple Values in various rows
```
INSERT INTO ProductCategory (Name)
VALUES
    ('Electronics'),
    ('Furniture'),
    ('Clothing'),
    ('Accessories');
```

5. Inserting Multiple Rows Without Specifying Column Names
```
INSERT INTO ProductCategory
VALUES
    (1, 'Electronics', DEFAULT, DEFAULT),
    (2, 'Furniture', DEFAULT, DEFAULT),
    (3, 'Clothing', DEFAULT, DEFAULT),
    (4, 'Accessories', DEFAULT, DEFAULT);
```
</details>

<details>
    <summary><h3 id="postgresql---update-statement">PostgreSQL - UPDATE Statement</h3></summary>
The PostgreSQL UPDATE statement is used to modify existing data in a table by changing the values of one or more columns.

- The WHERE clause specifies which rows should be updated.
- Without the WHERE clause, all rows in the table are updated.
- Multiple columns can be updated in a single statement.

1. Update a Single Column
```
UPDATE ProductCategory
SET Name = 'Home Appliances'
WHERE ProductCategoryID = 1;
```

2. Update Multiple Columns
```
UPDATE ProductCategory
SET Name = 'Electronic Devices',
    ModifiedDate = CURRENT_TIMESTAMP
WHERE ProductCategoryID = 2;
```

3. Update Multiple Rows
```
UPDATE ProductCategory
SET Name = 'General Products'
WHERE ProductCategoryID IN (3, 4);
```

4. Omitting the WHERE Clause
```
UPDATE ProductCategory
SET ModifiedDate = CURRENT_TIMESTAMP;
```
</details>

<details>
<summary><h3 id="postgresql---delete-statement">PostgreSQL - DELETE Statement</h3></summary>
The DELETE statement in PostgreSQL is used to remove one or more rows from a table. The WHERE clause specifies which rows should be deleted. If the WHERE clause is omitted, all rows in the table are deleted, while the table structure remains unchanged.

1. Delete a single row
```
DELETE FROM ProductCategory
WHERE ProductCategoryID = 1;
```

2. Delete Multiple Rows
```
DELETE FROM ProductCategory
WHERE ProductCategoryID IN (2, 3);
```

3. Delete All Rows
```
DELETE FROM ProductCategory;
```
</details>

<details>
<summary><h3 id="postgresql---upsert-statement">PostgreSQL - Upsert Statement</h3></summary>
The PostgreSQL UPSERT operation is used to insert a new row into a table or update an existing row if a conflict occurs. It is implemented using the INSERT ... ON CONFLICT clause, which helps prevent duplicate records and simplifies insert-or-update operations.

- Prevent duplicate records based on PRIMARY KEY or UNIQUE constraints.
- Simplify data synchronization and bulk data operations.

1. Update an Existing Row Using UPSERT
```
INSERT INTO ProductCategory (ProductCategoryID, Name)
VALUES (1, 'Smartphones')
ON CONFLICT (ProductCategoryID)
DO UPDATE
SET Name = EXCLUDED.Name;
```

2. Insert a New Row Using UPSERT
```
INSERT INTO ProductCategory (ProductCategoryID, Name)
VALUES (10, 'Gaming')
ON CONFLICT (ProductCategoryID)
DO UPDATE
SET Name = EXCLUDED.Name;
```

3. Skip Insert Using ON CONFLICT DO NOTHING
```
INSERT INTO ProductCategory (ProductCategoryID, Name)
VALUES (1, 'Electronics')
ON CONFLICT (ProductCategoryID)
DO NOTHING;
```

4. UPSERT Using ON CONFLICT ON CONSTRAINT
```
INSERT INTO ProductCategory (ProductCategoryID, Name)
VALUES (1, 'Home Appliances')
ON CONFLICT ON CONSTRAINT productcategory_pkey
DO UPDATE
SET Name = EXCLUDED.Name;
```

5. UPSERT Using WHERE
```
INSERT INTO ProductCategory (ProductCategoryID, Name)
VALUES (1, 'Smart Devices')
ON CONFLICT (ProductCategoryID)
DO UPDATE
SET Name = EXCLUDED.Name
WHERE ProductCategory.Name <> EXCLUDED.Name;
```
</details>

<details>
<summary><h3 id="postgresql---transactions">PostgreSQL - Transactions</h3></summary>
A PostgreSQL transaction groups one or more SQL statements (such as INSERT, UPDATE, DELETE and SELECT) into a single unit of work. It ensures that either all operations are completed successfully or none of them are applied, helping maintain data consistency and integrity.

- Execute multiple SQL statements as a single unit.
- Commit all changes only after successful execution and roll back changes if an error occurs.
- Ensure reliable and consistent database operations.
</details>

<details>
    <summary><h3 id="acid-properties">ACID Properties</h3></summary>
Atomicity: Ensures that all operations in a transaction are completed successfully or none of them are applied. 
Consistency: Ensures that the database moves from one valid state to another while following all constraints and rules. 
Isolation: Ensures that concurrent transactions do not interfere with each other. 
Durability: Ensures that committed changes are permanently stored, even if the database system crashes.

<h5>PostgreSQL Transaction Control Commands</h5>
1. BEGIN Command
```
BEGIN;
-- or
BEGIN TRANSACTION;
```

2. COMMIT Command
```
COMMIT;
```

3. ROLLBACK Command
```
ROLLBACK;
```

4. SAVEPOINT Command
```
SAVEPOINT savepoint_name;
```

5. ROLLBACK TO SAVEPOINT
```
ROLLBACK TO SAVEPOINT savepoint_name;
```

6. RELEASE SAVEPOINT
```
RELEASE SAVEPOINT savepoint_name;
```
</details>

<details>
    <summary><h3 id="types-of-postgresql-transactions">Types of PostgreSQL Transactions</h3></summary>
Read Transactions: Retrieve data using SELECT statements. 
Write Transactions: Modify data using INSERT, UPDATE or DELETE. 
Implicit Transactions: PostgreSQL automatically treats each SQL statement as a transaction when no explicit transaction is started. 
Explicit Transactions: Transactions manually controlled using BEGIN, COMMIT and ROLLBACK.

<h5> Best Practices </h5>
- Keep transactions as short as possible to reduce locking.
- Commit transactions only after verifying all operations.
- Use ROLLBACK to recover from errors.
- Use SAVEPOINT when partial rollback is required.
- Avoid long-running transactions to improve concurrency and performance.
</details>

<details>
    <summary><h3 id="postgresql-commit-command">PostgreSQL Commit Command</h3></summary>
In PostgreSQL, the COMMIT command is used to finalize a transaction by saving all changes made during that transaction to the database. It ensures that any modifications to the database, such as inserts, updates, or deletes, are permanently stored. As shown in the given below syntax of PostgreSQL COMMIT, all three variations achieve the same goal. They save the changes made during the current transaction to the database. Unlike other database languages in PostgreSQL, we commit the transaction in 3 different forms which are mentioned above.

1. Inserting Data with COMMIT
```
BEGIN;

INSERT INTO BankStatements (customer_id, full_name, balance)
VALUES (4, 'Priya Chetri', 500);

COMMIT;
```

2. Updating Data with COMMIT
```
BEGIN;

UPDATE BankStatements
SET balance = balance - 500
WHERE customer_id = 1;

UPDATE BankStatements
SET balance = balance + 500
WHERE customer_id = 2;

COMMIT;
```
</details>

<details> 
    <summary><h3 id="postgresql---primary-key">PostgreSQL - Primary Key</h3></summary>
The PRIMARY KEY constraint in PostgreSQL uniquely identifies each record in a table. Every table can have only one primary key, which can consist of one or more columns.

- Prevent duplicate values in the primary key column.
- Disallow NULL values in the primary key.
- Improve query performance by automatically creating a unique index.

1. Primary key during table creation
```
CREATE TABLE Products (
    ProductID SERIAL PRIMARY KEY,
    ProductName VARCHAR(100) NOT NULL,
    Category VARCHAR(50),
    Price NUMERIC(10,2),
    StockQuantity INTEGER
);
```


<h5> Types of Primary Key </h5>
Simple Primary Key: A primary key that consists of a single column. <br>
Composite Primary Key: A primary key that consists of two or more columns.

2. Verify the PRIMARY KEY Constraint
```
INSERT INTO Product (ProductID, Name)
VALUES (1, 'Test Product');
```

3. Add a PRIMARY KEY to an Existing Table
```
ALTER TABLE Product
ADD PRIMARY KEY (ProductID);
```

4. Create a Table with a Composite PRIMARY KEY
```
CREATE TABLE BusinessEntityAddress_Copy (
    BusinessEntityID INTEGER,
    AddressID INTEGER,
    AddressTypeID INTEGER,
    rowguid UUID,
    ModifiedDate TIMESTAMP,
    PRIMARY KEY (BusinessEntityID, AddressID, AddressTypeID)
);
```
</details>

<details> <summary><h3 id="postgresql---foreign-key">PostgreSQL - Foreign Key</h3></summary>
A FOREIGN KEY constraint in PostgreSQL is used to establish a relationship between two tables by ensuring that values in the child table match existing values in the parent table. It helps maintain referential integrity by preventing invalid references between related tables.

- Prevent orphan records and invalid data relationships.
- Use actions such as CASCADE, SET NULL and RESTRICT when updating or deleting related records.

##### Parent Tables
Table 1:
```
CREATE TABLE FK_Practice.BusinessEntity (
    BusinessEntityID INT PRIMARY KEY,
    EntityName VARCHAR(100) NOT NULL
);
```

Table 2:
```
CREATE TABLE FK_Practice.Address (
    AddressID INT PRIMARY KEY,
    City VARCHAR(50) NOT NULL,
    State VARCHAR(50),
    PostalCode VARCHAR(10)
);
```

Table 3:
```
CREATE TABLE FK_Practice.AddressType (
    AddressTypeID INT PRIMARY KEY,
    Name VARCHAR(50) NOT NULL
);
```

Child Table
Table 1:
```
CREATE TABLE FK_Practice.BusinessEntityAddress (
    BusinessEntityID INT NOT NULL,
    AddressID INT NOT NULL,
    AddressTypeID INT NOT NULL,
    ModifiedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    PRIMARY KEY (BusinessEntityID, AddressID, AddressTypeID)
);
```

1. Add Foreign Key – BusinessEntityID
```
ALTER TABLE FK_Practice.BusinessEntityAddress
ADD CONSTRAINT FK_BusinessEntity
FOREIGN KEY (BusinessEntityID)
REFERENCES FK_Practice.BusinessEntity (BusinessEntityID);
```

2. Add Foreign Key – AddressID
```
ALTER TABLE FK_Practice.BusinessEntityAddress
ADD CONSTRAINT FK_Address
FOREIGN KEY (AddressID)
REFERENCES FK_Practice.Address (AddressID);
```

3. Add Foreign Key – AddressTypeID
```
ALTER TABLE FK_Practice.BusinessEntityAddress
ADD CONSTRAINT FK_AddressType
FOREIGN KEY (AddressTypeID)
REFERENCES FK_Practice.AddressType (AddressTypeID);
```

4. Verify Foreign Keys
```
SELECT
    conname AS constraint_name,
    conrelid::regclass AS table_name,
    confrelid::regclass AS referenced_table
FROM pg_constraint
WHERE contype = 'f'
AND connamespace = 'fk_practice'::regnamespace;
```

5. Test the Foreign Key constraint
```
INSERT INTO FK_Practice.BusinessEntityAddress
(BusinessEntityID, AddressID, AddressTypeID)
VALUES (99, 101, 2);
```
</details>

<details>
    <summary><h3 id="postgresql---check-constraint">PostgreSQL - CHECK Constraint</h3></summary>
The CHECK constraint in PostgreSQL is used to enforce a condition on the values stored in a column or a group of columns. It ensures that only values satisfying the specified condition can be inserted or updated in the table. The CHECK constraint allows users to:

- Prevent invalid data from being inserted or updated.
- Maintain data integrity in the database.
- Apply validation rules at the column or table level.

```
ALTER TABLE FK_Practice.BusinessEntity
ADD CONSTRAINT chk_entityname
CHECK (LENGTH(EntityName) >= 3);
```
</details>

<details> 
    <summary><h3 id="postgresql---unique-constraint">PostgreSQL - UNIQUE Constraint</h3></summary>
The UNIQUE constraint in PostgreSQL ensures that all values in a column or a group of columns are unique across the table. Unlike a PRIMARY KEY, a table can have multiple UNIQUE constraints and a UNIQUE column can contain NULL values (unless it is also defined as NOT NULL).

- Prevent duplicate values in one or more columns.
- Maintain data uniqueness and consistency.
- Create unique constraints during table creation or using ALTER TABLE.

```
ALTER TABLE FK_Practice.AddressType
ADD CONSTRAINT uq_addresstype_name
UNIQUE (Name);
```
</details>

<details> 
    <summary><h3 id="postgresql---not-null-constraint">PostgreSQL - NOT NULL Constraint</h3></summary>
The NOT NULL constraint in PostgreSQL ensures that a column always contains a value and cannot store NULL.

- Enforce mandatory fields in a table.
- Improve data consistency and integrity.

```
ALTER TABLE FK_Practice.BusinessEntity
ALTER COLUMN EntityName SET NOT NULL;
```
</details>

<details> <summary><h3 id="joins">JOINS</h3></summary>
PostgreSQL JOIN combines rows from two or more tables based on a related column. It helps in:

- Matching records using common columns.
- Simplifying data retrieval from relational databases.
- Creating meaningful result sets by combining information from different tables.
<details>
<summary><h5 id="types-of-joins">Types of Joins </h5></summary>
1. INNER JOIN
- Retrieving only matching records from both tables.
- Combining related data using a common column.
- Excluding rows without matching values.
- Maintaining accurate relationships between tables.

2. LEFT JOIN - LEFT JOIN returns all rows from the left table and matching rows from the right table. It helps in:
- Returning all records from the left table.
- Displaying matching records from the right table.
- Showing NULL values when no matching record exists.
- Retrieving complete data from the left table.

3. RIGHT JOIN - RIGHT JOIN returns all rows from the right table and the matching rows from the left table. It helps in:
- Returning all records from the right table.
- Displaying matching records from the left table.
- Showing NULL values where no match exists.
- Retrieving complete data from the right table.

4. FULL JOIN - FULL JOIN combines the results of both LEFT JOIN and RIGHT JOIN. It helps in:
- Returning all rows from both tables.
- Displaying matching records from both tables.
- Showing NULL values where no match exists.
- Retrieving complete information from both tables.

5. NATURAL JOIN - NATURAL JOIN automatically joins two tables based on columns having the same name and compatible data types. It returns only the rows where the common column values match.
- Automatically joining tables using common column names.
- Returning matching rows from both tables.
- Displaying the common column only once in the result.
- Reducing the need to specify the join condition explicitly.
</details>

<details>
<h5> 2. INNER JOIN </h5>
The INNER JOIN in PostgreSQL returns only the rows that have matching values in both tables based on a common column.

- Retrieve related information from multiple tables.
- Filter out rows without matching values.
- Produce combined results for analysis and reporting.
</details>

<details>
<h5> 3. FULL OUTER JOIN </h5>
The PostgreSQL FULL OUTER JOIN combines rows from two tables based on a common column.

- Returns all records from both tables.
- Displays NULL for unmatched rows.
- Combines matching records into a single result.
</details>

<details>
<h5> 4. SELF JOIN </h5>
The SELF JOIN in PostgreSQL is a regular join where a table is joined with itself. It is commonly used when rows within the same table are related to each other, such as employees and their managers or products and their parent products. The SELF JOIN helps in:

- Joining a table with itself.
- Retrieving related records from the same table.
- Comparing rows within a single table.
- Representing hierarchical relationships such as employees and managers.
</details>
</details>

<details>
<details>
<summary><h5 id="5-schema"> 5. SCHEMA </h5></summary>
A PostgreSQL schema is a logical container that organizes database objects such as tables, views, indexes, functions and sequences within a database. It helps group related objects and manage them efficiently.

- Stores related database objects in a single namespace.
- Enables better control over user access and permissions.


1. Create a Schema
2. Create a Table in a Schema
3. Retrieve Data from a Schema Table
4. Drop a Schema
</details>

<details>
<summary><h5 id="1-create-schema"> 1. CREATE SCHEMA </h5></summary>
The CREATE SCHEMA statement in PostgreSQL is used to create a new schema within a database. It provides a logical container for organizing database objects and managing them efficiently.

Creates a new schema in the current database.
Groups related database objects under a single namespace.
A. Create a New Schema<br> 
B. Create a Table Inside a Schema<br>
C. Retrieve Data from a Schema Table<br>
D. Create a Schema with AUTHORIZATION<br>
</details>

<details>
<summary><h5 id="2-drop-schema"> 2. DROP SCHEMA </h5></summary>
The DROP SCHEMA statement in PostgreSQL is used to remove an existing schema from a database. A schema can only be dropped if it is empty unless the CASCADE option is used, which removes the schema along with all the objects it contains. The DROP SCHEMA statement allows users to:

- Delete an empty schema using the default behavior.
- Remove a schema and all dependent objects using CASCADE.
- Prevent accidental deletion of dependent objects using RESTRICT.
A. Drop an Empty Schema<br>
B. Drop a Non-Empty Schema<br>
C. Drop a Schema Using CASCADE<br>
D. Drop a Schema Using RESTRICT<br>
</details>

<details>
<summary><h5 id="3-alter-schema"> 3. ALTER SCHEMA </h5></summary>
The ALTER SCHEMA statement in PostgreSQL is used to modify the properties of an existing schema. The ALTER SCHEMA statement allows users to:

- Rename an existing schema.
- Change the ownership of a schema.
- Manage schema properties without affecting its objects.
- Simplify database administration and maintenance.

A. Rename a Schema<br>
B. Verify the Renamed Schema<br>
C. Change the Schema Owner<br>
D. Create a Table in the Renamed Schema<br>
</details>
</details>

<details>
<summary><h3 id="functions">Functions</h3></summary>
PostgreSQL allows developers to create user-defined functions to encapsulate reusable logic, making database operations more efficient and modular. The CREATE FUNCTION statement is used to define a new function, supporting various procedural languages, with plpgsql being the most commonly used in PostgreSQL.

<h4 id="function-overloading">Function Overloading</h4>
Function overloading occurs when more than one function shares the same name but has different parameters. PostgreSQL supports this feature, allowing you to define multiple versions of a function that can handle different types of input. This is particularly useful when you need to perform similar operations with varying inputs.


<h4 id="drop-function">Drop Function</h4>
<h4 id="max-function">MAX Function</h4>
The MAX() function in PostgreSQL returns the highest value from a column. It can be used with numeric, date and text data types. MAX() ignores NULL values.

- Retrieve the latest date or maximum text value.
- Use with GROUP BY to find the maximum value for each group.

<h4 id="min-function">MIN Function</h4>
MIN() function in PostgreSQL is an aggregate function that returns the smallest value from a set of values in a column. It can be used with numeric, date and text data types and is commonly used with the GROUP BY clause.

- Retrieve the earliest date from a dataset.
- Determine the minimum value for each group.
- Summarize data using aggregate queries.

<h4 id="sum-function">SUM Function</h4>
The SUM() function in PostgreSQL returns the total of all non-NULL values in a numeric column. It is commonly used to calculate totals for numeric data.

- Calculate the total value of a numeric column.
- Find the sum of values for specific groups using GROUP BY.
- Generate summary reports from numeric data.

<h4 id="count-function">COUNT Function</h4>
The COUNT() function in PostgreSQL is an aggregate function that returns the number of rows or non-NULL values in a column. It is commonly used to count records in a table and can be combined with clauses such as WHERE, GROUP BY and HAVING. The COUNT() function helps users to:

- Count the total number of rows in a table.
- Count records that satisfy a specific condition.
- Use with GROUP BY and HAVING to summarize data.

<h4 id="extract-function">EXTRACT Function</h4>
PostgreSQL EXTRACT() function retrieves a specific part of a date, time or timestamp value, such as the year, month, day, hour or minute. It is commonly used for date and time analysis in SQL queries. Supports filtering, grouping and analyzing date and time data in SQL queries.

<h4 id="replace-function">REPLACE Function</h4>
REPLACE() function in PostgreSQL replaces all occurrences of a specified substring within a string with another substring.

- Modify text values without changing the original data.
- Clean and format string data.
- Update repeated text efficiently.

<h4 id="block-structure">Block Structure</h4>
A block in PostgreSQL is the basic unit of a PL/pgSQL program. It contains declarations, executable statements and optional exception handling. Blocks are commonly used in anonymous blocks, functions, procedures and triggers.

- Organize PostgreSQL code into logical sections.
- Declare variables and constants within a block.
- Execute multiple statements together.
- Handle runtime errors using exception blocks.

1. Basic Block Structure
2. Block with Variables and Calculations
3. Block with Exception Handling

<h4 id="variable">Variable</h4>
Variables in PostgreSQL are used to store and manage data temporarily within a block. They support different data types and make database programs more flexible and efficient.

- Declare and initialize values.
- Store query results for further processing.
- Perform calculations and data manipulation.
- Write cleaner and more maintainable code.

1. Declare and Initialize Variables
2. Assign a Value to a Variable
3. Copy a Data Type Using %TYPE
4. Variables in Nested Blocks
</details>

<details>
<summary><h3 id="procedures">Procedures</h3></summary>
<h4 id="stored-procedures">Stored Procedures</h4>
A stored procedure in PostgreSQL is a database object that contains a set of SQL and procedural statements stored in the database. Stored procedures are executed using the CALL statement and can accept parameters, perform calculations, and execute SQL statements.

- Reuse SQL logic across multiple operations.
- Automate repetitive database tasks.
- Organize complex database logic into reusable units.

1. Create a Simple Stored Procedure
2. Execute a Stored Procedure
3. Stored Procedure with Parameters
</details>

<details>
<summary><h3 id="triggers">Triggers</h3></summary>
<h4 id="create-trigger">CREATE TRIGGER</h4>
Triggers in PostgreSQL are powerful tools that allow you to automate actions in your database whenever certain events occur, like inserting, updating, or deleting data. From this article, we will better understand the CREATE TRIGGER Statement in PostgreSQL.

Steps to create:

- First, create a trigger function using the CREATE FUNCTION statement.
- Second, bind the trigger function to a table using the CREATE TRIGGER statement.

<h4 id="drop-trigger">DROP Trigger</h4>
The DROP TRIGGER statement in PostgreSQL is essential for managing database triggers effectively. Triggers in PostgreSQL are database callbacks that automatically execute functions in response to certain events, such as INSERT, UPDATE, or DELETE. DROP TRIGGER provides database administrators and developers with control over the behavior of tables, allowing them to remove unnecessary or outdated triggers, and ensuring efficient database management.

1. Creating a Function
2. Creating a Trigger
3. Dropping the Trigger

<h4 id="disabling-a-trigger">Disabling a Trigger</h4>
Triggers in PostgreSQL are powerful tools that automatically execute predefined functions whenever specific events like INSERT, UPDATE, or DELETE occur on a table. However, there are times when you may need to temporarily disable a trigger, such as during bulk inserts, data migrations, or testing phases.

1. Creating a Sample Table
2. Creating a Trigger Function
3. Creating a Trigger
4. Disabling the Trigger

<h4 id="enabling-a-trigger">Enabling a Trigger</h4>
A PostgreSQL trigger is a function that is automatically invoked whenever a specified event occurs on a table, such as an insert, update, or delete operation. Triggers are powerful tools for enforcing business rules, maintaining data integrity, and automating system tasks. PostgreSQL provides the option to enable or disable triggers as needed. When a trigger is disabled, it does not fire during the triggering event. To ensure a trigger fires, it must be enabled.
</details>

<details>
<summary><h3 id="indexes">Indexes</h3></summary>
<summary><h5 id="create-index"> CREATE INDEX </h5></summary>
The CREATE INDEX statement in PostgreSQL is used to create an index on one or more columns of a table. Indexes improve the speed of data retrieval operations, especially for queries that frequently use the WHERE, JOIN or ORDER BY clauses.

- Improve query performance and Speed up data retrieval.
- Optimize searches on frequently used columns.
- Enhance the performance of sorting and join operations.

1. Create an Index on single Column.
2. Create an Index on multiple Column.

<summary><h5 id="list-indexes"> List Indexes </h5></summary>
Indexes in PostgreSQL are crucial for optimizing query performance, helping speed up data retrieval by allowing faster access to rows in a table. PostgreSQL does not provide a direct SHOW INDEXES command like some other databases; however, you can use the pg_indexes view and the psql command line to list and manage indexes effectively.

1. Using 'pg_indexes' view
A. Listing Indexes by Schema
B. Listing Indexes for a Specific Table

2. Using psql command
A. Viewing Indexes for 'customer' Table
B. Viewing Indexes for 'film' Table

<summary><h5 id="unique-index"> UNIQUE Index </h5></summary>
UNIQUE index in PostgreSQL ensures that all values in the indexed column (or combination of columns) are unique.

- Prevent duplicate values in a column.
- Enforce data integrity and Improve query performance.
- Create unique indexes on single or multiple columns.

1. Create a UNIQUE Index on a Single Column
2. Create a UNIQUE Index on Multiple Columns
3. Insert a Duplicate Value
</details>
