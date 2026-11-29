# PostgreSQL

[PostgreSQL](#postgresql)

<details open>
<summary>PostgreSQL Overview</summary>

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
<summary>Database and Data Types</summary>

### PostgresSQL - Database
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

### PostgresSQL Alter Database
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

### PostgreSQL Data Types
1. Numeric Type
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
| bigserial| Auto-incrementing large integer |

2. Monetary Type
| Name | Description |
|------|-------------|
| money| Fixed-point type used for storing currency values. |

3. Character Types
| Name| Description |
|-----|-------------|
| char(n) | Fixed-length character type. |
| varchar(n) | Variable-length character type with a maximum length of n. |
| text| Variable-length character type with no specific length limit. |

4. Binary Types
| Name | Description |
|------|-------------|
| bytea | Stores binary data as a byte array. |

5. Date/Time Types
| Name | Description |
|------|-------------|
| date | Stores calendar dates. |
| time | Stores time of day. |
| timestamp | Stores date and time without time zone. |
| timestamptz | Stores date and time with time zone. |
| interval | Represents a span of time. |

6. Boolean Types
| Name | Description |
|------|-------------|
| boolean | Stores true, false or NULL values. |

7. Enumerated Types
| Name | Description |
|------|-------------|
| enum | User-defined type with a fixed set of values. |

8. Geometric Types
| Name | Description |
|------|-------------|
| point| Represents a point in 2D space. |
| line | Represents an infinite line. |
| lseg | Represents a line segment. |
| box | Represents a rectangular box. |
| path | Represents an open or closed path. |
| polygon | Represents a polygon. |

9. Other Data Types
| Name | Description |
|------|-------------|
| UUID | Stores 128-bit universally unique identifiers. |
| JSON | Stores JSON data as text. |
| JSONB | Stores JSON data in binary-optimized format. |
| INET | Stores IPv4 or IPv6 addresses. |
| CIDR | Stores network blocks. |
| MACADDR | Stores MAC addresses. |

</details>
