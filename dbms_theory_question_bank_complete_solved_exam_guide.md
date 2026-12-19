# DBMS Theory Question Bank — Complete Line-by-Line Exam Solutions

*(Formatted for exam writing: each **3-Mark** answer fills approximately **1 exam page** and each **6-Mark** answer fills approximately **2 exam pages**.)*

## Section B: 3-Mark Questions (1 Exam Page Each)

### Q1. Define entity, attribute and relationship in the ER model.

* **Entity:** A real-world object, person, place, or concept with an independent existence that can be uniquely identified.
* **Entity Representation:** Shown as a **rectangle** in an ER diagram (e.g., `Student`, `Department`, `Doctor`).
* **Entity Set:** A collection of similar entities sharing the same attributes (e.g., all students in a university).
* **Attribute:** A property or characteristic that describes an entity or relationship.
* **Attribute Representation:** Shown as an **oval (ellipse)** connected to its entity (e.g., `roll_no`, `name`, `age`).
* **Attribute Types:** Includes simple, composite, multivalued (double oval), derived (dashed oval), and key (underlined) attributes.
* **Relationship:** A meaningful logical association between two or more entities.
* **Relationship Representation:** Shown as a **diamond** connecting the participating entities (e.g., `Student` **enrolls in** `Course`).
* **Example:** In a university DB, `Student` and `Course` are entities, `name` and `credits` are attributes, and `Enrolls_In` is the relationship.

---

### Q2. Differentiate between a strong entity and a weak entity.

* A **strong entity** exists independently, whereas a **weak entity** depends on an owner (strong) entity for its existence.
* A strong entity has its own **primary key**, while a weak entity only has a **partial key (discriminator)**.
* To uniquely identify a weak entity, its partial key is combined with the **primary key of its owner entity**.
* A weak entity always has **total participation** (double line) in its identifying relationship.

| Feature | Strong Entity | Weak Entity |
| :--- | :--- | :--- |
| **Existence** | Independent of any other entity. | Dependent on a strong (owner) entity. |
| **Key** | Has its own unique Primary Key. | Has a Partial Key (dashed underline). |
| **ER Symbol** | Single rectangle. | Double rectangle. |
| **Relationship Symbol** | Single diamond. | Double diamond (identifying relationship). |
| **Example** | `Employee`, `Book`, `Account`. | `Dependent`, `BookCopy`, `LoanPayment`. |

---

### Q3. Differentiate between DELETE, TRUNCATE and DROP.

* `DELETE`, `TRUNCATE`, and `DROP` are SQL commands used to remove data or entire database objects, but they differ in scope, speed, and recoverability.
* **`DELETE`** removes specific rows based on a `WHERE` condition (or all rows if omitted) and fires delete triggers.
* **`TRUNCATE`** removes all rows from a table at once while keeping the table schema intact and resetting identity/auto-increment counters.
* **`DROP`** permanently deletes both the table's data and its entire structure (columns, constraints, indexes) from the database.

| Feature | `DELETE` | `TRUNCATE` | `DROP` |
| :--- | :--- | :--- | :--- |
| **Category** | DML (Data Manipulation Language) | DDL (Data Definition Language) | DDL (Data Definition Language) |
| **WHERE Clause** | Supported | Not supported | Not supported |
| **Table Structure** | Remains intact | Remains intact | Completely removed |
| **Performance** | Slower (row-by-row logging) | Fast (deallocates data pages) | Very fast |
| **Rollback** | Can be rolled back | Rollback supported in PostgreSQL (not in many DBMS) | Removes object from catalog |

---

### Q4. Differentiate between the WHERE and HAVING clauses.

* Both `WHERE` and `HAVING` are used to filter records in SQL, but they operate at different stages of query execution.
* **`WHERE`** filters **individual rows** from the base table *before* any grouping (`GROUP BY`) or aggregation takes place.
* **`HAVING`** filters **grouped records** *after* `GROUP BY` and aggregate functions (`COUNT`, `SUM`, `AVG`, `MAX`, `MIN`) have been computed.
* Because `WHERE` runs before grouping, it reduces the number of rows processed and improves query performance.

| Feature | `WHERE` Clause | `HAVING` Clause |
| :--- | :--- | :--- |
| **Execution Order** | Applied **before** `GROUP BY`. | Applied **after** `GROUP BY`. |
| **Operates On** | Individual table rows. | Groups of rows. |
| **Aggregate Functions** | Cannot contain aggregate functions. | Can contain aggregate functions. |
| **SQL Commands** | Used in `SELECT`, `UPDATE`, `DELETE`. | Used only in `SELECT`. |
| **Example** | `WHERE salary > 30000` | `HAVING COUNT(*) > 5` |

---

### Q5. Differentiate between INNER JOIN and LEFT JOIN.

* SQL Joins combine rows from two or more tables based on a related column (usually a foreign key matching a primary key).
* **`INNER JOIN`** returns only the rows where the join condition matches in **both** tables.
* **`LEFT JOIN` (Left Outer Join)** returns **all** rows from the left table, along with matching rows from the right table.
* When a left-table row has no match in the right table, `LEFT JOIN` fills the right-table columns with **`NULL`**.

| Feature | `INNER JOIN` | `LEFT JOIN` |
| :--- | :--- | :--- |
| **Output Rows** | Only matching rows from both tables. | All rows from left table + matching rows from right table. |
| **Unmatched Left Rows** | Discarded. | Included with `NULL` for right-table columns. |
| **Result Size** | Smaller or equal to `LEFT JOIN`. | Always $\ge$ number of rows in the left table. |
| **Use Case** | List employees who belong to a department. | List all departments, including empty ones. |

---

### Q6. What is normalization? Why is it needed?

* **Definition:** Normalization is the systematic process of structuring a relational database into multiple well-designed tables using functional dependencies to minimize **data redundancy** and ensure **data integrity**.
* It follows a progressive series of rules called **Normal Forms** (1NF, 2NF, 3NF, BCNF).
* **Why Normalization Is Needed:**
* **1. Eliminates Data Redundancy:** Prevents storing the same information repeatedly across multiple rows, saving disk space.
* **2. Prevents Insertion Anomalies:** Allows inserting new data (e.g., a new department) without needing unrelated data (e.g., an employee).
* **3. Prevents Update Anomalies:** Changing a fact (e.g., a department name) only requires updating one row instead of many, avoiding inconsistent records.
* **4. Prevents Deletion Anomalies:** Deleting a record (e.g., the last employee in a department) does not accidentally erase unrelated department details.
* **5. Improves Data Consistency:** Each real-world fact is stored in a single authoritative location.

---

### Q7. Define 2NF and 3NF.

* **Second Normal Form (2NF):**
* A relation is in **2NF** if and only if:
  1. It is already in **First Normal Form (1NF)** (all attributes contain atomic values).
  2. It contains **no partial dependencies**—every non-prime attribute must be **fully functionally dependent** on the *entire* candidate key.
* Any table with a single-attribute primary key that is in 1NF is automatically in 2NF.
* *Example Violation:* In `(student_id, course_id, student_name)`, $\text{student\_id} \rightarrow \text{student\_name}$ is a partial dependency.
* **Third Normal Form (3NF):**
* A relation is in **3NF** if and only if:
  1. It is already in **2NF**.
  2. It contains **no transitive dependencies**—no non-prime attribute depends on another non-prime attribute.
* Formally, for every non-trivial FD $X \rightarrow Y$, either $X$ is a **super key** or $Y$ is a **prime attribute**.
* *Example Violation:* In `(emp_id, dept_id, dept_name)`, $\text{emp\_id} \rightarrow \text{dept\_id} \rightarrow \text{dept\_name}$ is a transitive dependency.

---

### Q8. What is a functional dependency? Give an example.

* **Definition:** A **Functional Dependency (FD)** is a constraint between two sets of attributes $X$ and $Y$ in a relation $R$, written as $X \rightarrow Y$ (read as "$X$ functionally determines $Y$").
* It states that if any two tuples $t_1$ and $t_2$ in $R$ agree on attribute(s) $X$ ($t_1[X] = t_2[X]$), they **must** also agree on attribute(s) $Y$ ($t_1[Y] = t_2[Y]$).
* Here, $X$ is called the **determinant** and $Y$ is called the **dependent**.
* **Trivial vs. Non-Trivial FD:** $X \rightarrow Y$ is trivial if $Y \subseteq X$ (e.g., $AB \rightarrow A$); otherwise it is non-trivial.
* **Role in DBMS:** FDs are used to identify candidate keys and guide normalization (2NF, 3NF, BCNF).
* **Example:** Consider `Student(roll_no, name, email, dept_name)`:
* $\text{roll\_no} \rightarrow \text{name}$ holds because each roll number belongs to exactly one student.
* $\text{roll\_no} \rightarrow \text{email}$ holds because each roll number has one registered email.
* $\text{dept\_name} \not\rightarrow \text{name}$ does **not** hold because multiple students with different names share the same department.

---

### Q9. Define the ACID properties.

* **ACID** stands for **Atomicity, Consistency, Isolation, and Durability**—the four properties that guarantee reliable execution of database transactions.
* **1. Atomicity ("All or Nothing"):** A transaction is treated as a single indivisible unit; either *all* its operations complete and commit, or *none* of them take effect (rolled back on failure).
* **2. Consistency:** A transaction must transition the database from one valid state to another, preserving all integrity constraints, keys, and business rules.
* **3. Isolation:** Concurrent transactions execute independently without seeing each other's intermediate, uncommitted changes, as if executed serially.
* **4. Durability:** Once a transaction is committed (`COMMIT`), its changes are permanently written to non-volatile storage (disk/WAL) and survive power outages or system crashes.
* **Example:** In a bank transfer of ₹500 from A to B, Atomicity prevents money from leaving A without reaching B, Consistency keeps total money unchanged, Isolation hides half-done balances, and Durability keeps the transfer permanent after commit.

---

### Q10. What is an index? Differentiate between clustered and non-clustered indexes.

* **Index:** A separate auxiliary data structure (typically a B-tree) created on one or more table columns to locate rows quickly without scanning the entire table.
* It works like the index at the back of a textbook, mapping key values directly to physical disk locations (row pointers).

| Feature | Clustered Index | Non-Clustered Index |
| :--- | :--- | :--- |
| **Physical Storage** | Physically sorts and stores the actual **table data rows** in index order. | Stored separately from table data; contains key values and **pointers** to rows. |
| **Number per Table** | Maximum **one** clustered index per table. | **Multiple** non-clustered indexes allowed per table. |
| **Lookup Speed** | Very fast for range queries (no extra pointer jump). | Slightly slower (requires following pointer to heap/table). |
| **Extra Disk Space** | Minimal extra space (leaf nodes *are* the data). | Requires additional disk space for the separate index structure. |
| **Example** | Primary key index in InnoDB (MySQL). | Secondary index on `email` or `salary`. |

---

### Q11. State two disadvantages of creating too many indexes.

* While indexes significantly speed up `SELECT` queries, over-indexing degrades overall database performance.
* **1. Slower Write Operations (`INSERT`, `UPDATE`, `DELETE`):**
* Every time a row is inserted, deleted, or has an indexed column updated, the DBMS must update **every index** on that table.
* Maintaining multiple B-trees adds heavy CPU processing and random disk I/O overhead to write-heavy workloads.
* **2. Increased Disk Storage and Memory Consumption:**
* Each index is stored as a separate data structure on disk, sometimes consuming more storage than the table itself.
* Indexes also compete for space in the database's RAM buffer pool, pushing hot table data out of memory and hurting cache hit ratios.
* **3. Slower Query Planning (Bonus Point):** Having too many redundant indexes forces the query optimizer to spend extra time evaluating more candidate execution plans.

---

### Q12. Explain COMMIT, ROLLBACK and SAVEPOINT.

