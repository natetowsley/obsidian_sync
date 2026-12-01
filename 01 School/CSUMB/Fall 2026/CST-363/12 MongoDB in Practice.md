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
# Why do Document Databases Exist?
- Many applications store **nested, semi-structured, or evolving data**
- Forcing that data into many normalized tables can feel unnatural
- Document databases make it easier to store related data together
- This week focuses on **data modeling and querying in MongoDB**
- This is different from our last lecture, which focused on **distributed database architecture**

# Where the Relational Model can Feel Awkward
- **Rigid row structure**
	- Every row in a table follows the same column layout
- **Nested data must be decomposed**
	- Objects and arrays are usually split into separate tables
- **Schema changes can slow iteration**
	- Especially when data shape changes frequently

# JSON: A Common Format for Structured Data
- **JSON** stands for **JavaScript Object Notation
- It stores data as **key-value pairs**
- JSON can represent:
	- simple values
	- nested objects
	- arrays
- Example
```json
{
	"name": "Alice",
	"age": 10,
	"address": {
		"city": "Monterey"
	},
	"hobbies": ["reading", "gaming"]
}
```

# PostgreSQL JSONB: JSON Inside a Relational Database
- Sometimes data does not fit neatly into fixed columns
- PostgreSQL supports **JSONB**, a binary form of JSON
- A table row can still have normal relational columns
- But one column can store more flexible JSON-style data
## Example Idea
- A `products` table might store:
	- `id`, `name`, `price` as normal columns
	- `attributes` as a `JSONB` column

# Tables vs JSONB vs MongoDB
- PostgreSQL rows vs PostgreSQL `JSONB` vs MongoDB documents
- **PostgreSQL tables**
	- Best when data is strongly structured an relational
	- Uses rows, columns, keys, and joins
- **PostgreSQL JSONB**
	- Hybrid option inside a relational database
	- Useful when most data is relational, but some fields are flexible
- **MongoDB documents**
	- The document is the primary data model
	- Well suited when application data is naturally nested or document-shaped

# Key Question
- Why not just use PostgreSQL JSONB?
	- Use **JSONB** when you still want SQL, joins, and relational structure
	- Use **MongoDB** when the whole model is naturally document-oriented

# Document Model Basics
- In MongoDB, the basic unit of data is a **document**
- Documents can contain **nested documents**
- Documents can also contain **arrays**
- This makes it natural to represent application data in one record
- **Key Idea**
	- A MongoDB document can represent a whole object, not just that one flat row
## Example MongoDB Document
```mongodb
{
	 _id: ObjectId("644c7f2a9c0a4f1234567890"),
	 name: "Kipling Peregrine",
	 email: "kp@example.com",
	 address: {
		 street: "123 Main St",
		 city: "Anytown"
 },
	 hobbies: ["reading", "gaming"],
	 profile: {
	 membership: "gold",
		 preferences: {
		 newsletter: true
		}
	}
}
```
- `name` and `email` are simple fields
- `address` and `profile` are nested documents
- `hobbies` is an array
- `_id` uniquely identifies the document

# Databases and Collections
## Database
- A **database** is a container for collections
	- Examples:
		- `school`
		- `store`
		- `library`
## Collection
- A **collection** is a group of related documents
	- Examples:
		- `students`
		- `orders`
		- `books`
- Collections are similar to tables, but use a more **flexible schema**
- A simple hierarchy is: `database -> collection -> document`

# BSON: How MongoDB Stores Documents
- MongoDB documents look similar to **JSON**
- Internally, MongoDB stores them as **BSON** (`Binary JSON`)
- BSON supports JSON-style objects and arrays
- BSON also supports extra data types such as:
	- `ObjectId`
	- `Date`
	- `Decimal128`
	- binary data
## Why This Matters
- MongoDB documents are flexible like JSON, but BSON gives MongoDB richer database types

# `_id` and `ObjectId`

---
# References
1. 