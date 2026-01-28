Database Schema Design Fundamentals
1. What is Schema Design and a Database Schema?
Database Schema Design is the methodical process of creating a blueprint or structure for a relational database. It involves identifying the entities (e.g., Users, Products), their properties (attributes), and the relationships between them. 
A Database Schema represents the logical configuration of the entire database. It defines how data is organized, including tables, columns (fields), data types, constraints, and how different data elements relate to each other. It is, in essence, the skeleton of the database, distinguishing between data structure (schema) and the actual data (instances). 
2. Why Schema Design is Required Before Backend Code
Designing the schema before writing backend code is crucial for several reasons:
Structured Foundation: It provides a stable, organized blueprint for developers to build upon, ensuring they understand how data is stored.
Minimizes Major Rework: Changing the structure of a database after data is already populated is costly and difficult. Designing first saves time and avoids "messy, unmaintainable" code.
Relationship Mapping: It allows for planning how tables relate to one another (e.g., one-to-many), which is essential for writing accurate SQL queries in the backend. 
3. Impact of Poor Schema Design
Data Inconsistency: Poor design often leads to data duplication (redundancy). If a customer's address is stored in three different tables and changes, a poor design might update only one, resulting in conflicting data.
Maintenance Issues: A disorganized, un-normalized, or poorly named schema makes the database hard to manage and troubleshoot, which increases the burden on developers.
Poor Scalability: A bad design fails to handle growth. As data volume increases, a poorly designed schema can lead to slow queries, high server costs, and potential system failure (e.g., 2012 Knight Capital case). 
4. Validations in Schema Design
Databases enforce constraints (rules) to ensure data integrity and accuracy. These are essential for preventing bad data from entering the system. 
NOT NULL: Ensures a column cannot have a NULL (empty) value, making the data mandatory. Example: Email VARCHAR(255) NOT NULL.
UNIQUE: Guarantees all values in a column are distinct, preventing duplication. Example: Username VARCHAR(50) UNIQUE.
PRIMARY KEY: Uniquely identifies each row in a table. It is a combination of NOT NULL and UNIQUE. Example: UserID INT PRIMARY KEY.
DEFAULT: Automatically assigns a default value to a column if no value is provided during an insert operation. Example: Status VARCHAR(20) DEFAULT 'Active'. 
5. Difference Between a Database Schema and a Database Table
Database Schema (Blueprint): The overall structure, rules, and relationships of the entire database.
Database Table (Object): A single component within the schema, structured in rows (records) and columns (attributes) to hold data for a specific entity.
Analogy: The schema is the floor plan of a house; a table is one specific room (e.g., the kitchen) in that house. 
6. Why a Table Should Represent Only One Entity
A table should adhere to the principle of single responsibility (often managed by normalization). 
Avoiding Anomalies: If a table mixes entities (e.g., storing both Employee and Department details), deleting an employee might accidentally delete the entire department.
Clarity and Organization: It makes the database easier to understand, maintain, and query. 
7. Why Redundant or Derived Data Should Be Avoided
Redundant Data: Storing the same information in multiple places wastes space and leads to inconsistencies when updating.
Derived Data: Storing calculated data (e.g., TotalAmount which is Quantity * Price) is dangerous. If the Price is updated, the TotalAmount might not be updated, creating an error. Instead, this should be calculated in real-time or via a view. 
8. Importance of Choosing Correct Data Types
Selecting appropriate data types (e.g., INT vs. VARCHAR vs. DATE) is crucial for:
Storage Efficiency: Using TINYINT instead of BIGINT for a small range of numbers saves disk space.
Data Integrity: A DATE type prevents users from entering "banana" into a birthday column.
Performance: Numerical types allow for faster indexing and retrieval than string types. 