* `COMMIT`, `ROLLBACK`, and `SAVEPOINT` are **TCL (Transaction Control Language)** commands used to manage transaction boundaries and ensure data consistency.
* **1. `COMMIT`:**
* Permanently saves all changes made by the current transaction to the database.
* Once committed, changes become visible to other transactions and cannot be undone by `ROLLBACK`.
* *Syntax:* `COMMIT;`
* **2. `ROLLBACK`:**
* Undoes all uncommitted changes made since the start of the transaction (or back to a specified savepoint).
* Restores the database to its last consistent state after an error or cancellation.
* *Syntax:* `ROLLBACK;`
* **3. `SAVEPOINT`:**
* Creates a named intermediate checkpoint inside a long transaction.
* Allows partial undo using `ROLLBACK TO savepoint_name;` without discarding earlier valid work in the same transaction.
* *Example:* `SAVEPOINT sp1;` followed later by `ROLLBACK TO sp1;`.

---

### Q13. What is a transaction? Name its states.

* **Transaction:** A logical unit of work consisting of one or more database operations (reads and writes) that must be executed as a single, indivisible (atomic) unit.
* *Example:* Transferring ₹1,000 from Account A to Account B consists of deducting from A and adding to B inside one transaction.
* **Six States of a Transaction:**
* **1. Active:** Initial state while the transaction is actively executing read/write instructions.
* **2. Partially Committed:** Reached immediately after the final statement executes, before changes are flushed permanently to disk.
* **3. Committed:** Changes are successfully and permanently written to non-volatile storage.
* **4. Failed:** Reached if a hardware crash, constraint violation, or logical error halts normal execution.
* **5. Aborted:** All partial changes have been rolled back, restoring the database to its pre-transaction state.
* **6. Terminated:** Final state once the transaction leaves the system (after either Committed or Aborted).

---

### Q14. What is database clustering?

* **Definition:** Database clustering is the architecture of connecting **two or more database servers (nodes)** over a network so that they work together as a **single logical database system**.
* Data is synchronized across nodes using **replication** (synchronous or asynchronous) or shared storage.
* **Key Objectives of Database Clustering:**
* **1. High Availability (HA):** Eliminates single points of failure; if one node crashes, another node automatically takes over (**failover**) with minimal downtime.
* **2. Load Balancing:** Distributes incoming client queries (especially read `SELECT` traffic) across multiple nodes to prevent bottlenecks.
* **3. Scalability:** Allows handling higher concurrent user traffic by adding more nodes to the cluster.
* **4. Fault Tolerance & Maintenance:** Enables rolling software upgrades and backups on one node while other nodes keep serving live traffic.

---

### Q15. Differentiate between partitioning and sharding.

* Both partitioning and sharding divide large datasets into smaller, manageable subsets to improve performance, but they differ in physical deployment.
* **Partitioning** splits a large table into smaller sub-tables (partitions) within a **single database instance/server**.
* **Sharding** is horizontal partitioning distributed across **multiple independent database servers (shards)**, each with its own CPU, RAM, and disk.

| Feature | Partitioning | Sharding |
| :--- | :--- | :--- |
| **Server Scope** | Single database server. | Multiple independent servers (distributed). |
| **Primary Goal** | Faster queries (partition pruning) and easier maintenance. | Horizontal scaling beyond one server's hardware limits. |
| **SQL Joins** | Standard local joins work normally. | Cross-shard joins are slow and complex. |
| **Transactions** | Standard single-node ACID transactions. | Requires distributed transactions (2PC / Sagas). |
| **Operational Complexity** | Low (built-in declarative SQL). | High (routing layer, rebalancing, shard key design). |

---

### Q16. What is a shard key? Why is its choice important?

* **Shard Key:** A specific column (or combination of columns)—such as `user_id`, `customer_id`, or `region`—used by a sharded database to decide **which shard (server)** stores each row.
* Every insert and query uses the shard key to route traffic to the right node.
* **Why Its Choice Is Critical:**
* **1. Prevents Hotspots (Data Skew):** A poor key (e.g., `country` when 85% of users live in India) overloads one shard while other shards sit nearly empty.
* **2. Avoids Scatter-Gather Queries:** If queries filter by the shard key, the router hits **one** shard; otherwise, it must broadcast the query to **every** shard, killing performance.
* **3. Hard to Change Later:** Changing a shard key on a live multi-terabyte database requires migrating and reshuffling almost all existing data.
* **4. Needs High Cardinality:** A good shard key has many distinct values (like `user_id`) and evenly distributed access patterns.

---

### Q17. Name the types of partitioning (range, list, hash) with one line each.

* Declarative horizontal partitioning in DBMS (like PostgreSQL) supports three primary strategies to assign rows to partitions:
* **1. Range Partitioning:** Divides rows into partitions based on continuous intervals of a partition key, such as dates (`order_date` by year/month) or numeric ranges (`price`).
* **2. List Partitioning:** Assigns rows to specific partitions based on explicit, discrete lists of matching values, such as `region IN ('North', 'South')` or `country IN ('IN', 'US')`.
* **3. Hash Partitioning:** Applies a hash function (modulus) to the partition key (e.g., `user_id`) to distribute rows uniformly across a fixed number of partitions when no natural range or list exists.
* **Summary Benefit:** All three enable **partition pruning**, allowing the query planner to skip irrelevant partitions during scans.

---

### Q18. What is PostgreSQL? Name two of its key features.

* **PostgreSQL:** A powerful, enterprise-grade, open-source **Object-Relational Database Management System (ORDBMS)** with over 35 years of active development.
* It is renowned for strict adherence to SQL standards, data integrity, full ACID compliance, and high extensibility.
* **Two Key Features of PostgreSQL:**
* **1. MVCC (Multi-Version Concurrency Control):**
  * Maintains multiple versions of rows so concurrent readers never block writers and writers never block readers, delivering high concurrency and strict isolation.
* **2. Rich Advanced Data Types & Extensibility:**
  * Natively supports `JSONB` (indexable binary JSON), arrays, UUIDs, geometric types, and custom extensions like **PostGIS** (geospatial) and **pgvector** (AI embeddings).
* *(Other notable features: Declarative partitioning, Window Functions, CTEs, and diverse index types like GIN and BRIN.)*

---

### Q19. State the purpose of VACUUM in PostgreSQL.

* PostgreSQL uses **MVCC (Multi-Version Concurrency Control)**, meaning `UPDATE` and `DELETE` commands do not immediately overwrite or erase old rows.
* Instead, old row versions remain on disk as **dead tuples** until no active transaction can see them.
* **Main Purposes of `VACUUM`:**
* **1. Reclaims Reusable Space:** Scans tables for dead tuples and marks their disk space as available for future `INSERT` and `UPDATE` operations, preventing **table bloat**.
* **2. Prevents Transaction ID (XID) Wraparound:** Freezes old transaction IDs so PostgreSQL's 32-bit transaction counter does not wrap around and cause data loss.
* **3. Updates Visibility Map & Statistics:** Refreshes the visibility map (enabling fast **Index-Only Scans**) and, with `VACUUM ANALYZE`, updates planner statistics.
* **Note:** Standard `VACUUM` runs concurrently without locking reads/writes (handled automatically by **Autovacuum**), whereas `VACUUM FULL` rewrites the table to return space to the OS.

---

### Q20. Differentiate between JSON and JSONB in PostgreSQL.

* PostgreSQL supports two data types for storing semi-structured JSON documents: **`JSON`** (text-based) and **`JSONB`** (binary-decomposed).
* In almost all production applications, **`JSONB`** is recommended due to faster querying and indexing support.

| Feature | `JSON` | `JSONB` (JSON Binary) |
| :--- | :--- | :--- |
| **Internal Storage** | Exact copy of the raw input text string. | Parsed and stored in a decomposed binary format. |
| **Insert Speed** | Faster (no parsing overhead on write). | Slightly slower (parsed into binary on write). |
| **Query / Read Speed** | Slower (must re-parse text on every query). | Much faster (no reparsing needed). |
| **Indexing Support** | Does **not** support GIN indexing. | Full **GIN index** support (`@>`, `?`, `->`). |
| **Whitespace & Key Order** | Preserves exact whitespace, key order, and duplicate keys. | Strips whitespace, reorders keys, keeps only the last duplicate key. |

---

### Q21. Name four index types supported by PostgreSQL.

* PostgreSQL provides multiple specialized index types beyond the standard B-tree to optimize different query workloads:
* **1. B-Tree Index (Default):** Balanced tree structure ideal for equality (`=`), range queries (`<`, `>`, `BETWEEN`), prefix `LIKE 'abc%'`, and `ORDER BY` sorting.
* **2. Hash Index:** Uses a hash table optimized strictly for fast equality (`=`) comparisons on large values.
* **3. GIN (Generalized Inverted Index):** Designed for composite values containing multiple elements, such as `JSONB` documents, PostgreSQL arrays, and full-text search (`tsvector`).
* **4. BRIN (Block Range Index):** Extremely compact index storing only min/max summaries per block range; ideal for massive, naturally ordered tables like time-series sensor or log data.
* *(Other supported types include **GiST** for geospatial/PostGIS data and **SP-GiST** for partitioned trees.)*

---

### Q22. State the purpose of EXPLAIN ANALYZE in PostgreSQL.

* **`EXPLAIN`** displays the **estimated execution plan** chosen by the PostgreSQL query planner (scan types, join algorithms, estimated cost, and estimated rows) *without* running the query.
* **`EXPLAIN ANALYZE`** actually **executes the SQL query** and reports both the **estimated plan** and the **actual runtime metrics**.
* **Key Information Provided:**
* **1. Actual Execution Time:** Exact startup time and total time in milliseconds for every node in the plan.
* **2. Actual Row Counts & Loops:** Reveals whether planner estimates match reality (helping spot outdated statistics).
* **3. Scan & Join Verification:** Confirms whether the query uses an efficient **Index Scan** or falls back to a slow **Sequential Scan**.
* **Caution:** Because `EXPLAIN ANALYZE` executes the statement, wrap modifying queries (`UPDATE`/`DELETE`) in `BEGIN; EXPLAIN ANALYZE ...; ROLLBACK;`.

---

### Q23. Define microservices architecture.

* **Definition:** Microservices architecture is a software design approach that structures an application as a collection of **small, autonomous, loosely coupled services**, each focused on a single business domain (e.g., `Auth Service`, `Order Service`, `Payment Service`).
* **Core Characteristics:**
* **1. Independent Deployment:** Each service can be built, tested, deployed, and scaled without redeploying the entire application.
* **2. Database-per-Service:** Every microservice owns its own private database to prevent tight coupling at the data layer.
* **3. Lightweight Communication:** Services communicate over standard network protocols (REST/HTTP, gRPC) or asynchronous message brokers (Kafka, RabbitMQ).
* **4. Polyglot Technology:** Different teams can choose the best language and database (e.g., PostgreSQL for Orders, MongoDB for Catalog) for each service.
* **5. Fault Isolation:** A crash in one non-critical service (e.g., Recommendations) does not take down the entire platform.

---

### Q24. What is the role of an API gateway?

* **Definition:** An **API Gateway** is a centralized server that acts as the **single entry point** for all external clients (web apps, mobile apps, third-party integrations) accessing a microservices backend.
* Clients only know the gateway's URL instead of tracking dozens of internal microservice addresses.
* **Key Roles of an API Gateway:**
* **1. Request Routing:** Maps incoming URLs (e.g., `/orders/*` $\rightarrow$ Order Service, `/users/*` $\rightarrow$ User Service) to the correct internal microservice.
* **2. Authentication & Authorization:** Verifies JWT tokens or API keys in one central place before forwarding requests.
* **3. Rate Limiting & Throttling:** Protects backend services from traffic spikes and DDoS attacks.
* **4. Response Aggregation:** Combines data from multiple microservices into a single response to reduce client round-trips.
* **5. Cross-Cutting Concerns:** Handles SSL/TLS termination, logging, monitoring, caching, and CORS centrally.

---

### Q25. Give two differences between monolithic and microservices architecture.

* Monolithic and microservices architectures represent two opposite ways of organizing, deploying, and scaling backend software systems.
* A **monolith** packages UI, business logic, and data access into a single deployable unit, while **microservices** split them into independent networked services.

