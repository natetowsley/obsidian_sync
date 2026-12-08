---
📕 Courses:
  - "!!Intro to Databases"
tags:
  - ComputerScience
  - ComputerScience/Databases
Date Created:
---
```table-of-contents
```
---
# What is an ORM?
- An **Object-Relational Mapper(ORM)** is software that maps application objects to relational database structures
	- Class -> table
	- Object instance -> row
	- Object attributes -> columns
	- Object references/collections -> relationship (foreign keys / join tables)
![[Pasted image 20261208120134.png]]

# Two Worlds That Do Not Match Perfectly
- Application code:
	- In-memory, fast, short-lived
	- Structured as objects, classes, methods
- Corporate data:
	- Persistent, long-lived
	- Stored in relational databases (RDBMS)
- These worlds "do not speak the same language" out of the box

# The Object-Oriented View (in Code)
- We model the domain with:
	- Classes and inheritance
	- Methods and behaviors
	- Object references and collections
- We think in terms of:
	- `Customer` has many `Orders`
	- `Order` has many `LineItems`
	- `Product` is a superclass of `Book`, `Movie`, etc

# The Relational View (in the Database)
- We store data using:
	- Tables (relations)
	- Rows (tuples)
	- Columns (attributes)
- Relationships via:
	- Primary keys and foreign keys
	- Join tables (for many-to-many)
- Querying via SQL:
	- Set-based, declarative operations (`SELECT`, `JOIN`, `GROUP BY`, ...)

# The Object-Relational Mismatch
- Objects:
	- Identify via object references
	- Rich graphs, cycles, inheritance
- Relations:
	- Identity via primary keys
	- Flat rows, joins for relationships
- Result:
	- "Impedance mismatch" between:
	- How we write code
	- How we store and query data

# What an ORM Actually Does
- Maps between objects and relational data
	- Class to table
	- Object Instance to row
	- Field/property to column
	- Object reference to Foreign key / join table
- Responsibilities:
	- Generate SQL for CRUD operations
	- Manage identity and caching (first-level cache)
	- Handle transactions (often integrated with app framework)
- Net effect:
	- Gives the *illusion* of working with an object database over an RDBMS

# Why Not Just Use an Object Database?
- Pure Object Databases (OODBMS) did not become mainstream:
	- Weak standardization (limited interoperability)
	- Poor fit for analytics and reporting
	- Harder to do ad-hoc, set-based queries over large datasets
- Relational model won for business stats
	- Strong vendor support (IBM, Oracle, Microsoft, PostgreSQL ecosystem)
	- SQL as a common, portable query language
	- Mature tooling for Business Intelligence (BI), reporting, analytics

# Schema Design Still Matters
- ORMs do not eliminate the need for good schema design:
	- A messy schema: complicated, fragile mappings
	- A clean schema: simpler, more predictable ORM usage
- Normalization:
	- Reduce redundancy and update anomalies
	- Typically target Third Normal Form (3NF) for core transactional data
- Ex:
	- Instead of one big `ordered_books` table with repeated customer/book data:
		- `customers`
		- `books`
		- `orders`
		- `order_items`

# ORMs: Benefits and Trade Offs (High Level)
- Benefits:
	- Faster development for common CRUD
	- Less boilerplate SQL in application code
	- Can support domain-driven design (DDD) through mapped domain objects
- Trade Offs:
	- Generated SQL can be non-obvoius and sometimes inefficient
	- Complex queries may benefit from SQLAlchemy Core or explicit SQL
	- Easy to forget the cost of queries and N+1 problems
- Important mindset:
	- ORM is a tool, not magic
	- You still need to understand the relational model and SQL
---
# References
1. 