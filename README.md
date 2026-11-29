# PostgreSQL

## Table of Contents

- [PostgreSQL Overview](#postgresql-overview)
- [Database](#postgresql---database)
- [Alter Database](#postgresql-alter-database)
- [Data Types](#postgresql-data-types)
- [SELECT](#postgresql---select)
- [ORDER BY](#postgresql---order-by-clause)
- [WHERE](#postgresql---where-clause)
- [FETCH](#postgresql---fetch-clause)
- [IN Operator](#postgresql---in-operator)
- [HAVING](#postgresql---having-clause)
- [GROUP BY](#postgresql---group-by-clause)
- [LIKE](#postgresql---like-operator)
- [BETWEEN](#postgresql---between-operator)
- [CREATE TABLE](#postgresql---create-table)
- [SELECT INTO](#postgresql---select-into)
- [ALTER TABLE](#postgresql---alter-table)
- [INSERT](#postgresql---insert)
- [UPDATE](#postgresql---update-statement)
- [DELETE](#postgresql---delete-statement)
- [Upsert](#postgresql---upsert-statement)
- [Transactions](#postgresql---transactions)
- [COMMIT](#postgresql-commit-command)
- [Primary Key](#postgresql---primary-key)
- [Foreign Key](#postgresql---foreign-key)
- [CHECK Constraint](#postgresql---check-constraint)
- [UNIQUE Constraint](#postgresql---unique-constraint)
- [NOT NULL Constraint](#postgresql---not-null-constraint)
- [JOINS](#joins)
- [Functions](#functions)
- [Triggers and Stored Procedures](#store-procedures)
- [Indexes](#create-index)
- [Unique Index](#unique-index)

<details open>
<summary><h2 id="postgresql-overview">PostgreSQL Overview</h2></summary>

Postgresql is an open-source relational database management system (RDBMS) that stores and manages data in structured tables using SQL.

Designed to manage structured data with high reliability and cosistency.
Supports advanced SQL features, transactions, indexes, and stored procedures.
Handles relational, JSON, array, and custom data types efficiently.
Used by banking, e-commerce, healthcare, and enterprise applications to manage large volumes of data securely.

##### Data Types of PostgreSQL
| Category | Data Types | Description |
|----------|------------|-------------|
| Numeric Types | Integer, BIG INT, DECIMAL | Store numeric values |
| Character Types |	VARCHAR, TEXT |	Store text and strings |
| Date and Time Types |	DATE, TIMESTAMP | Store date and time values |
| Boolean Type | Boolean | Store TRUE, FALSE or NULL |
| JSON Types | JSON, JSONB | Store JSON documents |

### Working PostgreSQL
- Stores data in tables using a row-based structure.
- Uses a relational model to manage and organize data.
- Records transactions in write-ahead logs (WAL) for durability and recovery.
- Employs Multi-Version concurrency control (MVCC) to handle concurrent transactions.
- Ensures data cosistency, reliability and high performance.

### Why choose PostgreSQL over other SQL Databases.
- Open source and Free: PostgreSQL is completely free to use and has a strong developer community.
- Advanced SQL Support: Supports complex queries, joins, subqueries, views stored procedures and triggers.
- Acid Compliance: Ensure reliable and secure transactions with data integrity.
- JSON Support: Can store and query JSON data efficiently, making it suitable for odern applications.
- Extensible: User can create custom functions, data types and extensions.
- High Performance: Optimized for handling large datasets and complex workloads.
- Multi-Language Support: Works with popular programming languages such as Python, Java, C/C++, C#, Node.js, Go, Ruby, Perl and Tcl.

### Applications
- Enterprise Application: Used in large business system requiring realiability.
- Data Analytics and Warehousing: Stores and processes large volumes of data for analysis.
- Financial Systems: Supports Banking and Financial applications with strong transaction management.
- Geographic Information Systems (GIS): Handles spatial and location-based data using PostGIS.
- Web Applications: Powers dynamic websites and web services.

</details>

<details>
<summary><h2>PostgresSQL - Database</h2></summary>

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
<summary><h2>PostgresSQL Alter Database</h2></summary>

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