| Feature | Monolithic Architecture | Microservices Architecture |
| :--- | :--- | :--- |
| **Deployment Unit** | Single unified codebase; any small change requires redeploying the **entire app**. | Multiple independent services; each service is deployed **independently**. |
| **Scalability** | Must scale the **entire application** even if only one module has heavy load. | Scales **individual high-load services** independently, saving cost. |
| **Database Design** | Typically uses one shared database. | Follows the **Database-per-Service** pattern. |
| **Fault Isolation** | A memory leak or crash in one module can bring down the entire system. | Failures are isolated to a single service. |
| **Development Complexity** | Simple to build and debug initially. | Higher operational complexity (distributed tracing, network latency). |

---

### Q26. Differentiate between a super key and a candidate key.

* Both super keys and candidate keys uniquely identify every tuple (row) in a relational table, but they differ in **minimality**.
* **Super Key:** Any set of one or more attributes that can uniquely identify a row; it **may contain extra redundant attributes**.
* **Candidate Key:** A **minimal super key**—removing *any* attribute from a candidate key destroys its ability to uniquely identify rows.
* Every candidate key is a super key, but not every super key is a candidate key.

| Feature | Super Key | Candidate Key |
| :--- | :--- | :--- |
| **Minimality** | Not required to be minimal (may have extra columns). | Must be strictly **minimal** (no redundant columns). |
| **Subset Rule** | A proper subset *may* still be a super key. | No proper subset can be a super key. |
| **Example (`Student`)** | `{roll_no}`, `{roll_no, name}`, `{email, age}` | `{roll_no}`, `{email}` |

---

### Q27. Differentiate between a primary key and a foreign key.

* Primary keys enforce **entity integrity** within a single table, while foreign keys enforce **referential integrity** between two related tables.
* A **Primary Key** uniquely identifies each record in its own table and is chosen from the table's candidate keys.
* A **Foreign Key** is a column (or set of columns) in a child table whose values must match an existing Primary Key (or Unique Key) in a parent table.

| Feature | Primary Key | Foreign Key |
| :--- | :--- | :--- |
| **Main Purpose** | Uniquely identifies every row in its own table. | Links two tables and prevents orphan records. |
| **NULL Values** | **Not allowed** (`NOT NULL`). | **Allowed** (unless `NOT NULL` is added). |
| **Duplicate Values** | **Not allowed** (`UNIQUE`). | **Allowed** (e.g., many employees in one department). |
| **Count per Table** | Strictly **one** per table. | A table can have **multiple** foreign keys. |
| **Example** | `Department(dept_id PK)` | `Employee(dept_id FK)` referencing `Department`. |

---

### Q28. What is cardinality in the ER model? Name its types.

* **Definition:** **Cardinality (Mapping Cardinality)** in the ER model defines the **maximum number of entity instances** in one entity set that can be associated with a single entity instance in another entity set through a relationship.
* It is crucial when converting an ER diagram into relational tables (deciding where foreign keys or junction tables go).
* **Four Types of Cardinality:**
* **1. One-to-One ($1:1$):** One instance of Entity A relates to at most one instance of Entity B (e.g., `Person` — `Passport`).
* **2. One-to-Many ($1:N$):** One instance of Entity A relates to many instances of Entity B, but each B relates to at most one A (e.g., `Department` — `Employee`).
* **3. Many-to-One ($N:1$):** Many instances of Entity A relate to a single instance of Entity B (e.g., `Student` — `University`).
* **4. Many-to-Many ($M:N$):** Many instances of Entity A relate to many instances of Entity B (e.g., `Student` — `Course`).

---

### Q29. What is a partial dependency? Give an example.

* **Definition:** A **partial dependency** occurs in a relation with a **composite candidate key** when a **non-prime attribute** is functionally dependent on only a **proper subset** of that candidate key, rather than the whole key.
* Partial dependencies cause data redundancy and directly **violate Second Normal Form (2NF)**.
* A table with a single-column primary key can never have a partial dependency.
* **Example:**
* Consider `Enrollment(student_id, course_id, student_name, grade)`.
* **Composite Candidate Key:** `{student_id, course_id}`.
* **Prime Attributes:** `student_id`, `course_id`. **Non-Prime Attributes:** `student_name`, `grade`.
* `grade` depends on `{student_id, course_id}` (full dependency).
* **$\text{student\_id} \rightarrow \text{student\_name}$** is a **partial dependency** because `student_name` depends only on `student_id`, repeating the student's name for every course they enroll in.

---

### Q30. What is a transitive dependency? Give an example.

* **Definition:** A **transitive dependency** occurs when a non-prime attribute depends indirectly on a candidate key through another non-prime attribute.
* Formally, if $X \rightarrow Y$ and $Y \rightarrow Z$ (where $X$ is a candidate key, $Y$ is **not** a super key, and $Z$ is a non-prime attribute), then $X \rightarrow Z$ is a transitive dependency.
* Transitive dependencies cause update, insertion, and deletion anomalies and **violate Third Normal Form (3NF)**.
* **Example:**
* Consider `Employee(emp_id, emp_name, dept_id, dept_name)`.
* **Candidate Key:** `emp_id`.
* $\text{emp\_id} \rightarrow \text{dept\_id}$ (each employee works in one department).
* $\text{dept\_id} \rightarrow \text{dept\_name}$ (each department ID determines its name).
* Therefore, **$\text{emp\_id} \rightarrow \text{dept\_name}$** is a **transitive dependency** through the non-prime attribute `dept_id`. Splitting out `Department(dept_id, dept_name)` removes it.

---

### Q31. State the condition for BCNF. How does it differ from 3NF?

* **BCNF (Boyce-Codd Normal Form) Condition:**
* A relation $R$ is in **BCNF** if and only if for **every non-trivial functional dependency** $X \rightarrow Y$, the determinant **$X$ is a super key** of $R$.
* BCNF is a stronger, stricter form of 3NF (often called 3.5NF); every BCNF relation is guaranteed to be in 3NF, but not every 3NF relation is in BCNF.
* **How BCNF Differs from 3NF:**
* **3NF Condition:** For every non-trivial FD $X \rightarrow Y$, *either* $X$ is a super key **OR** $Y$ is a **prime attribute** (part of some candidate key).
* **BCNF Condition:** Removes the second allowance completely—**$X$ must always be a super key**, even if $Y$ is a prime attribute.
* **Trade-off:** Every relation can always be decomposed into **3NF** with both *lossless join* and *dependency preservation*, whereas **BCNF** decomposition always guarantees *lossless join* but may occasionally sacrifice *dependency preservation*.

---

### Q32. What is a lossless-join decomposition?

* **Definition:** When a relation $R$ is decomposed into two sub-relations $R_1$ and $R_2$, the decomposition is called **lossless-join (non-additive join)** if taking their natural join reproduces the **exact original relation**:

$$
R_1 \bowtie R_2 = R
$$

* If the join generates extra invalid rows (**spurious tuples**) that were not in $R$, the decomposition is **lossy** and unusable.
* **Condition for Lossless Join (Binary Decomposition):**
* The common attributes ($R_1 \cap R_2$) must be a **super key** of either $R_1$ or $R_2$:

$$
(R_1 \cap R_2) \rightarrow R_1 \quad \text{OR} \quad (R_1 \cap R_2) \rightarrow R_2
$$

* **Example:** Decomposing $R(A, B, C)$ with $A \rightarrow B$ into $R_1(A, B)$ and $R_2(A, C)$ is **lossless** because $R_1 \cap R_2 = \{A\}$, and $A \rightarrow B$ makes $A$ a key of $R_1$.

---

### Q33. What is dependency preservation in decomposition?

* **Definition:** A decomposition of relation $R$ (with FD set $F$) into $R_1, R_2, \dots, R_n$ is **dependency-preserving** if every original functional dependency in $F$ can be checked and enforced locally within a single decomposed table—without having to **JOIN** multiple tables together.
* **Mathematical Condition:** Let $F_i$ be the set of FDs projected onto $R_i$. The decomposition is dependency-preserving if:

$$
(F_1 \cup F_2 \cup \dots \cup F_n)^+ = F^+
$$

* **Why It Matters:** Enforcing constraints via a multi-table `JOIN` on every `INSERT` or `UPDATE` is extremely expensive in real databases.
* **Example:** For $R(A, B, C)$ with $A \rightarrow B$ and $B \rightarrow C$:
* Decomposing into $R_1(A, B)$ and $R_2(B, C)$ **preserves dependencies** ($R_1$ checks $A \rightarrow B$, $R_2$ checks $B \rightarrow C$).
* Decomposing into $R_1(A, B)$ and $R_2(A, C)$ **loses** $B \rightarrow C$ (requires joining $R_1$ and $R_2$ to verify).

---

### Q34. List the steps of query processing.

* Query processing is the sequence of internal steps a DBMS performs to transform a high-level SQL query into actual output rows:
* **1. Parsing and Translation:**
  * **Scanner & Parser:** Checks SQL syntax and verifies table names, column names, and user privileges against the **System Catalog (Data Dictionary)**.
  * **Translator:** Converts the validated parse tree into an internal **Relational Algebra expression** ($\sigma, \pi, \bowtie$).
* **2. Query Optimization:**
  * Generates multiple equivalent execution plans (different join orders, index scans vs. sequential scans).
  * Uses table statistics (row counts, histograms, index availability) to estimate I/O and CPU cost and selects the **lowest-cost execution plan**.
* **3. Query Execution (Evaluation):**
  * The **Query Evaluation Engine** executes the selected physical plan against the storage engine (data files and indexes) and returns the final result set to the client.

---

### Q35. What is query optimization? Why is it needed?

* **Definition:** **Query Optimization** is the phase in query processing where the DBMS **Query Optimizer** evaluates multiple equivalent execution strategies for a SQL query and chooses the **most efficient (lowest-cost) execution plan**.
* It considers factors like index usage, join algorithms (Nested Loop, Hash Join, Merge Join), join order, and predicate pushdown.
* **Why Query Optimization Is Needed:**
* **1. SQL Is Declarative:** Users specify *what* data they want, not *how* to fetch it; the DBMS must figure out the fastest physical path.
* **2. Dramatic Performance Difference:** A poorly chosen plan (e.g., full table scan on 10 million rows) can take minutes, while an optimized plan (index scan) finishes in milliseconds.
* **3. Reduces Hardware Bottlenecks:** Minimizes disk I/O, CPU cycles, and RAM usage, allowing the database to support far more concurrent users.

---

### Q36. What is a correlated subquery? Give an example.

