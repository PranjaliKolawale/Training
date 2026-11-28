# PostgreSQL

PostgreSQL is an open-source relational database management system (RDBMS) that stores and manages data in structured tables using SQL.

- Designed to manage structured data with high reliability and consistency.
- Supports advanced SQL features, transactions, indexes, and stored procedures.
- Handles relational, JSON, array, and custom data types efficiently.
- Used by banking, e-commerce, healthcare, and enterprise applications to manage large volumes of data securely.

## Table of Contents

- [PostgreSQL Overview](#postgresql-overview)
- [Data Types](#data-types)
- [Basic SQL Operations](#basic-sql-operations)
- [Data Retrieval](#data-retrieval)
- [Data Manipulation](#data-manipulation)
- [Transactions](#transactions)
- [Constraints](#constraints)
- [Joins and Schema](#joins-and-schema)
- [Functions and Procedures](#functions-and-procedures)
- [Triggers](#triggers)
- [Indexes](#indexes)

<a id="postgresql-overview"></a>
<details>
<summary><strong>PostgreSQL Overview</strong></summary>

### Data Types of PostgreSQL

| Category | Data Types | Description |
|----------|------------|-------------|
| Numeric Types | Integer, BIG INT, DECIMAL | Store numeric values |
| Character Types | VARCHAR, TEXT | Store text and strings |
| Date and Time Types | DATE, TIMESTAMP | Store date and time values |
| Boolean Type | Boolean | Store TRUE, FALSE or NULL |
| JSON Types | JSON, JSONB | Store JSON documents |

### Working with PostgreSQL

- Stores data in tables using a row-based structure.
- Uses a relational model to manage and organize data.
- Records transactions in write-ahead logs (WAL) for durability and recovery.
- Employs Multi-Version Concurrency Control (MVCC) to handle concurrent transactions.
- Ensures data consistency, reliability and high performance.

### Why Choose PostgreSQL

1. Open source and free, with a strong developer community.
2. Advanced SQL support: complex queries, joins, subqueries, views, stored procedures and triggers.
3. ACID-compliant transactions ensure data integrity.
4. JSON support makes it suitable for modern applications.
5. Extensible through custom functions, data types and extensions.
6. Optimized for large datasets and complex workloads.
7. Supports popular languages including Python, Java, C/C++, C#, Node.js, Go, Ruby, Perl and Tcl.

### Applications

1. Enterprise applications requiring reliability.
2. Data analytics and warehousing.
3. Financial and banking systems.
4. Geographic Information Systems (GIS) using PostGIS.
5. Web applications and web services.

</details>

<a id="data-types"></a>
<details>
<summary><strong>Data Types</strong></summary>

### PostgreSQL Data Types

#### 1. Numeric Types

| Name | Description |
|------|-------------|
| smallint | 2-byte integer |
| integer | 4-byte integer |
| bigint | 8-byte integer |
| decimal(p,s) | Exact numeric value with precision and scale |
| numeric(p,s) | Exact numeric value with precision and scale |
| real | 4-byte floating-point number |
| double precision | 8-byte floating-point number |
| serial | Auto-incrementing integer |
| bigserial | Auto-incrementing large integer |

#### 2. Monetary Type

| Name | Description |
|------|-------------|
| money | Fixed-point type used for storing currency values |

#### 3. Character Types

| Name | Description |
|------|-------------|
| char(n) | Fixed-length character type |
| varchar(n) | Variable-length character type with a maximum length of n |
| text | Variable-length character type with no specific length limit |

#### 4. Binary Type

| Name | Description |
|------|-------------|
| bytea | Stores binary data as a byte array |

#### 5. Date and Time Types

| Name | Description |
|------|-------------|
| date | Stores calendar dates |
| time | Stores time of day |
| timestamp | Stores date and time without time zone |
| timestamptz | Stores date and time with time zone |
| interval | Represents a span of time |

#### 6. Boolean Type

| Name | Description |
|------|-------------|
| boolean | Stores true, false or NULL values |

#### 7. Enumerated Type

| Name | Description |
|------|-------------|
| enum | User-defined type with a fixed set of values |

#### 8. Geometric Types

| Name | Description |
|------|-------------|
| point | Point in 2D space |
| line | Infinite line |
| lseg | Line segment |
| box | Rectangular box |
| path | Open or closed path |
| polygon | Polygon |
| circle | Circle with center and radius |

#### 9. Other Data Types

| Name | Description |
|------|-------------|
| UUID | 128-bit universally unique identifier |
| JSON | JSON data stored as text |
| JSONB | Binary-optimized JSON data |
| INET | IPv4 or IPv6 address |
| CIDR | Network block |
| MACADDR | MAC address |
| TSVECTOR | Full-text search document |

</details>

<a id="basic-sql-operations"></a>
<details>
<summary><strong>Basic SQL Operations</strong></summary>

### Create a Table

```sql
CREATE TABLE Currency (
    CurrencyCode CHAR(3) NOT NULL,
    Name VARCHAR(100) NOT NULL,
    ModifiedDate TIMESTAMP NOT NULL DEFAULT NOW()
);
```

### Insert Data

```sql
INSERT INTO Currency (CurrencyCode, Name, ModifiedDate)
VALUES ('AED', 'Emirati Dirham', '2019-04-30 00:00:00');
```

### Query Data

```sql
SELECT * FROM Currency;
```

### Create and Restore a Database

```sql
CREATE DATABASE mydatabase;
```

```bash
pg_restore -U postgres -d dvdrental dvdrental.tar
```

### ALTER Database

```sql
ALTER DATABASE database_name RENAME TO new_database_name;
ALTER DATABASE database_name OWNER TO new_owner;
ALTER DATABASE database_name SET TABLESPACE tablespace_name;
ALTER DATABASE database_name CONNECTION LIMIT 10;
```

### CREATE TABLE

```sql
CREATE TABLE Department (
    DepartmentID SERIAL NOT NULL,
    Name VARCHAR(50) NOT NULL,
    GroupName VARCHAR(50) NOT NULL,
    ModifiedDate TIMESTAMP NOT NULL DEFAULT NOW()
);
```

### ALTER TABLE

```sql
ALTER TABLE Department ADD COLUMN Description VARCHAR(100);
ALTER TABLE Department RENAME COLUMN description TO department_description;
ALTER TABLE Department ALTER COLUMN groupname TYPE VARCHAR(100);
ALTER TABLE Department RENAME TO department_details;
ALTER TABLE Department DROP COLUMN department_description;
TRUNCATE TABLE Department;

CREATE TABLE department_copy AS
SELECT * FROM Department;

CREATE TABLE department_structure AS
SELECT * FROM Department
WITH NO DATA;

INSERT INTO department_copy
SELECT * FROM Department;
```

</details>

<a id="data-retrieval"></a>
<details>
<summary><strong>Data Retrieval</strong></summary>

### SELECT

```sql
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

```sql
SELECT * FROM books;
SELECT book_title, price FROM books;
SELECT book_title, price FROM books WHERE price > 600;
SELECT * FROM books ORDER BY price DESC;
```

### WHERE

```sql
SELECT * FROM production.product
WHERE ListPrice > 1000;

SELECT * FROM production.product
WHERE Color = 'Black'
AND ListPrice > 500;

UPDATE production.product
SET ListPrice = 1500
WHERE ProductID = 1;
```

### ORDER BY

```sql
SELECT ProductID, Name, ListPrice
FROM Production.Product
ORDER BY ListPrice ASC;

SELECT ProductID, Name, ListPrice
FROM Production.Product
ORDER BY ListPrice DESC;

SELECT ProductID, Name, Color, ListPrice
FROM Production.Product
ORDER BY Color ASC, ListPrice DESC;

SELECT ProductID, Name, ListPrice
FROM Production.Product
ORDER BY ListPrice DESC
LIMIT 5;
```

### FETCH

```sql
SELECT * FROM Product
ORDER BY ProductID ASC
LIMIT 10;

SELECT * FROM Product
OFFSET 5;
```

### IN

```sql
SELECT * FROM production.product
WHERE ProductID IN (1, 3, 5);

SELECT * FROM production.product
WHERE ListPrice NOT IN (20, 80, 1200);
```

### HAVING

```sql
SELECT Color, COUNT(*) AS total_products
FROM Product
GROUP BY Color
HAVING COUNT(*) > 1;

SELECT Color, SUM(ListPrice) AS total_price
FROM Product
GROUP BY Color
HAVING SUM(ListPrice) > 1000;

SELECT Color, AVG(ListPrice) AS average_price
FROM Product
GROUP BY Color
HAVING AVG(ListPrice) > 100;
```

### GROUP BY

```sql
SELECT CountryRegionCode
FROM Sales.SalesTerritory
GROUP BY CountryRegionCode;

SELECT
    st.Name AS region,
    SUM(so.TotalDue) AS total_sales
FROM Sales.SalesOrderHeader so
JOIN Sales.SalesTerritory st
    ON so.TerritoryID = st.TerritoryID
GROUP BY st.Name
ORDER BY total_sales DESC;

SELECT
    TerritoryID,
    Status,
    COUNT(*) AS total_orders,
    SUM(TotalDue) AS total_sales
FROM Sales.SalesOrderHeader
GROUP BY TerritoryID, Status
ORDER BY TerritoryID, Status;
```

### LIKE

```sql
SELECT ProductID, Name, Color, ListPrice
FROM production.product
WHERE Name LIKE 'M%';

SELECT ProductID, Name, Color, ListPrice
FROM production.product
WHERE Name LIKE '%Bike%';

SELECT ProductID, Name, Color, ListPrice
FROM production.product
WHERE Name LIKE 'M___';

SELECT ProductID, Name, Color, ListPrice
FROM production.product
WHERE Name NOT LIKE 'M%';
```

### BETWEEN

```sql
SELECT ProductID, Name, ListPrice
FROM Product
WHERE ListPrice BETWEEN 100 AND 1000;

SELECT ProductID, Name, ListPrice
FROM Product
WHERE ListPrice NOT BETWEEN 100 AND 1000;

SELECT ProductID, Name, Color
FROM production.product
WHERE Name BETWEEN 'A' AND 'M';
```

### SELECT INTO

```sql
SELECT *
INTO department_permanent
FROM Department;

SELECT *
INTO TEMP TABLE department_temp
FROM Department;
```

</details>

<a id="data-manipulation"></a>
<details>
<summary><strong>Data Manipulation</strong></summary>

### INSERT

```sql
CREATE TABLE ProductCategory (
    ProductCategoryID SERIAL PRIMARY KEY,
    Name VARCHAR(50) NOT NULL,
    rowguid UUID DEFAULT gen_random_uuid(),
    ModifiedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO ProductCategory (Name)
VALUES ('Electronics');

INSERT INTO ProductCategory (Name)
VALUES
    ('Furniture'),
    ('Clothing'),
    ('Accessories'),
    ('Stationery');
```

### UPDATE

```sql
UPDATE ProductCategory
SET Name = 'Home Appliances'
WHERE ProductCategoryID = 1;

UPDATE ProductCategory
SET Name = 'Electronic Devices',
    ModifiedDate = CURRENT_TIMESTAMP
WHERE ProductCategoryID = 2;

UPDATE ProductCategory
SET Name = 'General Products'
WHERE ProductCategoryID IN (3, 4);

UPDATE ProductCategory
SET ModifiedDate = CURRENT_TIMESTAMP;
```

### DELETE

```sql
DELETE FROM ProductCategory
WHERE ProductCategoryID = 1;

DELETE FROM ProductCategory
WHERE ProductCategoryID IN (2, 3);

DELETE FROM ProductCategory;
```

### UPSERT

```sql
INSERT INTO ProductCategory (ProductCategoryID, Name)
VALUES (1, 'Smartphones')
ON CONFLICT (ProductCategoryID)
DO UPDATE
SET Name = EXCLUDED.Name;

INSERT INTO ProductCategory (ProductCategoryID, Name)
VALUES (10, 'Gaming')
ON CONFLICT (ProductCategoryID)
DO UPDATE
SET Name = EXCLUDED.Name;

INSERT INTO ProductCategory (ProductCategoryID, Name)
VALUES (1, 'Electronics')
ON CONFLICT (ProductCategoryID)
DO NOTHING;

INSERT INTO ProductCategory (ProductCategoryID, Name)
VALUES (1, 'Smart Devices')
ON CONFLICT (ProductCategoryID)
DO UPDATE
SET Name = EXCLUDED.Name
WHERE ProductCategory.Name <> EXCLUDED.Name;
```

</details>

<a id="transactions"></a>
<details>
<summary><strong>Transactions</strong></summary>

A PostgreSQL transaction groups SQL statements into a single unit of work.

### ACID Properties

- **Atomicity:** all operations succeed or none are applied.
- **Consistency:** the database moves between valid states.
- **Isolation:** concurrent transactions do not interfere.
- **Durability:** committed changes remain after a crash.

### Transaction Commands

```sql
BEGIN;
-- or
BEGIN TRANSACTION;

COMMIT;
ROLLBACK;

SAVEPOINT savepoint_name;
ROLLBACK TO SAVEPOINT savepoint_name;
RELEASE SAVEPOINT savepoint_name;
```

### Transaction Types

- **Read transaction:** uses SELECT.
- **Write transaction:** uses INSERT, UPDATE or DELETE.
- **Implicit transaction:** PostgreSQL treats each statement as a transaction.
- **Explicit transaction:** manually controlled with BEGIN, COMMIT and ROLLBACK.

### Commit Example

```sql
BEGIN;

INSERT INTO BankStatements (customer_id, full_name, balance)
VALUES (4, 'Priya Chetri', 500);

COMMIT;
```

```sql
BEGIN;

UPDATE BankStatements
SET balance = balance - 500
WHERE customer_id = 1;

UPDATE BankStatements
SET balance = balance + 500
WHERE customer_id = 2;

COMMIT;
```

### Best Practices

- Keep transactions short.
- Commit only after verifying operations.
- Use ROLLBACK to recover from errors.
- Use savepoints for partial rollback.
- Avoid long-running transactions.

</details>

<a id="constraints"></a>
<details>
<summary><strong>Constraints</strong></summary>

### PRIMARY KEY

```sql
CREATE TABLE Products (
    ProductID SERIAL PRIMARY KEY,
    ProductName VARCHAR(100) NOT NULL,
    Category VARCHAR(50),
    Price NUMERIC(10,2),
    StockQuantity INTEGER
);

ALTER TABLE Product
ADD PRIMARY KEY (ProductID);

CREATE TABLE BusinessEntityAddress_Copy (
    BusinessEntityID INTEGER,
    AddressID INTEGER,
    AddressTypeID INTEGER,
    rowguid UUID,
    ModifiedDate TIMESTAMP,
    PRIMARY KEY (BusinessEntityID, AddressID, AddressTypeID)
);
```

### FOREIGN KEY

```sql
CREATE TABLE FK_Practice.BusinessEntity (
    BusinessEntityID INT PRIMARY KEY,
    EntityName VARCHAR(100) NOT NULL
);

CREATE TABLE FK_Practice.Address (
    AddressID INT PRIMARY KEY,
    City VARCHAR(50) NOT NULL,
    State VARCHAR(50),
    PostalCode VARCHAR(10)
);

CREATE TABLE FK_Practice.AddressType (
    AddressTypeID INT PRIMARY KEY,
    Name VARCHAR(50) NOT NULL
);

CREATE TABLE FK_Practice.BusinessEntityAddress (
    BusinessEntityID INT NOT NULL,
    AddressID INT NOT NULL,
    AddressTypeID INT NOT NULL,
    ModifiedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (BusinessEntityID, AddressID, AddressTypeID)
);

ALTER TABLE FK_Practice.BusinessEntityAddress
ADD CONSTRAINT FK_BusinessEntity
FOREIGN KEY (BusinessEntityID)
REFERENCES FK_Practice.BusinessEntity (BusinessEntityID);

ALTER TABLE FK_Practice.BusinessEntityAddress
ADD CONSTRAINT FK_Address
FOREIGN KEY (AddressID)
REFERENCES FK_Practice.Address (AddressID);

ALTER TABLE FK_Practice.BusinessEntityAddress
ADD CONSTRAINT FK_AddressType
FOREIGN KEY (AddressTypeID)
REFERENCES FK_Practice.AddressType (AddressTypeID);
```

### CHECK

```sql
ALTER TABLE FK_Practice.BusinessEntity
ADD CONSTRAINT chk_entityname
CHECK (LENGTH(EntityName) >= 3);
```

### UNIQUE

```sql
ALTER TABLE FK_Practice.AddressType
ADD CONSTRAINT uq_addresstype_name
UNIQUE (Name);
```

### NOT NULL

```sql
ALTER TABLE FK_Practice.BusinessEntity
ALTER COLUMN EntityName SET NOT NULL;
```

</details>

<a id="joins-and-schema"></a>
<details>
<summary><strong>Joins and Schema</strong></summary>

### JOIN Types

- **INNER JOIN:** returns matching rows from both tables.
- **LEFT JOIN:** returns all left rows and matching right rows.
- **RIGHT JOIN:** returns all right rows and matching left rows.
- **FULL OUTER JOIN:** returns all rows from both tables.
- **SELF JOIN:** joins a table with itself.
- **NATURAL JOIN:** joins tables by columns with the same name.

### LEFT JOIN Example

```sql
SELECT *
FROM left_table
LEFT JOIN right_table
ON left_table.id = right_table.id;
```

### INNER JOIN Example

```sql
SELECT *
FROM table_a
INNER JOIN table_b
ON table_a.id = table_b.id;
```

### FULL OUTER JOIN Example

```sql
SELECT *
FROM table_a
FULL OUTER JOIN table_b
ON table_a.id = table_b.id;
```

### Schema

```sql
CREATE SCHEMA my_schema;
CREATE TABLE my_schema.employee (id INTEGER, name VARCHAR(100));
SELECT * FROM my_schema.employee;
DROP SCHEMA my_schema;
DROP SCHEMA my_schema CASCADE;
ALTER SCHEMA my_schema RENAME TO renamed_schema;
ALTER SCHEMA renamed_schema OWNER TO new_owner;
```

</details>

<a id="functions-and-procedures"></a>
<details>
<summary><strong>Functions and Procedures</strong></summary>

### Aggregate Functions

```sql
SELECT MAX(price) FROM Product;
SELECT MIN(price) FROM Product;
SELECT SUM(price) FROM Product;
SELECT COUNT(*) FROM Product;
SELECT EXTRACT(YEAR FROM CreatedDate) FROM Product;
SELECT REPLACE(Name, 'Old', 'New') FROM Product;
```

### Variables and Blocks

```sql
DO $$
DECLARE
    first_number INTEGER := 10;
    second_number INTEGER := 20;
    total INTEGER;
BEGIN
    total := first_number + second_number;
    RAISE NOTICE 'Total: %', total;
EXCEPTION
    WHEN OTHERS THEN
        RAISE NOTICE 'An error occurred';
END;
$$;
```

### Stored Procedures

```sql
CREATE PROCEDURE update_product_name(product_id INTEGER, new_name VARCHAR)
LANGUAGE SQL
AS $$
    UPDATE ProductCategory
    SET Name = new_name
    WHERE ProductCategoryID = product_id;
$$;

CALL update_product_name(1, 'Updated Name');
```

### Function Overloading and Custom Functions

```sql
CREATE FUNCTION add_values(a INTEGER, b INTEGER)
RETURNS INTEGER
LANGUAGE SQL
AS $$
    SELECT a + b;
$$;

SELECT add_values(10, 20);
DROP FUNCTION add_values(INTEGER, INTEGER);
```

</details>

<a id="triggers"></a>
<details>
<summary><strong>Triggers</strong></summary>

```sql
CREATE TABLE audit_log (
    id SERIAL PRIMARY KEY,
    message TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE FUNCTION log_insert()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO audit_log (message)
    VALUES ('A row was inserted');
    RETURN NEW;
END;
$$;

CREATE TRIGGER insert_trigger
AFTER INSERT ON ProductCategory
FOR EACH ROW
EXECUTE FUNCTION log_insert();

ALTER TABLE ProductCategory DISABLE TRIGGER insert_trigger;
ALTER TABLE ProductCategory ENABLE TRIGGER insert_trigger;
DROP TRIGGER insert_trigger ON ProductCategory;
```

</details>

<a id="indexes"></a>
<details>
<summary><strong>Indexes</strong></summary>

```sql
CREATE INDEX idx_product_name
ON ProductCategory (Name);

CREATE INDEX idx_product_category
ON ProductCategory (ProductCategoryID, Name);

CREATE UNIQUE INDEX uq_product_name
ON ProductCategory (Name);

CREATE UNIQUE INDEX uq_product_category
ON ProductCategory (ProductCategoryID, Name);
```

### List Indexes

```sql
SELECT
    schemaname,
    tablename,
    indexname,
    indexdef
FROM pg_indexes;

SELECT
    indexname,
    indexdef
FROM pg_indexes
WHERE tablename = 'customer';

SELECT
    indexname,
    indexdef
FROM pg_indexes
WHERE tablename = 'film';
```

</details>
