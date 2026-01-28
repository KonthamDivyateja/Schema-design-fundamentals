# Schema-design-fundamentals
1. What schema design is and what a database schema represents

Schema design is the process of planning and defining the structure of a relational database before it is implemented. It describes how data is organized, how tables relate to each other, and what rules the data must follow.
A database schema represents the blueprint of the database. It includes:
Tables
Columns and their data types
Primary keys and foreign keys

2. Why schema design is required before writing backend code

Schema design should be done before backend development because the backend logic depends on how data is stored.

Reasons:
Backend APIs read and write data based on table structure
A clear schema avoids frequent database changes later
Helps developers understand data flow early

3. Impact of poor schema design on data consistency, maintenance, and scalability

Poor schema design can cause serious problems:
Data consistency: Duplicate or conflicting data may exist
Maintenance issues: Small changes require updates in many places
Scalability problems: Queries become slow as data grows

4. Validations in schema design and why databases enforce them

Validations are rules applied to table columns to ensure correct data is stored.

Common validations:
NOT NULL: Ensures a column cannot have empty values
UNIQUE: Prevents duplicate values
PRIMARY KEY: Uniquely identifies each record
DEFAULT: Assigns a default value if none is provided

5. Difference between a database schema and a database table

Database Schema	                  Database Table

Logical structure of the database	Stores actual data
Defines tables and relationships	Contains rows and columns
Blueprint of the database	        Implementation of the schema

6. Why a table should represent only one entity

Each table should represent a single real‑world entity to keep data organized.

Benefits:
Reduces data redundancy
Improves clarity and readability
Makes updates easier

7. Why redundant or derived data should be avoided

Redundant data is repeated data, and derived data can be calculated from existing data.

Problems caused by redundancy:
Inconsistent values
Extra storage usage
Difficult updates

8. Importance of choosing correct data types

Choosing correct data types is critical for:
Data accuracy
Storage efficiency
Query performance