* **Definition:** A **correlated subquery** is an inner `SELECT` query that **references one or more columns from the outer query**.
* Unlike a normal (non-correlated) subquery that executes once independently, a correlated subquery **cannot run on its own**—it is re-executed **once for every candidate row** evaluated by the outer query.
* **Use Case:** Ideal for row-by-row group comparisons (e.g., comparing each employee's salary against their *own* department's average).
* **Example (Find employees earning more than their department's average salary):**

```sql
SELECT e1.name, e1.dept_id, e1.salary
FROM Employee e1
WHERE e1.salary > (
    SELECT AVG(e2.salary)
    FROM Employee e2
    WHERE e2.dept_id = e1.dept_id
);
```

* Here, `e1.dept_id` inside the inner `WHERE` clause correlates the inner query to each outer row `e1`.

---

### Q37. Differentiate between the IN and EXISTS operators.

* Both `IN` and `EXISTS` are used with subqueries in SQL `WHERE` clauses to filter rows based on another table, but they differ in execution behavior and `NULL` handling.
* **`IN`** compares a column value against a **list of values** returned by the inner query.
* **`EXISTS`** tests whether a correlated subquery returns **at least one row** (`TRUE` or `FALSE`), stopping immediately upon finding the first match (**short-circuiting**).

| Feature | `IN` Operator | `EXISTS` Operator |
| :--- | :--- | :--- |
| **Evaluation Style** | Evaluates the inner query first and builds a value list. | Evaluates per outer row and stops on the first matching row. |
| **NULL Handling** | `NOT IN` returns **empty results** if the subquery contains any `NULL`. | `NOT EXISTS` handles `NULL` values safely. |
| **Best Performance** | Faster when the inner subquery result set is **small**. | Faster when the inner table is **large** and indexed. |
| **Subquery Type** | Usually non-correlated. | Typically correlated. |

---

### Q38. What is a composite index? When is it useful?

* **Definition:** A **Composite Index (Multi-Column Index)** is a single index created on **two or more columns** of a table together.
* **Syntax Example:**

```sql
CREATE INDEX idx_dept_salary ON Employees(department_id, salary DESC);
```

* **How It Works (Leftmost Prefix Rule):** The index sorts rows first by `department_id`, and within each department by `salary`. Therefore, it accelerates queries filtering on `department_id` alone OR on `(department_id, salary)` together, but *not* on `salary` alone.
* **When a Composite Index Is Useful:**
* **1. Multi-Column `WHERE` Clauses:** Queries frequently filtering on two columns together (e.g., `WHERE department_id = 10 AND salary > 50000`).
* **2. Filtering + Sorting:** Eliminates expensive disk sorts when filtering on the first column and sorting (`ORDER BY`) on the second.
* **3. Covering Indexes:** Enables fast **Index-Only Scans** when all selected columns exist inside the composite index.

---

### Q39. What is a deadlock? State one method to handle it.

* **Definition:** A **deadlock** is a permanent standstill where two or more concurrent transactions are **mutually waiting** for each other to release locks, so none of them can proceed.
* **Example:** Transaction $T_1$ holds an exclusive lock on Row A and waits for Row B, while Transaction $T_2$ holds an exclusive lock on Row B and waits for Row A.
* **Method to Handle Deadlocks — Deadlock Detection & Recovery (Wait-for Graph):**
* The DBMS maintains a directed **Wait-for Graph** where nodes represent active transactions and an edge $T_1 \rightarrow T_2$ means $T_1$ is waiting for a lock held by $T_2$.
* Periodically, the DBMS checks the graph for a **cycle** (e.g., $T_1 \rightarrow T_2 \rightarrow T_1$).
* When a cycle is detected, the DBMS selects one transaction as the **victim** (usually the youngest or cheapest to roll back), **aborts** it, and releases its locks so the remaining transaction can complete.
* *(Other valid methods: Lock Timeouts, or Timestamp Prevention via Wait-Die / Wound-Wait.)*

---

### Q40. Differentiate between a shared lock and an exclusive lock.

* Lock-based concurrency control uses **Shared Locks ($S$-locks)** and **Exclusive Locks ($X$-locks)** to coordinate concurrent read and write access to data items.
* A transaction must acquire an **$S$-lock** before reading a data item and an **$X$-lock** before modifying (`INSERT`, `UPDATE`, `DELETE`) it.

| Feature | Shared Lock ($S$-Lock / Read Lock) | Exclusive Lock ($X$-Lock / Write Lock) |
| :--- | :--- | :--- |
| **Permitted Action** | Read (`SELECT`) only. | Both Read and Write (`UPDATE`, `DELETE`). |
| **Concurrent Holders** | **Multiple** transactions can hold $S$-locks on the same item simultaneously. | Strictly **one** transaction can hold an $X$-lock at a time. |
| **Compatibility with $S$** | **Compatible** (other readers are allowed). | **Incompatible** (readers must wait). |
| **Compatibility with $X$** | **Incompatible** (writers must wait). | **Incompatible** (other writers must wait). |
| **Purpose** | Prevents dirty/inconsistent reads while allowing parallel reading. | Prevents lost updates and conflicting writes. |

---

## Section C: 6-Mark Questions (2 Exam Pages Each)

### Q1. Explain the components of the ER model with notations. Draw an ER diagram for a Hospital Management System.

#### 1. Components of the ER Model & Standard Notations
* **1. Entity:** A distinguishable real-world object (e.g., `Doctor`, `Patient`).
  * *Strong Entity:* Represented by a **single rectangle** (has its own primary key).
  * *Weak Entity:* Represented by a **double rectangle** (depends on an owner entity; uses a double diamond identifying relationship).
* **2. Attributes:** Properties describing an entity, shown as **ovals**:
  * *Key Attribute:* Underlined oval (e.g., `doctor_id`).
  * *Composite Attribute:* Oval branching into sub-ovals (e.g., `name` $\rightarrow$ `first_name`, `last_name`).
  * *Multivalued Attribute:* **Double oval** (e.g., `phone_numbers`).
  * *Derived Attribute:* **Dashed oval** (e.g., `age` computed from `dob`).
* **3. Relationships:** Logical links between entities, shown as **diamonds** (e.g., `Treats`, `Assigned_To`).
* **4. Cardinality & Participation:**
  * *Cardinality:* $1:1$, $1:N$, $N:1$, or $M:N$ written on connecting lines.
  * *Total Participation:* **Double line** (every entity must participate). *Partial Participation:* **Single line**.

#### 2. ER Diagram: Hospital Management System

```text
   (doctor_id)   (name)   (specialty)          (patient_id)   (name)   ((phone))
        \          |          /                      \          |          /
      ┌────────────────────────┐   M              N ┌────────────────────────┐
      │         DOCTOR         ├──────< TREATS >────┤        PATIENT         │
      └───────────┬────────────┘  (date, diagnosis) └───────────┬────────────┘
                  │ N                                           │ 1
                  │                                             │
            < WORKS_IN >                                  < ADMITTED_TO >
                  │ 1                                           │ 1
      ┌───────────┴────────────┐                    ┌───────────┴────────────┐
      │       DEPARTMENT       │                    │          ROOM          │
      └────────────────────────┘                    └────────────────────────┘
         /                  \                          /                  \
    (dept_id)           (dept_name)               (room_no)           (room_type)
```

#### 3. Explanation of Entities & Relationships
* **`DOCTOR` & `PATIENT` ($M:N$ via `TREATS`):** One doctor treats many patients, and one patient can consult multiple doctors. Attributes `date` and `diagnosis` belong to the `TREATS` relationship.
* **`DOCTOR` & `DEPARTMENT` ($N:1$ via `WORKS_IN`):** Many doctors belong to one department (e.g., Cardiology, Neurology).
* **`PATIENT` & `ROOM` ($1:1$ via `ADMITTED_TO`):** Each admitted inpatient is assigned to a specific room/bed at a given time.

---

### Q2. For `Employee(emp_id, name, salary, dept_id)` and `Department(dept_id, dept_name)`, write SQL queries for the 5 tasks.

#### 1. List employees with department names
* Uses an `INNER JOIN` on `dept_id` to match each employee with their corresponding department name.

```sql
SELECT e.emp_id, e.name, d.dept_name
FROM Employee e
INNER JOIN Department d ON e.dept_id = d.dept_id;
```

#### 2. Find the department-wise average salary
* Joins `Department` and `Employee`, groups rows by `dept_name`, and computes `AVG(e.salary)`.

```sql
SELECT d.dept_name, AVG(e.salary) AS avg_salary
FROM Department d
INNER JOIN Employee e ON d.dept_id = e.dept_id
GROUP BY d.dept_name;
```

#### 3. Show departments having more than 5 employees
* Uses `GROUP BY` with `COUNT(e.emp_id)` and filters the aggregated groups with `HAVING`.

```sql
SELECT d.dept_name, COUNT(e.emp_id) AS emp_count
FROM Department d
INNER JOIN Employee e ON d.dept_id = e.dept_id
GROUP BY d.dept_name
HAVING COUNT(e.emp_id) > 5;
```

#### 4. Find the second highest salary
* Finds the maximum salary that is strictly less than the overall highest salary (works reliably even when multiple employees share the top salary).

```sql
SELECT MAX(salary) AS second_highest_salary
FROM Employee
WHERE salary < (SELECT MAX(salary) FROM Employee);
```

#### 5. List departments with no employees
* Uses a `LEFT JOIN` starting from `Department` so empty departments appear with `e.emp_id IS NULL`, then filters strictly for those `NULL` rows.

```sql
SELECT d.dept_id, d.dept_name
FROM Department d
LEFT JOIN Employee e ON d.dept_id = e.dept_id
WHERE e.emp_id IS NULL;
```

---

### Q3. Explain the different types of SQL joins (INNER, LEFT, RIGHT, FULL, CROSS, SELF) and subqueries (correlated and non-correlated) with examples.

#### 1. Types of SQL Joins
* **1. `INNER JOIN`:** Returns only rows that have matching key values in **both** tables.

```sql
SELECT e.name, d.dept_name
FROM Employee e INNER JOIN Department d ON e.dept_id = d.dept_id;
```

* **2. `LEFT JOIN` (Left Outer Join):** Returns all rows from the **left** table and matched rows from the right table (`NULL` where unmatched).

```sql
SELECT d.dept_name, e.name
FROM Department d LEFT JOIN Employee e ON d.dept_id = e.dept_id;
```

* **3. `RIGHT JOIN` (Right Outer Join):** Returns all rows from the **right** table and matched rows from the left table (`NULL` where unmatched).

```sql
SELECT e.name, d.dept_name
FROM Employee e RIGHT JOIN Department d ON e.dept_id = d.dept_id;
```

* **4. `FULL OUTER JOIN`:** Returns all rows from **both** tables, filling `NULL` on whichever side has no match.

```sql
SELECT e.name, d.dept_name
FROM Employee e FULL OUTER JOIN Department d ON e.dept_id = d.dept_id;
```

* **5. `CROSS JOIN`:** Produces the **Cartesian product**—every row of Table 1 combined with every row of Table 2 ($m \times n$ rows).

```sql
SELECT s.size, c.color FROM Sizes s CROSS JOIN Colors c;
```

* **6. `SELF JOIN`:** Joins a table to **itself** using aliases (common for hierarchical data like employee–manager).

```sql
SELECT e.name AS employee, m.name AS manager
FROM Employee e LEFT JOIN Employee m ON e.manager_id = m.emp_id;
```

#### 2. Types of Subqueries
* **1. Non-Correlated Subquery:**
  * The inner query is completely independent of the outer query.
  * It executes **once** first, and its result is passed to the outer query.

```sql
SELECT name, salary FROM Employee
WHERE salary > (SELECT AVG(salary) FROM Employee);
```

* **2. Correlated Subquery:**
  * The inner query references a column from the outer query (`e1.dept_id`).
  * It executes **repeatedly—once for every row** processed by the outer query.

```sql
SELECT e1.name, e1.salary FROM Employee e1
WHERE e1.salary > (
    SELECT AVG(e2.salary) FROM Employee e2 WHERE e2.dept_id = e1.dept_id
);
```

---

### Q4. Explain 1NF, 2NF, 3NF and BCNF with a suitable example, showing the decomposition at each step.

#### Starting Unnormalized Table (UNF)
* Consider `StudentCourse(student_id, student_name, courses, dept_id, dept_name)` where a student's `courses` cell contains `"DBMS, OS"`.
* This table suffers from multi-valued cells, redundancy, and update/insertion/deletion anomalies.

#### Step 1: First Normal Form (1NF) — Atomic Values
* **Rule:** Every column must hold **atomic (indivisible)** single values; no repeating groups or comma-separated lists.
* **Action:** Split `"DBMS, OS"` into separate rows so each row represents one student–course pair.
* **Resulting 1NF Table:** `SC_1NF(student_id, course_id, student_name, dept_id, dept_name)`
* **Composite Primary Key:** `{student_id, course_id}`.

#### Step 2: Second Normal Form (2NF) — Eliminate Partial Dependencies
* **Rule:** Must be in 1NF and every non-prime attribute must depend on the **entire** composite primary key.
* **Violation in 1NF:** $\text{student\_id} \rightarrow \text{student\_name}, \text{dept\_id}, \text{dept\_name}$ depends only on `student_id` (a proper subset of `{student_id, course_id}`).
* **Decomposition into 2NF:**
  * `Student(student_id PK, student_name, dept_id, dept_name)`
  * `Enrollment(student_id FK, course_id, PRIMARY KEY(student_id, course_id))`

#### Step 3: Third Normal Form (3NF) — Eliminate Transitive Dependencies
* **Rule:** Must be in 2NF and have **no transitive dependencies** (no non-prime attribute determining another non-prime attribute).
* **Violation in 2NF:** Inside `Student`, $\text{student\_id} \rightarrow \text{dept\_id}$ and $\text{dept\_id} \rightarrow \text{dept\_name}$ (transitive dependency).
* **Decomposition into 3NF:**
  * `Student(student_id PK, student_name, dept_id FK)`
  * `Department(dept_id PK, dept_name)`
  * `Enrollment(student_id FK, course_id, PRIMARY KEY(student_id, course_id))`

#### Step 4: Boyce-Codd Normal Form (BCNF) — Every Determinant Must Be a Super Key
* **Rule:** For every non-trivial FD $X \rightarrow Y$, **$X$ must be a super key** (even if $Y$ is prime).
* **BCNF Example:** Suppose `CourseTeacher(student_id, subject, professor)` has candidate key `{student_id, subject}`, and each professor teaches only **one** subject ($\text{professor} \rightarrow \text{subject}$).
* It is in **3NF** (since `subject` is a prime attribute), but **violates BCNF** because `professor` is not a super key.
* **BCNF Decomposition:**
  * `ProfSubject(professor PK, subject)`
  * `StudentProf(student_id, professor FK, PRIMARY KEY(student_id, professor))`

---

### Q5. Explain functional dependencies and attribute closure. Find the candidate key of $R(A, B, C, D)$ with FDs $A \rightarrow B$, $B \rightarrow C$, $C \rightarrow D$. Also explain insertion, deletion and update anomalies.

#### 1. Functional Dependencies & Attribute Closure
* **Functional Dependency ($X \rightarrow Y$):** A constraint meaning that for any two rows in $R$, identical values of $X$ always force identical values of $Y$.
* **Attribute Closure ($X^+$):** The set of **all attributes** that can be functionally derived from attribute set $X$ using the given FDs $F$.
* **Algorithm for $X^+$:** Start with `result = X`; repeatedly scan every FD $P \rightarrow Q$ and if $P \subseteq \text{result}$, add $Q$ to `result` until no new attributes can be added.
* **Finding Candidate Keys:** If $X^+ = R$ (all attributes) and no proper subset of $X$ has closure equal to $R$, then $X$ is a **candidate key**.

#### 2. Candidate Key of $R(A, B, C, D)$ with $A \rightarrow B, B \rightarrow C, C \rightarrow D$
* **Observation:** Attribute $A$ never appears on the Right-Hand Side (RHS) of any FD, so $A$ **must** belong to every candidate key.
* **Compute $A^+$:**
  * Start: $A^+ = \{A\}$
  * Apply $A \rightarrow B$: $A^+ = \{A, B\}$
  * Apply $B \rightarrow C$: $A^+ = \{A, B, C\}$
  * Apply $C \rightarrow D$: $A^+ = \{A, B, C, D\} = R$
* Since $A$ is a single attribute (hence minimal) and $A^+ = R$, **$A$ is the unique candidate key** of $R$.

#### 3. Database Anomalies
* **1. Insertion Anomaly:** Inability to insert valid data because unrelated fields are missing.
  * *Example:* In a combined `EmpDept` table, you cannot create a new `Research` department until at least one employee is hired into it.
* **2. Deletion Anomaly:** Deleting one piece of information unintentionally destroys other valuable data.
  * *Example:* Deleting the last employee in the `HR` department erases the `HR` department's name and location from the database.
* **3. Update Anomaly:** Updating duplicated data in some rows but missing others leaves the database in an inconsistent state.
  * *Example:* Changing a department's building name in 3 rows out of 50 employee rows creates conflicting locations for the same department.

---

### Q6. Explain the ACID properties in detail with a bank money-transfer example.

#### Bank Money-Transfer Scenario
* Suppose **Account A** has **₹10,000** and **Account B** has **₹5,000** (Total = **₹15,000**).
* Transaction $T_1$ transfers **₹2,000** from Account A to Account B:
  1. `Read(A); A = A - 2000; Write(A);` (A becomes ₹8,000)
  2. `Read(B); B = B + 2000; Write(B);` (B becomes ₹7,000)
  3. `COMMIT;`

#### 1. Atomicity ("All or Nothing")
* **Definition:** Guarantees that every operation inside $T_1$ either completes entirely or leaves zero trace in the database.
* **Bank Example:** If a power failure or crash happens right after Step 1 (₹2,000 deducted from A) before Step 2 (crediting B), ₹2,000 would disappear.
* **Enforcement:** The **Transaction Recovery Manager** uses undo logs to **roll back** Step 1, restoring A to ₹10,000.

#### 2. Consistency
* **Definition:** Ensures a transaction moves the database from one valid state to another without violating any integrity constraints or invariants.
* **Bank Example:** Before $T_1$, $A + B = ₹15,000$. After $T_1$, $A + B = ₹8,000 + ₹7,000 = ₹15,000$. Constraints such as `balance >= 0` are also enforced.
* **Enforcement:** Maintained jointly by DBMS constraints (`CHECK`, keys) and correct application transaction logic.

#### 3. Isolation
* **Definition:** Ensures concurrent transactions execute independently without exposing uncommitted intermediate states to one another.
* **Bank Example:** If an audit transaction $T_2$ calculates $A + B$ right between Step 1 and Step 2 of $T_1$, it must **not** read the temporary inconsistent sum of ₹13,000.
* **Enforcement:** Managed by the **Concurrency Control Manager** using locking (2PL) or MVCC.

#### 4. Durability
* **Definition:** Guarantees that once `COMMIT` completes, the changes are permanently stored and survive any subsequent crash or reboot.
* **Bank Example:** Once the banking app displays "Transfer Successful", the new balances (₹8,000 and ₹7,000) remain intact even if the server crashes one second later.
* **Enforcement:** Achieved via **Write-Ahead Logging (WAL)** flushed to non-volatile disk before confirming commit.

---

### Q7. Explain the states of a transaction with a state diagram. Describe the concurrency problems: lost update, dirty read, non-repeatable read and phantom read.

#### 1. Transaction State Diagram

```text
                   ┌──────────────────────┐
                   │ Partially Committed  │ ─── Success ───▶ [ Committed ] ──┐
                   └──────────▲───────────┘                                  │
                              │ (Final op)                                   ▼
 [ Start ] ──▶ ┌──────────────┴───────────┐                           [ Terminated ]
               │          Active          │                                  ▲
               └──────────────┬───────────┘                                  │
                              │ (Error / Crash)                              │
                              ▼                                              │
                        ┌───────────┐                                        │
                        │  Failed   │ ─── Rollback ───▶ [ Aborted ] ─────────┘
                        └───────────┘
```

* **Active:** Transaction is executing its read and write operations.
* **Partially Committed:** Final statement has executed, but changes are still in memory buffers awaiting disk flush.
* **Committed:** All changes are permanently recorded on disk (WAL/data files).
* **Failed:** An error (constraint violation, deadlock, power failure) prevents normal completion.
* **Aborted:** All partial modifications have been rolled back; the database is restored to its prior state.
* **Terminated:** Transaction exits the system and releases all resources.

#### 2. Four Major Concurrency Problems
* **1. Lost Update:**
  * Two transactions $T_1$ and $T_2$ read the same item (e.g., `stock = 10`) concurrently.
  * $T_1$ subtracts 2 and writes `8`; $T_2$ subtracts 3 from its stale copy `10` and writes `7`. $T_1$'s update is completely **lost** (should be `5`).
* **2. Dirty Read (WR Conflict):**
  * $T_1$ updates a balance from ₹500 to ₹1,000 without committing yet.
  * $T_2$ reads ₹1,000; then $T_1$ **aborts** and rolls back to ₹500. $T_2$ acted on invalid ("dirty") data that never officially existed.
* **3. Non-Repeatable Read (RW Conflict):**
  * $T_1$ reads a product's price (`₹400`).
  * Before $T_1$ finishes, $T_2$ updates the price to `₹450` and commits.
  * When $T_1$ re-reads the same row, it gets `₹450`—two different values within one transaction.
* **4. Phantom Read:**
  * $T_1$ runs `SELECT COUNT(*) FROM Emp WHERE salary > 50000` and gets `10`.
  * $T_2$ inserts a new employee earning `60000` and commits.
  * When $T_1$ repeats the exact same range query, it sees `11` rows—a new "phantom" row appeared.

---

### Q8. Explain partitioning (horizontal and vertical; range, list and hash) with a PostgreSQL declarative partitioning example.

#### 1. Horizontal vs. Vertical Partitioning
* **Horizontal Partitioning (By Rows):** Divides a table's rows across multiple partitions that all share the **exact same columns** (e.g., splitting a 100M-row `orders` table by year).
* **Vertical Partitioning (By Columns):** Splits a table's columns into separate tables linked by the same primary key (e.g., placing frequently accessed `user_id, name, email` in one table and rarely accessed bulky `bio, profile_image` in another).

#### 2. Types of Horizontal Partitioning
* **1. Range Partitioning:** Assigns rows based on non-overlapping continuous ranges (dates, timestamps, numeric IDs).
* **2. List Partitioning:** Assigns rows based on explicit lists of discrete values (e.g., `region` = `'North'`, `'South'`, `'East'`).
* **3. Hash Partitioning:** Computes a hash modulus on the partition key to distribute rows evenly across $N$ partitions when no natural range or list exists.

#### 3. PostgreSQL Declarative Partitioning Example (Range Partitioning)

```sql
-- Step 1: Create the parent partitioned table
CREATE TABLE orders (
    order_id    SERIAL,
    customer_id INT NOT NULL,
    order_date  DATE NOT NULL,
    amount      NUMERIC(10, 2),
    PRIMARY KEY (order_id, order_date)
) PARTITION BY RANGE (order_date);

-- Step 2: Attach child partitions for each year
CREATE TABLE orders_2025 PARTITION OF orders
    FOR VALUES FROM ('2025-01-01') TO ('2026-01-01');

CREATE TABLE orders_2026 PARTITION OF orders
    FOR VALUES FROM ('2026-01-01') TO ('2027-01-01');

-- Step 3: Insert rows (PostgreSQL routes automatically)
INSERT INTO orders (customer_id, order_date, amount)
VALUES (101, '2026-05-14', 2499.00);
```

* **Key Benefit (Partition Pruning):** Running `SELECT * FROM orders WHERE order_date >= '2026-01-01';` scans **only `orders_2026`** and completely skips `orders_2025`.
* **Easy Archival:** Old data can be removed instantaneously via `DROP TABLE orders_2025;` instead of a slow `DELETE`.

---

### Q9. Explain advanced PostgreSQL features: JSONB, arrays, CTEs, window functions and extensions, with a SQL example for each.

#### 1. `JSONB` (Binary JSON)
* Stores semi-structured JSON data in a decomposed binary format supporting **GIN indexes** and fast containment queries (`@>`, `->>`).

```sql
CREATE TABLE products (id SERIAL PRIMARY KEY, specs JSONB);
SELECT specs->>'brand' AS brand
FROM products
WHERE specs @> '{"in_stock": true}';
```

#### 2. Arrays
* Allows storing an ordered list of values of any data type (`TEXT[]`, `INT[]`) inside a single column without needing a separate join table for simple lists.

```sql
CREATE TABLE articles (id SERIAL PRIMARY KEY, title TEXT, tags TEXT[]);
SELECT title FROM articles WHERE 'postgresql' = ANY(tags);
```

#### 3. CTEs (Common Table Expressions — `WITH`)
* Defines temporary named result sets scoped to a single query, breaking complex multi-step logic into clean, readable blocks (and supporting `WITH RECURSIVE` for trees/graphs).

```sql
WITH HighEarners AS (
    SELECT emp_id, dept_id, salary FROM Employee WHERE salary > 75000
)
SELECT dept_id, COUNT(*) AS high_earner_count
FROM HighEarners
GROUP BY dept_id;
```

#### 4. Window Functions (`OVER`)
* Performs aggregate or ranking calculations (`ROW_NUMBER()`, `DENSE_RANK()`, `SUM() OVER`) across related rows **without collapsing rows** like `GROUP BY`.

```sql
SELECT name, dept_id, salary,
       DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS dept_rank
FROM Employee;
```

#### 5. Extensions
* Plug-in modules that extend PostgreSQL with new data types, functions, and index methods (e.g., `uuid-ossp` for UUIDs, `PostGIS` for maps/GIS, `pg_trgm` for fuzzy search, `pgvector` for AI embeddings).

```sql
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
SELECT uuid_generate_v4();
```

---

### Q10. Explain microservices architecture with its components (services, API gateway, service registry, message broker). Compare it with a monolithic architecture.

#### 1. Microservices Architecture Overview
* Microservices breaks a large application into a suite of small, independently deployable services organized around business domains, each with its own private database.

```text
[ Web / Mobile Clients ]
           │
           ▼
    ┌──────────────┐       ┌──────────────────┐
    │ API Gateway  │◀─────▶│ Service Registry │
    └──────┬───────┘       └──────────────────┘
     ┌─────┴───────────┐
     ▼                 ▼
┌──────────┐     ┌───────────┐       ┌────────────────┐
│  Order   │────▶│  Message  │──────▶│ Notification / │
│ Service  │     │  Broker   │       │ Inventory Svc  │
│ (OrderDB)│     │ (Kafka)   │       │ (InvDB)        │
└──────────┘     └───────────┘       └────────────────┘
```

#### 2. Four Core Components
* **1. Independent Services:** Self-contained modules (e.g., `User`, `Order`, `Payment`) owning private databases (**Database-per-Service**) and exposing clear APIs.
* **2. API Gateway:** Single entry point handling routing, authentication (JWT), rate limiting, SSL termination, and response aggregation.
* **3. Service Registry & Discovery (e.g., Consul, Eureka):** Dynamic phonebook where services register their live IP/port so services can discover each other automatically as containers scale up or down.
* **4. Message Broker (e.g., RabbitMQ, Apache Kafka):** Decouples services via asynchronous events (e.g., `OrderCreated` event published once and consumed by Inventory, Billing, and Email services).

#### 3. Comparison: Monolithic vs. Microservices

| Feature | Monolithic Architecture | Microservices Architecture |
| :--- | :--- | :--- |
| **Structure** | Single unified codebase & binary. | Many small, autonomous services. |
| **Deployment** | Entire app rebuilt & redeployed together. | Each service deployed independently. |
| **Database** | One large shared database. | Separate private DB per service. |
| **Scaling** | Scales entire application vertically/horizontally. | Scales only bottleneck services independently. |
| **Tech Stack** | Single language/framework. | Polyglot (best tool per service). |
| **Complexity** | Low initial complexity; harder as app grows huge. | High DevOps/network complexity (distributed tracing, Sagas). |

---

### Q11. Explain super key, candidate key, primary key, alternate key, composite key and foreign key using a Student–Course example.

#### Sample Schema
* `Student(student_id, roll_no, email, name, age)`
* `Course(course_id, course_name, credits)`
* `Enrollment(student_id, course_id, semester, grade)`

#### 1. Super Key
* Any set of one or more attributes that **uniquely identifies** a row in a table (may contain extra unnecessary attributes).
* *Examples in `Student`:* `{student_id}`, `{email}`, `{roll_no}`, `{student_id, name}`, `{email, age}`.

#### 2. Candidate Key
* A **minimal super key**—no proper subset of it can uniquely identify a row.
* *Examples in `Student`:* `{student_id}`, `{roll_no}`, and `{email}` (assuming all three are unique for every student).

#### 3. Primary Key (PK)
* The **single candidate key chosen** by the database designer as the main row identifier (`NOT NULL` and `UNIQUE`).
* *Example:* `student_id` in `Student`; `course_id` in `Course`.

#### 4. Alternate Key (Secondary Key)
* All **remaining candidate keys** that were *not* selected as the primary key.
* *Examples in `Student`:* `roll_no` and `email` (often enforced with `UNIQUE` constraints).

#### 5. Composite Key
* A key formed by combining **two or more attributes** when no single column alone can uniquely identify a row.
* *Example in `Enrollment`:* `{student_id, course_id}` together uniquely identify a student's enrollment in a course (neither `student_id` nor `course_id` alone is unique).

#### 6. Foreign Key (FK)
* An attribute (or set of attributes) in a child table that **references the Primary Key** of a parent table to enforce **referential integrity**.
* *Examples in `Enrollment`:*
  * `Enrollment.student_id` references `Student(student_id)`.
  * `Enrollment.course_id` references `Course(course_id)`.

---

### Q12. Draw an ER diagram for a Library Management System including a weak entity and an M:N relationship. Convert it into relational tables.

#### 1. ER Diagram (Library Management System)
* Includes **M:N Relationship** (`MEMBER` — `BORROWS` — `BOOK`) and **Weak Entity** (`BOOK_COPY` owned by `BOOK`).

```text
  (member_id)  (name)         (borrow_date)        (isbn)   (title)
       \         /                  |                 \        /
   ┌─────────────────┐   M     ┌─────────┐    N   ┌─────────────────┐
   │     MEMBER      ├─────────┤ BORROWS ├────────┤      BOOK       │
   └─────────────────┘         └─────────┘        └────────┬────────┘
                                                           │ 1
                                                      ╔════╧════╗
                                                      ║   HAS   ║ (Identifying)
                                                      ╚════╤════╝
                                                           │ N
                                                   ╔═══════╧═══════╗
                                                   ║   BOOK_COPY   ║ (Weak Entity)
                                                   ╚═══════════════╝
                                                    /             \
                                               (copy_no)        (status)
```

#### 2. Conversion Rules Applied
* **Rule 1 (Strong Entities):** Each strong entity becomes a table with its key attribute as the Primary Key.
* **Rule 2 (M:N Relationship):** Becomes a separate **junction table** containing the Primary Keys of both participating entities as Foreign Keys (forming a composite PK) plus any relationship attributes.
* **Rule 3 (Weak Entity):** Becomes a table containing the **Owner's Primary Key (as FK)** combined with its own **partial key (`copy_no`)** to form its composite Primary Key.

#### 3. Resulting Relational Tables
* **1. `Member` Table (Strong Entity):**
  * `Member(member_id PK, name)`
* **2. `Book` Table (Strong Entity):**
  * `Book(isbn PK, title)`
* **3. `Borrows` Table (M:N Relationship):**
  * `Borrows(member_id FK, isbn FK, borrow_date, PRIMARY KEY(member_id, isbn, borrow_date))`
* **4. `BookCopy` Table (Weak Entity):**
  * `BookCopy(isbn FK, copy_no, status, PRIMARY KEY(isbn, copy_no))`
  * *Referential Integrity:* `ON DELETE CASCADE` on `BookCopy.isbn` ensures that if a `Book` is deleted, all its dependent `BookCopy` rows are also deleted.

---

### Q13. For $R(A, B, C, D, E)$ with FDs $A \rightarrow B$, $B \rightarrow C$ and $CD \rightarrow E$, find the candidate key using attribute closure, identify the highest normal form and decompose the relation up to 3NF.

#### 1. Find the Candidate Key Using Attribute Closure
* **Step 1 (Identify Essential Attributes):** Look at the Right-Hand Sides (RHS) of all FDs: $\{B, C, E\}$.
* Attributes **$A$ and $D$** never appear on the RHS, so $\{A, D\}$ **must** be part of every candidate key.
* **Step 2 (Compute Closure $(AD)^+$):**
  * Start: $(AD)^+ = \{A, D\}$
  * Using $A \rightarrow B$: $\{A, B, D\}$
  * Using $B \rightarrow C$: $\{A, B, C, D\}$
  * Using $CD \rightarrow E$: $\{A, B, C, D, E\} = R$
* **Step 3 (Check Minimality):** $A^+ = \{A, B, C\} \neq R$ and $D^+ = \{D\} \neq R$.
* **Conclusion:** **Candidate Key = $\{A, D\}$**.
* **Prime Attributes:** $\{A, D\}$. **Non-Prime Attributes:** $\{B, C, E\}$.

#### 2. Identify the Highest Normal Form
* Check **2NF** (No partial dependencies):
  * In $A \rightarrow B$, non-prime attribute $B$ depends on $A$, which is a **proper subset** of candidate key $\{A, D\}$.
  * Also $A \rightarrow C$ (by transitivity) is a partial dependency.
* Since 2NF is violated, the **Highest Normal Form of $R$ is 1NF**.

#### 3. Decomposition up to 3NF
* **Step 1 (Decompose to 2NF — Remove Partial Dependencies):**
  * Move attributes determined by $A$ into $R_1(A, B, C)$ with FDs $A \rightarrow B, B \rightarrow C$ (Key: $A$).
  * Remaining attributes form $R_2(A, D, E)$ (Key: $AD$). *(Note: $CD \rightarrow E$ is separated if we don't keep $C$ with $D, E$, so we apply 3NF synthesis to preserve all FDs.)*
* **Step 2 (Decompose to 3NF — Remove Transitive Dependency $A \rightarrow B \rightarrow C$ & Preserve All FDs):**
  * **$R_1(A, B)$** — Key: $A$ (preserves $A \rightarrow B$).
  * **$R_2(B, C)$** — Key: $B$ (preserves $B \rightarrow C$).
  * **$R_3(C, D, E)$** — Key: $CD$ (preserves $CD \rightarrow E$).
  * **$R_4(A, D)$** — Key: $AD$ (included because no single table above contains the original candidate key $\{A, D\}$, guaranteeing a **lossless join**).
* **Verification:** Every table is in **3NF** (and BCNF), the decomposition is **lossless**, and **all FDs are preserved**.

---

### Q14. Explain lossless-join and dependency-preserving decomposition with suitable examples.

#### 1. Lossless-Join Decomposition
* **Definition:** Decomposing $R$ into $R_1$ and $R_2$ is **lossless-join** if the natural join $R_1 \bowtie R_2$ produces the exact original relation $R$ without generating extra invalid (**spurious**) tuples.
* **Sufficient Condition:** The common attribute set $(R_1 \cap R_2)$ must be a **super key** of either $R_1$ or $R_2$:

$$
(R_1 \cap R_2) \rightarrow R_1 \quad \text{OR} \quad (R_1 \cap R_2) \rightarrow R_2
$$

* **Lossless Example:**
  * Given `R(emp_id, name, dept)` with $\text{emp\_id} \rightarrow \text{name}, \text{dept}$.
  * Decompose into `R1(emp_id, name)` and `R2(emp_id, dept)`.
  * Common attribute = `emp_id`, which is a key of both `R1` and `R2`. Joining them returns the exact original rows $\implies$ **Lossless**.
* **Lossy Example:**
  * Decompose into `R1(emp_id, dept)` and `R2(name, dept)` where multiple employees share the same `dept`.
  * Common attribute = `dept`, which is *not* a key of either table. Joining on `dept` pairs every employee in IT with every other IT employee's name (spurious tuples) $\implies$ **Lossy**.

#### 2. Dependency-Preserving Decomposition
* **Definition:** A decomposition of $R$ into $R_1, R_2, \dots, R_n$ is **dependency-preserving** if every functional dependency in $F$ can be enforced locally within individual decomposed tables without joining tables:

$$
(F_1 \cup F_2 \cup \dots \cup F_n)^+ = F^+
$$

* **Preserving Example:**
  * Given $R(A, B, C)$ with $F = \{A \rightarrow B, B \rightarrow C\}$.
  * Decompose into $R_1(A, B)$ (enforces $A \rightarrow B$) and $R_2(B, C)$ (enforces $B \rightarrow C$).
  * $A \rightarrow C$ is automatically implied by transitivity $\implies$ **Dependency-Preserving** (and lossless since $B$ is key of $R_2$).
* **Non-Preserving Example:**
  * Decompose $R(A, B, C)$ into $R_1(A, B)$ and $R_2(A, C)$.
  * $R_1$ enforces $A \rightarrow B$ and $R_2$ enforces $A \rightarrow C$, but **$B \rightarrow C$ is lost** and cannot be checked without joining $R_1$ and $R_2$ $\implies$ **Not Dependency-Preserving**.

---

### Q15. Explain the steps of query processing (parsing, translation, optimization and execution) with a neat diagram.

#### 1. Query Processing Architecture Diagram

```text
          [ High-Level SQL Query ]
                     │
                     ▼
     ┌───────────────────────────────┐
     │     1. Parser & Translator    │ ◀──── System Catalog / Data Dictionary
     └───────────────┬───────────────┘       (Schemas, Constraints, Privileges)
                     │
                     ▼  Relational Algebra Expression
     ┌───────────────────────────────┐
     │      2. Query Optimizer       │ ◀──── Database Statistics
     └───────────────┬───────────────┘       (Row Counts, Histograms, Indexes)
                     │
                     ▼  Lowest-Cost Execution Plan
     ┌───────────────────────────────┐
     │     3. Evaluation Engine      │ ◀───▶ Disk Storage (Data & Index Files)
     └───────────────┬───────────────┘
                     │
                     ▼
             [ Query Results ]
```

#### 2. Step-by-Step Explanation
* **Step 1: Parsing:**
  * The **Lexical Analyzer (Scanner)** breaks the SQL string into tokens (`SELECT`, `FROM`, table names, operators).
  * The **Syntax Parser** validates SQL grammar and builds a **Parse Tree**.
  * The **Semantic Analyzer** checks the **System Catalog** to verify that all referenced tables/columns exist, data types match, and the user has permission.
* **Step 2: Translation:**
  * Converts the validated parse tree into an internal **Relational Algebra expression** using operators like Selection ($\sigma$), Projection ($\pi$), and Join ($\bowtie$).
* **Step 3: Query Optimization:**
  * Applies **logical equivalence rules** (e.g., pushing `WHERE` selections down before joins to shrink intermediate results).
  * Generates multiple **physical execution plans** (choosing between Sequential Scan vs. Index Scan, Nested Loop vs. Hash Join vs. Merge Join).
  * Uses **cost-based estimation** (disk I/O + CPU cost from table statistics) to pick the cheapest execution plan.
* **Step 4: Execution (Evaluation):**
  * The **Evaluation Engine** executes the chosen physical operators step-by-step using buffer memory and disk storage, streaming the final rows back to the user.

---

### Q16. For `Student(student_id, name, marks, course_id)` and `Course(course_id, course_name)`, write SQL queries for the 5 tasks.

#### 1. Display each student with the course name
* Performs an `INNER JOIN` matching `Student.course_id` to `Course.course_id`.

```sql
SELECT s.student_id, s.name, c.course_name
FROM Student s
INNER JOIN Course c ON s.course_id = c.course_id;
```

#### 2. Find students scoring above the average marks
* Uses a non-correlated scalar subquery to compute the overall average marks once, then filters students scoring strictly higher.

```sql
SELECT student_id, name, marks
FROM Student
WHERE marks > (SELECT AVG(marks) FROM Student);
```

#### 3. Find the topper of each course using a correlated subquery
* For each student `s1`, the correlated inner query finds the `MAX(marks)` strictly within `s1.course_id`.

```sql
SELECT s1.student_id, s1.name, s1.course_id, s1.marks
FROM Student s1
WHERE s1.marks = (
    SELECT MAX(s2.marks)
    FROM Student s2
    WHERE s2.course_id = s1.course_id
);
```

#### 4. Count the students in each course
* Uses `LEFT JOIN` with `GROUP BY` and `COUNT(s.student_id)` so courses with 0 students also appear accurately with a count of `0`.

```sql
SELECT c.course_name, COUNT(s.student_id) AS student_count
FROM Course c
LEFT JOIN Student s ON c.course_id = s.course_id
GROUP BY c.course_name;
```

#### 5. List courses with no students
* Uses `LEFT JOIN` from `Course` to `Student` and filters where `s.student_id IS NULL`.

```sql
SELECT c.course_id, c.course_name
FROM Course c
LEFT JOIN Student s ON c.course_id = s.course_id
WHERE s.student_id IS NULL;
```

---

### Q17. Explain indexing in DBMS. Compare B-tree and hash indexes, and state when an index should not be used.

#### 1. Indexing in DBMS
* An **index** is a data structure built on one or more columns that maps search-key values to physical row pointers (disk block addresses).
* Without an index, the DBMS performs a slow $O(n)$ **Full Table Scan**; with an index, it locates rows directly in $O(\log n)$ or $O(1)$ time.
* **Index Types by Density:** *Dense Index* (entry for every row) vs. *Sparse Index* (entry per disk block).

#### 2. Comparison: B-Tree Index vs. Hash Index

| Feature | B-Tree Index (Default) | Hash Index |
| :--- | :--- | :--- |
| **Underlying Structure** | Balanced multi-way search tree. | Hash table (hash function maps key to bucket). |
| **Equality Queries (`=`)** | Fast: $O(\log n)$. | Very fast: $O(1)$ average. |
| **Range Queries (`<`, `>`, `BETWEEN`)** | **Supported** efficiently (leaf nodes are linked in sorted order). | **Not supported** (hashing destroys ordering). |
| **Sorting (`ORDER BY`) & `LIKE 'a%'`** | **Supported** directly. | **Not supported**. |
| **Composite Keys** | Supports leftmost prefix lookups. | Requires exact match on all indexed columns. |

#### 3. When an Index Should NOT Be Used
* **1. Small Tables:** Reading a few pages via Sequential Scan is faster than traversing an index plus fetching heap pages.
* **2. Write-Heavy Tables:** Tables with constant bulk `INSERT`/`UPDATE`/`DELETE` suffer heavy overhead because every index must be updated on every write.
* **3. Low-Cardinality Columns:** Columns with only 2–3 distinct values (e.g., `gender`, `is_active` boolean) return a huge percentage of the table, making index scans slower than sequential scans.
* **4. Columns Rarely Used in `WHERE`, `JOIN`, or `ORDER BY`:** Unused indexes waste disk space and RAM buffer cache with zero read benefit.

---

### Q18. Explain lock-based concurrency control, Two-Phase Locking (2PL) and Strict 2PL. How are deadlocks detected and prevented?

#### 1. Lock-Based Concurrency Control
* Transactions acquire locks from the **Lock Manager** before accessing data items:
  * **Shared Lock ($S$-lock):** Required for reading; multiple transactions can hold $S$-locks simultaneously.
  * **Exclusive Lock ($X$-lock):** Required for writing; blocks all other $S$- and $X$-locks until released.

#### 2. Two-Phase Locking (2PL)
* Guarantees **conflict serializability** by splitting every transaction into two strict phases:
  * **1. Growing Phase:** The transaction may acquire new locks, but **cannot release** any lock.
  * **2. Shrinking Phase:** Once the first lock is released, the transaction may release locks, but **cannot acquire** any new lock.
* **Limitation of Basic 2PL:** Can still suffer from **cascading rollbacks** if $T_1$ releases an $X$-lock early, $T_2$ reads it, and $T_1$ later aborts.

#### 3. Strict Two-Phase Locking (Strict 2PL)
* A stronger variant of 2PL where **all Exclusive ($X$) locks are held until the transaction either commits or aborts**.
* **Benefits:** Completely eliminates **dirty reads** and **cascading rollbacks**, ensuring recoverable and cascadeless schedules (used by most commercial DBMS).

#### 4. Deadlock Detection and Prevention
* **Deadlock Detection (Wait-for Graph):**
  * The DBMS periodically constructs a directed **Wait-for Graph** ($T_i \rightarrow T_j$ if $T_i$ waits for a lock held by $T_j$).
  * A **cycle** confirms a deadlock. Recovery selects a **victim** transaction (lowest rollback cost), aborts it, and releases its locks.
* **Deadlock Prevention (Timestamp-Based Schemes):**
  * **Wait-Die (Non-Preemptive):** Older transaction *waits* for younger; younger transaction *dies* (aborts) if requesting a lock held by older.
  * **Wound-Wait (Preemptive):** Older transaction *wounds* (forces abort of) younger; younger transaction *waits* for older.
  * **Lock Timeouts:** Automatically aborts any transaction waiting for a lock longer than a fixed threshold.

---

### Q19. Explain database clustering. Compare active-active and active-passive clusters, and describe failover.

#### 1. Database Clustering
* **Database Clustering** combines multiple physical or virtual database servers (**nodes**) into a single logical cluster to achieve **High Availability (HA)**, **fault tolerance**, and **load distribution**.
* Clients connect through a virtual IP or load balancer rather than directly to a single server.

#### 2. Comparison: Active-Active vs. Active-Passive Clusters

| Feature | Active-Active Cluster | Active-Passive Cluster |
| :--- | :--- | :--- |
| **Node Activity** | **All nodes** actively process read/write requests simultaneously. | **One Primary (Active)** node handles traffic; **Standby (Passive)** node stays on hot backup. |
| **Hardware Utilization** | 100% of server resources are utilized. | Standby server sits idle (or serves read-only queries). |
| **Write Conflicts** | Must resolve multi-master write conflicts. | No write conflicts (single writer). |
| **Failover Speed** | Instantaneous (remaining nodes absorb traffic). | Short switchover delay while promoting passive node. |
| **Complexity & Cost** | High synchronization complexity. | Simpler to configure and maintain. |

#### 3. Failover Process
* **Failover** is the automated recovery mechanism that keeps the database online when a primary node fails:
  1. **Heartbeat Monitoring:** Cluster nodes exchange periodic heartbeat signals every few seconds.
  2. **Failure Detection:** If the primary misses consecutive heartbeats (network outage, hardware crash), the cluster manager declares it dead (and uses **fencing/STONITH** to prevent split-brain).
  3. **Promotion:** The most up-to-date standby replica is automatically promoted to become the new Primary node.
  4. **Traffic Rerouting:** The load balancer or virtual IP redirects all client connections to the new Primary, restoring service with minimal downtime.

---

### Q20. Explain sharding strategies (range, hash and directory-based) with their advantages and challenges.

#### 1. What Is Sharding?
* **Sharding** is a distributed database architecture that horizontally splits a massive table across **multiple independent servers (shards)** using a **shard key**, enabling virtually unlimited horizontal scaling.

#### 2. Three Sharding Strategies
* **1. Range-Based Sharding:**
  * Assigns rows to shards based on continuous key ranges (e.g., `user_id` $1\text{--}1\text{M}$ on Shard 1, $1\text{M--}2\text{M}$ on Shard 2).
  * *Advantage:* Simple design; range queries (`BETWEEN`) hit only one or two shards.
  * *Challenge:* Prone to **hotspots** (e.g., newest users or dates hammer only the latest shard).
* **2. Hash-Based Sharding:**
  * Applies a hash function (`shard = hash(key) % N`) to assign rows to shards.
  * *Advantage:* Distributes data and write load **uniformly**, preventing hotspots.
  * *Challenge:* Range queries must scatter across **all** shards; adding/removing shards requires massive **resharding** (mitigated by *Consistent Hashing*).
* **3. Directory-Based (Lookup) Sharding:**
  * Uses a central **lookup service/table** that explicitly maps each shard key to its exact shard server.
  * *Advantage:* High flexibility—easy to add shards or move specific heavy tenants without changing hash formulas.
  * *Challenge:* The lookup table adds an extra network hop and can become a **single point of failure** or bottleneck.

#### 3. General Challenges of Sharding
* **Cross-Shard Joins:** Joining tables spread across different physical servers is slow and complex.
* **Distributed Transactions:** Maintaining ACID across multiple shards requires expensive Two-Phase Commit (2PC) or eventual consistency (Sagas).
* **Operational Overhead:** Backups, schema migrations, and shard rebalancing are far more complex than on a single server.

---

### Q21. Consider `Employees(employee_id, employee_name, department_id, salary)`: answer the 3 parts.

#### 1. Retrieve employees whose salary is greater than 30,000

```sql
SELECT employee_id, employee_name, department_id, salary
FROM Employees
WHERE salary > 30000;
```

#### 2. Display employees department-wise in descending order of salary

```sql
SELECT employee_id, employee_name, department_id, salary
FROM Employees
ORDER BY department_id ASC, salary DESC;
```

#### 3. How Query Optimization Improves Execution of These Queries
* **1. B-Tree Index on `salary` (For Query 1):**
  * Without an index, the DBMS runs a full **Sequential Scan** over all rows.
  * Creating `CREATE INDEX idx_emp_salary ON Employees(salary);` allows the optimizer to perform a fast **Index Range Scan** jumping straight to values $> 30000$.
* **2. Composite Index on `(department_id, salary DESC)` (For Query 2):**
  * Sorting millions of rows in RAM or temp disk (`External Merge Sort`) is very expensive.
  * Creating `CREATE INDEX idx_dept_sal ON Employees(department_id ASC, salary DESC);` stores entries **already in the exact requested sort order**, allowing the optimizer to skip the `Sort` step completely.
* **3. Covering Index & Column Projection:**
  * Selecting only required columns instead of `SELECT *` reduces I/O bandwidth and enables **Index-Only Scans** if all selected columns are included.
* **4. Updated Statistics (`ANALYZE`):**
  * Keeping table statistics fresh ensures the cost-based optimizer accurately estimates selectivity (e.g., choosing Seq Scan if 90% of employees earn $> 30,000$, or Index Scan if only 5% do).

---

### Q22. Explain the different types of constraints supported by PostgreSQL (PRIMARY KEY, FOREIGN KEY, UNIQUE, NOT NULL and CHECK) with suitable SQL examples. Also explain why constraints are important for maintaining data integrity.

#### 1. Five Core PostgreSQL Constraints (Combined SQL Example)

```sql
CREATE TABLE Departments (
    dept_id   SERIAL PRIMARY KEY,
    dept_name VARCHAR(50) UNIQUE NOT NULL
);

CREATE TABLE Employees (
    emp_id    SERIAL PRIMARY KEY,                          -- 1. PRIMARY KEY
    email     VARCHAR(100) UNIQUE NOT NULL,                -- 2. UNIQUE & 3. NOT NULL
    salary    NUMERIC(10, 2) CHECK (salary > 0),           -- 4. CHECK
    dept_id   INT REFERENCES Departments(dept_id)          -- 5. FOREIGN KEY
              ON DELETE RESTRICT
);
```

* **1. `PRIMARY KEY`:** Uniquely identifies every row in a table; automatically combines `UNIQUE` and `NOT NULL`. Only one allowed per table.
* **2. `FOREIGN KEY` (`REFERENCES`):** Ensures that values in the child column match an existing primary/unique key in the parent table, preventing orphan records. Supports actions like `ON DELETE CASCADE` or `RESTRICT`.
* **3. `UNIQUE`:** Guarantees all non-null values in a column (or group of columns) are distinct (e.g., no two employees can share an `email`).
* **4. `NOT NULL`:** Ensures a mandatory column cannot store missing (`NULL`) values.
* **5. `CHECK`:** Enforces a custom Boolean domain condition on every inserted or updated row (e.g., `CHECK (salary > 0)` or `CHECK (age >= 18)`).

#### 2. Why Constraints Are Important for Data Integrity
* **1. Entity Integrity:** `PRIMARY KEY` ensures every record is uniquely identifiable with no duplicate or null IDs.
* **2. Referential Integrity:** `FOREIGN KEY` guarantees relationships between tables never break (no employee pointing to a non-existent department).
* **3. Domain Integrity:** `CHECK` and `NOT NULL` prevent invalid business values (negative salaries, empty emails).
* **4. Database-Level Defense:** Even if multiple backend services, admin scripts, or buggy apps write to the DB, constraints enforce rules uniformly at the storage layer.

---

### Q23. Explain the SQL isolation levels and state which concurrency problems each level prevents.

#### 1. Purpose of SQL Isolation Levels
* Strict isolation maximizes data consistency but reduces concurrency (more blocking/retries).
* The SQL standard defines **four isolation levels** so developers can choose the right balance between consistency and throughput.

#### 2. The Four SQL Isolation Levels
* **1. `READ UNCOMMITTED` (Lowest Isolation):**
  * A transaction can read uncommitted changes made by other active transactions.
  * *Prevents:* **None** of the three anomalies (Dirty Reads, Non-Repeatable Reads, and Phantom Reads can all occur). *(Note: PostgreSQL treats `READ UNCOMMITTED` as `READ COMMITTED`.)*
* **2. `READ COMMITTED` (Default in PostgreSQL & Oracle):**
  * Every statement only sees data that was **committed** before that statement began.
  * *Prevents:* **Dirty Reads**.
  * *Still Possible:* Non-Repeatable Reads and Phantom Reads.
* **3. `REPEATABLE READ` (Default in MySQL InnoDB):**
  * A transaction sees a consistent snapshot taken at the start of the transaction; re-reading the same row always returns the same values.
  * *Prevents:* **Dirty Reads** and **Non-Repeatable Reads**.
  * *Phantom Reads:* Possible in the SQL standard, though **PostgreSQL's MVCC snapshot also prevents Phantom Reads** at this level.
* **4. `SERIALIZABLE` (Strictest Isolation):**
  * Guarantees that concurrent transactions produce the exact same result as if they executed one after another serially.
  * *Prevents:* **Dirty Reads, Non-Repeatable Reads, Phantom Reads**, and **Write Skew** (highest overhead; may abort conflicting transactions with serialization errors).

#### 3. Summary Comparison Table

| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read |
| :--- | :--- | :--- | :--- |
| **Read Uncommitted** | Possible | Possible | Possible |
| **Read Committed** | **Prevented** | Possible | Possible |
| **Repeatable Read** | **Prevented** | **Prevented** | Possible *(Prevented in PostgreSQL)* |
| **Serializable** | **Prevented** | **Prevented** | **Prevented** |

---

### Q24. Explain database clustering and its working with a suitable real-world example. Also describe the role of replication, load balancing and failover in database clustering.

#### 1. Database Clustering & How It Works
* **Database Clustering** connects multiple database servers (**nodes**) into a unified system so that applications interact with one logical database while gaining high availability and high throughput.
* Typically arranged as a **Primary–Replica** cluster (one primary handles writes; multiple replicas handle reads) or a **Multi-Master** cluster.

```text
   [ Millions of Users ]
             │
             ▼
    ┌─────────────────┐
    │  Load Balancer  │ (Routes Writes -> Primary, Reads -> Replicas)
    └────┬───────┬────┘
   Writes│       │Reads
         ▼       ▼
   ┌─────────┐  ┌──────────┐  ┌──────────┐
   │ Primary │─▶│ Replica 1│  │ Replica 2│  (Continuous WAL Replication)
   └─────────┘  └──────────┘  └──────────┘
```

#### 2. Real-World Example (E-Commerce Flash Sale — Amazon / Flipkart)
* During a festive sale, 95% of traffic is users browsing products (`SELECT`) while 5% is placing orders (`INSERT`/`UPDATE`).
* A single database server would crash under the CPU/connection load.
* A database cluster routes all checkout writes to the **Primary** node and spreads millions of product-browsing reads across **5 Read Replicas**, keeping the site fast and online.

#### 3. Role of the Three Core Pillars
* **1. Replication:**
  * Continuously copies changes (e.g., via **WAL Streaming** in PostgreSQL) from the Primary to all Replica nodes so every node holds an up-to-date copy of the data.
  * *Synchronous replication* guarantees zero data loss; *asynchronous replication* minimizes write latency.
* **2. Load Balancing:**
  * A proxy/load balancer (e.g., HAProxy, PgBouncer) inspects incoming traffic and distributes `SELECT` queries evenly across healthy replicas while directing write queries to the Primary, preventing any single node from overloading.
* **3. Failover:**
  * Automated health checks monitor the Primary via heartbeats. If the Primary fails due to hardware crash or outage, failover automatically promotes the freshest Replica to Primary and updates routing—achieving **99.99% uptime**.

---

### Q25. Consider `Employees(employee_id, employee_name, department_id, salary)`: answer the 3 parts.

#### 1. Calculate the average salary of each department
* Groups all rows by `department_id` and calculates `AVG(salary)` for each group.

```sql
SELECT department_id, AVG(salary) AS avg_salary
FROM Employees
GROUP BY department_id;
```

#### 2. Retrieve employees whose salary is greater than the average salary of their respective departments
* Uses a **correlated subquery** so each employee's salary is compared against the average of *their own* department.

```sql
SELECT e1.employee_id, e1.employee_name, e1.department_id, e1.salary
FROM Employees e1
WHERE e1.salary > (
    SELECT AVG(e2.salary)
    FROM Employees e2
    WHERE e2.department_id = e1.department_id
);
```

#### 3. Step-by-Step Explanation of How the Correlated Subquery Works
* **1. Outer Row Selection:** The outer query scans the `Employees` table (aliased as `e1`) and picks the first row—say, `(emp_id = 1, name = 'Riya', department_id = 10, salary = 65000)`.
* **2. Passing Correlation Value:** It passes `e1.department_id` (`10`) into the inner subquery's `WHERE e2.department_id = 10` clause.
* **3. Inner Evaluation:** The inner query calculates `AVG(e2.salary)` **strictly for department 10** (say, `55000`).
* **4. Outer Comparison:** The outer `WHERE` checks `65000 > 55000` (`TRUE`), so Riya is included in the final output.
* **5. Row-by-Row Repetition:** The outer query advances to the next employee (`e1`), passes their `department_id` into the inner query, re-evaluates the department average, and repeats until every row in `Employees` has been checked.

---

### Q26. What is Concurrency control in DBMS? Explain shared locks and exclusive locks with suitable examples. Also describe how locking helps maintain data consistency.

#### 1. What Is Concurrency Control?
* **Concurrency Control** is the DBMS subsystem that coordinates **multiple simultaneous transactions** accessing shared data so that they execute safely without corrupting the database.
* Without concurrency control, simultaneous operations cause anomalies like **lost updates**, **dirty reads**, and **inconsistent retrievals**.

#### 2. Shared Locks ($S$-Lock) & Exclusive Locks ($X$-Lock)
* **1. Shared Lock ($S$-Lock / Read Lock):**
  * Acquired when a transaction only needs to **read** a data item.
  * **Multiple** transactions can hold $S$-locks on the same item at the same time, but no transaction can write to it while an $S$-lock is held.
  * *Example:* 50 passengers simultaneously checking the remaining seats on an IRCTC train (`SELECT seats FROM Trains WHERE id = 123`) all hold $S$-locks concurrently without blocking each other.
* **2. Exclusive Lock ($X$-Lock / Write Lock):**
  * Acquired when a transaction needs to **modify** (`INSERT`, `UPDATE`, `DELETE`) a data item.
  * Strictly **one** transaction can hold an $X$-lock on an item; all other $S$- and $X$-lock requests must wait until the lock is released.
  * *Example:* When Passenger A books the last seat (`UPDATE Trains SET seats = seats - 1 WHERE id = 123`), Passenger A acquires an **$X$-lock** on that row so Passenger B cannot read or book that same seat at the exact same instant.

#### 3. Lock Compatibility Matrix

| Requested \ Held | Shared ($S$) | Exclusive ($X$) |
| :--- | :---: | :---: |
| **Shared ($S$)** | Compatible (Granted) | Incompatible (Wait) |
| **Exclusive ($X$)** | Incompatible (Wait) | Incompatible (Wait) |

#### 4. How Locking Maintains Data Consistency
* **Prevents Conflicting Access:** Enforcing the compatibility matrix stops two transactions from overwriting each other's updates (**no lost updates**) and stops readers from viewing half-finished writes (**no dirty reads**).
* **Guarantees Serializability:** By following **Strict Two-Phase Locking (Strict 2PL)**—acquiring locks before access and holding all $X$-locks until `COMMIT` or `ROLLBACK`—the DBMS ensures that concurrent transactions leave the database in the exact same consistent state as if they had run strictly one at a time.