# DBMS Theory Question Bank — Complete Solved Guide

*(Contains all **40 Section B (3-Mark)** questions and all **26 Section C (6-Mark)** questions in a single file, structured with clear points, tables, diagrams, and SQL queries for exam writing.)*

---

## Section B: 3-Mark Questions (Q1–Q40)

### **Q1.** Define entity, attribute and relationship in the ER model.

**Answer:**
1. **Entity:**
   * A real-world object, person, place, or concept with an independent existence that can be uniquely identified (e.g., `Student`, `Course`, `Doctor`).
   * Represented by a **rectangle** in an ER diagram.
2. **Attribute:**
   * A property or characteristic that describes an entity (e.g., `roll_no`, `name`, `age` for `Student`).
   * Represented by an **oval (ellipse)** connected to its entity.
3. **Relationship:**
   * A meaningful association between two or more entities (e.g., `Student` **enrolls in** `Course`).
   * Represented by a **diamond** in an ER diagram.

---

### **Q2.** Differentiate between a strong entity and a weak entity.

**Answer:**

| Feature | Strong Entity | Weak Entity |
| :--- | :--- | :--- |
| **Primary Key** | Has its own unique primary key. | Does **not** have a sufficient primary key; has a partial key (discriminator). |
| **Existence Dependency** | Exists independently of any other entity. | Depends on a strong (owner) entity for its existence. |
| **ER Notation** | Represented by a **single rectangle**. | Represented by a **double rectangle** (with a double diamond identifying relationship). |
| **Example** | `Employee`, `Book`, `Department`. | `Dependent` (depends on `Employee`), `BookCopy` (depends on `Book`). |

---

### **Q3.** Differentiate between DELETE, TRUNCATE and DROP.

**Answer:**

| Feature | `DELETE` | `TRUNCATE` | `DROP` |
| :--- | :--- | :--- | :--- |
| **Command Type** | DML (Data Manipulation Language). | DDL (Data Definition Language). | DDL (Data Definition Language). |
| **Scope** | Removes specific rows (supports `WHERE` clause) or all rows. | Removes **all rows** at once (no `WHERE` clause). | Removes **all rows AND the table structure/schema** completely. |
| **Rollback** | Can be rolled back inside a transaction. | Typically faster; in PostgreSQL can be rolled back in a transaction (not in many older DBMS). | Permanently removes the table definition from the database. |
| **Speed & Logging** | Slower; logs each row deletion individually. | Very fast; deallocates data pages directly. | Very fast; drops metadata and data. |

---

### **Q4.** Differentiate between the WHERE and HAVING clauses.

**Answer:**

| Feature | `WHERE` Clause | `HAVING` Clause |
| :--- | :--- | :--- |
| **Filtering Stage** | Filters **individual rows** *before* grouping (`GROUP BY`). | Filters **grouped rows** *after* aggregation (`GROUP BY`). |
| **Aggregate Functions** | **Cannot** use aggregate functions (`SUM`, `AVG`, `COUNT`). | **Can** use aggregate functions directly (e.g., `HAVING COUNT(*) > 5`). |
| **SQL Statements** | Used with `SELECT`, `UPDATE`, and `DELETE`. | Used only with `SELECT` (normally alongside `GROUP BY`). |
| **Example** | `WHERE salary > 30000` | `HAVING AVG(salary) > 50000` |

---

### **Q5.** Differentiate between INNER JOIN and LEFT JOIN.

**Answer:**

| Feature | `INNER JOIN` | `LEFT JOIN` (Left Outer Join) |
| :--- | :--- | :--- |
| **Rows Returned** | Returns **only matching rows** that exist in both tables. | Returns **all rows from the left table** plus matching rows from the right table. |
| **Unmatched Rows** | Unmatched rows from both tables are **excluded**. | Unmatched rows from the left table are kept with **`NULL`** values for right-table columns. |
| **Use Case** | Listing employees who belong to a valid department. | Listing all departments, including those with zero employees. |

---

### **Q6.** What is normalization? Why is it needed?

**Answer:**
* **Definition:** **Normalization** is the systematic process of organizing tables and columns in a relational database by decomposing large tables into smaller, well-structured tables to minimize **data redundancy** and eliminate **anomalies**.
* **Why Normalization Is Needed:**
  1. **Eliminates Data Redundancy:** Avoids storing the same information repeatedly in multiple rows.
  2. **Prevents Data Anomalies:** Eliminates **insertion**, **update**, and **deletion** anomalies so data stays consistent.
  3. **Improves Data Integrity:** Ensures each fact is stored in one authoritative place, making updates safer and faster.

---

### **Q7.** Define 2NF and 3NF.

**Answer:**
1. **Second Normal Form (2NF):**
   * A relation is in **2NF** if it is already in **1NF** and has **no partial dependency**—meaning every non-prime attribute must be **fully functionally dependent** on the entire candidate key (not just a proper subset of a composite key).
2. **Third Normal Form (3NF):**
   * A relation is in **3NF** if it is already in **2NF** and has **no transitive dependency**—meaning no non-prime attribute depends on another non-prime attribute (i.e., for every non-trivial FD $X \rightarrow Y$, either $X$ is a super key or $Y$ is a prime attribute).

---

### **Q8.** What is a functional dependency? Give an example.

**Answer:**
* **Definition:** A **Functional Dependency (FD)** is a constraint between two sets of attributes in a relation, denoted as $X \rightarrow Y$ ("$X$ functionally determines $Y$").
* It means that if two tuples (rows) have the same value for attribute(s) $X$, they **must** also have the same value for attribute(s) $Y$.
* **Example:** In `Student(roll_no, name, email, dept)`:
  * $\text{roll\_no} \rightarrow \text{name}$ (knowing a student's `roll_no` uniquely determines their `name`).
  * However, $\text{dept} \not\rightarrow \text{name}$ because many students can belong to the same department.

---

### **Q9.** Define the ACID properties.

**Answer:**
ACID is a set of four properties that guarantee reliable database transactions:
1. **Atomicity ("All or Nothing"):** Either every operation in a transaction succeeds and is saved, or none of them take effect (rolled back on failure).
2. **Consistency:** A transaction brings the database from one valid state to another, preserving all constraints, keys, and rules.
3. **Isolation:** Concurrent transactions execute independently without interfering with each other's intermediate uncommitted data.
4. **Durability:** Once a transaction is committed (`COMMIT`), its changes are permanently stored on disk and survive power loss or system crashes.

---

### **Q10.** What is an index? Differentiate between clustered and non-clustered indexes.

**Answer:**
* **Index:** A separate data structure (such as a B-tree) built on one or more table columns to speed up data retrieval (`SELECT`) without scanning the entire table.

| Feature | Clustered Index | Non-Clustered Index |
| :--- | :--- | :--- |
| **Physical Order** | Sorts and stores the actual **data rows** physically in index order. | Keeps a separate sorted structure with **pointers** to the actual table rows. |
| **Count per Table** | Only **one** clustered index per table. | **Multiple** non-clustered indexes allowed per table. |
| **Storage & Speed** | Faster for range scans; no extra lookup step. | Requires extra disk space and a pointer lookup to fetch row data. |

---

### **Q11.** State two disadvantages of creating too many indexes.

**Answer:**
1. **Slower Write Operations (`INSERT`, `UPDATE`, `DELETE`):**
   * Every time a row is inserted, updated, or deleted, the DBMS must also update **every index** associated with that table, adding significant CPU and I/O overhead.
2. **Increased Disk Space & Memory Usage:**
   * Each index is stored as a separate data structure on disk and consumes RAM buffer cache, reducing memory available for actual table data.

---

### **Q12.** Explain COMMIT, ROLLBACK and SAVEPOINT.

**Answer:**
These are **TCL (Transaction Control Language)** commands used to manage transactions:
1. **`COMMIT`:** Permanently saves all changes made by the current transaction to the database and ends the transaction.
2. **`ROLLBACK`:** Undoes all uncommitted changes made since the start of the transaction (or back to a specific savepoint), restoring the previous consistent state.
3. **`SAVEPOINT`:** Sets a named intermediate marker inside a transaction (e.g., `SAVEPOINT sp1;`) so you can partially roll back (`ROLLBACK TO sp1;`) without undoing the entire transaction.

---

### **Q13.** What is a transaction? Name its states.

**Answer:**
* **Transaction:** A logical unit of work consisting of one or more database operations (reads/writes) that must be executed as a single atomic unit (e.g., transferring money from Account A to Account B).
* **States of a Transaction:**
  1. **Active** (currently executing)
  2. **Partially Committed** (final statement executed, awaiting disk write)
  3. **Committed** (permanently saved)
  4. **Failed** (error detected, cannot proceed)
  5. **Aborted** (rolled back to original state)
  6. **Terminated** (transaction leaves the system)

---

### **Q14.** What is database clustering?

**Answer:**
* **Database Clustering** is the technique of connecting **multiple database servers (nodes)** together so they operate as a single unified database system.
* **Key Purposes:**
  1. **High Availability (HA):** If one node crashes, another node automatically takes over (**failover**) with minimal downtime.
  2. **Load Balancing & Scalability:** Incoming read/write traffic is distributed across multiple servers to handle high user loads smoothly.

---

### **Q15.** Differentiate between partitioning and sharding.

**Answer:**

| Feature | Partitioning | Sharding |
| :--- | :--- | :--- |
| **Server Location** | Splits a large table into smaller pieces within a **single database server**. | Horizontally splits data across **multiple independent database servers** (nodes). |
| **Primary Goal** | Faster query performance and easier maintenance on one machine. | **Horizontal scaling** beyond the CPU/RAM/disk limits of a single server. |
| **Complexity** | Managed natively by the DBMS with simple SQL. | High complexity (cross-shard joins, distributed transactions, rebalancing). |

---

### **Q16.** What is a shard key? Why is its choice important?

**Answer:**
* **Shard Key:** A specific column (or set of columns) such as `user_id` or `region` used by the database to determine **which shard (server)** stores a given row.
* **Why Its Choice Is Important:**
  1. **Prevents Hotspots (Data Skew):** A poor shard key (like `country` when 90% of users are from one country) overloads one server while others sit idle.
  2. **Avoids Cross-Shard Queries:** Choosing a key frequently used in `WHERE` clauses ensures queries hit a single shard instead of scattering across all servers.

---

### **Q17.** Name the types of partitioning (range, list, hash) with one line each.

**Answer:**
1. **Range Partitioning:** Splits rows into partitions based on continuous value ranges of a key (e.g., splitting orders by `order_date` per year or month).
2. **List Partitioning:** Assigns rows to partitions based on explicit, discrete lists of values (e.g., grouping customers by `region` such as `'North'`, `'South'`, `'West'`).
3. **Hash Partitioning:** Applies a hash function to a partition key to distribute rows evenly across a fixed number of partitions when no natural range or list exists.

---

### **Q18.** What is PostgreSQL? Name two of its key features.

**Answer:**
* **PostgreSQL:** A powerful, open-source **Object-Relational Database Management System (ORDBMS)** known for strict SQL standards compliance, reliability, and extensibility.
* **Two Key Features:**
  1. **MVCC (Multi-Version Concurrency Control):** Allows concurrent readers and writers to work without blocking each other, ensuring high throughput and ACID compliance.
  2. **Rich Data Types & Extensibility:** Supports `JSONB`, arrays, UUIDs, full-text search, and powerful extensions like `PostGIS` (geospatial) and `pgvector`.

---

### **Q19.** State the purpose of VACUUM in PostgreSQL.

**Answer:**
* Because PostgreSQL uses **MVCC**, `UPDATE` and `DELETE` commands do not immediately erase old rows; instead, they mark them as **dead tuples**.
* **Purpose of `VACUUM`:**
  1. **Reclaims Storage Space:** Marks space occupied by dead tuples as reusable for new inserts/updates, preventing table bloat.
  2. **Prevents Transaction ID Wraparound:** Freezes old transaction IDs to keep the database healthy and updates visibility maps for faster Index-Only Scans.

---

### **Q20.** Differentiate between JSON and JSONB in PostgreSQL.

**Answer:**

| Feature | `JSON` | `JSONB` (JSON Binary) |
| :--- | :--- | :--- |
| **Storage Format** | Stored as an **exact copy of the input text**. | Stored in a **decomposed binary format**. |
| **Write vs. Read Speed** | Faster to insert (no parsing), slower to query (reparsed every time). | Slightly slower to insert, **much faster to query**. |
| **Indexing Support** | Does **not** support GIN indexing. | Supports **GIN indexes** for fast key/value lookups. |
| **Formatting / Keys** | Preserves whitespace, key order, and duplicate keys. | Strips whitespace, removes duplicate keys (keeps last). |

---

### **Q21.** Name four index types supported by PostgreSQL.

**Answer:**
1. **B-tree (Default):** Best for equality (`=`) and range queries (`<`, `>`, `BETWEEN`, `ORDER BY`).
2. **Hash:** Optimized strictly for simple equality (`=`) comparisons.
3. **GIN (Generalized Inverted Index):** Best for composite values like `JSONB`, arrays, and full-text search.
4. **BRIN (Block Range Index):** Very small index ideal for massive, naturally ordered tables (e.g., time-series logs). *(Also: GiST, SP-GiST.)*

---

### **Q22.** State the purpose of EXPLAIN ANALYZE in PostgreSQL.

**Answer:**
* `EXPLAIN` shows the **estimated execution plan** (scans, joins, estimated cost) chosen by the query planner without running the query.
* **`EXPLAIN ANALYZE`** actually **executes the query** and displays both the **estimated plan** and the **real runtime statistics** (actual execution time in milliseconds, actual rows returned, and loops).
* It is the primary tool for diagnosing slow queries and verifying whether indexes are being used effectively.

---

### **Q23.** Define microservices architecture.

**Answer:**
* **Microservices Architecture** is an architectural style that structures an application as a collection of **small, loosely coupled, independently deployable services**, each organized around a specific business capability (e.g., `User Service`, `Order Service`, `Payment Service`).
* Each service owns its own **private database** (Database-per-Service) and communicates with other services over lightweight APIs (REST/gRPC) or asynchronous message brokers (Kafka/RabbitMQ).

---

### **Q24.** What is the role of an API gateway?

**Answer:**
* An **API Gateway** acts as a **single entry point** between external clients (web/mobile apps) and internal microservices.
* **Key Responsibilities:**
  1. **Request Routing:** Forwards client requests to the appropriate backend microservice.
  2. **Cross-Cutting Concerns:** Centralizes authentication/JWT validation, rate limiting, SSL termination, logging, and response aggregation.

---

### **Q25.** Give two differences between monolithic and microservices architecture.

**Answer:**

| Feature | Monolithic Architecture | Microservices Architecture |
| :--- | :--- | :--- |
| **Deployment & Structure** | Built and deployed as a **single unified codebase** and unit. | Split into **multiple independent services** deployed separately. |
| **Scaling** | Must scale the **entire application** even if only one module has high traffic. | Scales **individual services** independently based on demand. |
| **Fault Isolation** | A bug/crash in one module can bring down the whole application. | Failures are isolated to a single service. |

---

### **Q26.** Differentiate between a super key and a candidate key.

**Answer:**
* **Super Key:** Any set of one or more attributes that can **uniquely identify** a tuple in a relation. It may contain extra, unnecessary attributes (e.g., `{roll_no}`, `{roll_no, name}`).
* **Candidate Key:** A **minimal super key**—meaning no proper subset of it can uniquely identify a tuple (e.g., `{roll_no}` or `{email}`). Every candidate key is a super key, but not every super key is a candidate key.

---

### **Q27.** Differentiate between a primary key and a foreign key.

**Answer:**

| Feature | Primary Key | Foreign Key |
| :--- | :--- | :--- |
| **Purpose** | Uniquely identifies each row in its **own** table. | Links two tables and enforces **referential integrity**. |
| **NULL & Duplicates** | Cannot contain `NULL` or duplicate values. | Can contain `NULL` and duplicate values. |
| **Count per Table** | Only **one** primary key per table. | A table can have **multiple** foreign keys. |

---

### **Q28.** What is cardinality in the ER model? Name its types.

**Answer:**
* **Cardinality (Mapping Cardinality):** Specifies the **maximum number of entity instances** in one entity set that can be associated with an entity instance in another entity set via a relationship.
* **Four Types of Cardinality:**
  1. **One-to-One ($1:1$):** e.g., One `Person` has one `Passport`.
  2. **One-to-Many ($1:N$):** e.g., One `Department` has many `Employees`.
  3. **Many-to-One ($N:1$):** e.g., Many `Students` belong to one `College`.
  4. **Many-to-Many ($M:N$):** e.g., Many `Students` enroll in many `Courses`.

---

### **Q29.** What is a partial dependency? Give an example.

**Answer:**
* **Definition:** A **partial dependency** occurs when a **non-prime attribute** is functionally dependent on only a **proper subset** of a composite candidate key, rather than the whole key. (Violates **2NF**.)
* **Example:** In `Enrollment(student_id, course_id, student_name, grade)`, the composite primary key is `{student_id, course_id}`.
  * $\text{student\_id} \rightarrow \text{student\_name}$ is a **partial dependency** because `student_name` depends only on `student_id`, not on `course_id`.

---

### **Q30.** What is a transitive dependency? Give an example.

**Answer:**
* **Definition:** A **transitive dependency** occurs when a non-prime attribute depends indirectly on a candidate key through another non-prime attribute: if $A \rightarrow B$ and $B \rightarrow C$ (where $B$ is not a candidate key), then $A \rightarrow C$ is a transitive dependency. (Violates **3NF**.)
* **Example:** In `Employee(emp_id, dept_id, dept_name)`:
  * $\text{emp\_id} \rightarrow \text{dept\_id}$ and $\text{dept\_id} \rightarrow \text{dept\_name}$.
  * Thus $\text{emp\_id} \rightarrow \text{dept\_name}$ is a transitive dependency.

---

### **Q31.** State the condition for BCNF. How does it differ from 3NF?

**Answer:**
* **BCNF (Boyce-Codd Normal Form) Condition:** A relation is in BCNF if for **every non-trivial functional dependency** $X \rightarrow Y$, the determinant **$X$ must be a super key**.
* **Difference from 3NF:**
  * **3NF** allows a dependency $X \rightarrow Y$ where $X$ is *not* a super key **if $Y$ is a prime attribute** (part of a candidate key).
  * **BCNF** is stricter and removes this exception—**every** determinant $X$ must be a super key, eliminating anomalies caused by overlapping candidate keys.

---

### **Q32.** What is a lossless-join decomposition?

**Answer:**
* A decomposition of relation $R$ into $R_1$ and $R_2$ is **lossless-join** if joining them back using a natural join ($R_1 \bowtie R_2$) reproduces the **exact original relation $R$** with no extra (**spurious**) tuples and no lost data.
* **Condition:** $R_1 \cap R_2$ must be a **super key** of either $R_1$ or $R_2$ (i.e., $(R_1 \cap R_2) \rightarrow R_1$ or $(R_1 \cap R_2) \rightarrow R_2$).

---

### **Q33.** What is dependency preservation in decomposition?

**Answer:**
* A decomposition of relation $R$ into $R_1, R_2, \dots, R_n$ is **dependency-preserving** if **every functional dependency** in the original set $F$ can be checked and enforced locally within at least one decomposed table—without having to perform an expensive **JOIN** across multiple tables.
* Mathematically: $(F_1 \cup F_2 \cup \dots \cup F_n)^+ = F^+$.

---

### **Q34.** List the steps of query processing.

**Answer:**
1. **Parsing and Translation:** Checks SQL syntax/semantics against the system catalog and translates the SQL query into an internal **relational algebra expression**.
2. **Query Optimization:** Generates multiple equivalent execution plans, estimates their costs (I/O, CPU), and selects the **lowest-cost execution plan**.
3. **Evaluation / Execution:** The query execution engine executes the chosen plan against the database files/indexes and returns the final result set to the user.

---

### **Q35.** What is query optimization? Why is it needed?

**Answer:**
* **Query Optimization:** The process by which the DBMS query optimizer analyzes different ways to execute a SQL query (join orders, index scans vs. sequential scans) and chooses the **most efficient, lowest-cost execution plan**.
* **Why It Is Needed:**
  1. SQL is **declarative** (users specify *what* they want, not *how* to fetch it).
  2. The difference between a bad plan (full table scan) and an optimal plan (index scan) can be **seconds vs. milliseconds**, saving CPU, disk I/O, and memory.

---

### **Q36.** What is a correlated subquery? Give an example.

**Answer:**
* **Definition:** A **correlated subquery** is an inner query that **references one or more columns from the outer query**.
* Because of this dependency, it cannot execute independently; it is re-evaluated **once for every row** processed by the outer query.
* **Example (Employees earning above their own department's average):**
  ```sql
  SELECT name, salary FROM Employee e1
  WHERE salary > (
    SELECT AVG(salary) FROM Employee e2
    WHERE e2.dept_id = e1.dept_id
  );
  ```

---

### **Q37.** Differentiate between the IN and EXISTS operators.

**Answer:**

| Feature | `IN` Operator | `EXISTS` Operator |
| :--- | :--- | :--- |
| **Evaluation** | Evaluates the inner subquery first and compares values against the returned list. | Checks for the **existence of at least one row** (returns `TRUE`/`FALSE`) and stops immediately on the first match. |
| **NULL Handling** | Can behave unexpectedly with `NOT IN` if the subquery returns `NULL`. | Safely handles `NULL` values in `NOT EXISTS`. |
| **Performance** | Best when the inner subquery returns a **small** result set. | Faster when the inner subquery returns a **large** result set (especially with an index). |

---

### **Q38.** What is a composite index? When is it useful?

**Answer:**
* **Composite Index (Multi-Column Index):** An index created on **two or more columns** of a table together, e.g.:
  ```sql
  CREATE INDEX idx_dept_salary ON Employees(department_id, salary);
  ```
* **When It Is Useful:**
  * Useful when queries frequently filter or sort by **multiple columns together** (e.g., `WHERE department_id = 5 AND salary > 50000`).
  * Follows the **leftmost prefix rule**: it accelerates queries filtering on `department_id` alone or `(department_id, salary)` together.

---

### **Q39.** What is a deadlock? State one method to handle it.

**Answer:**
* **Deadlock:** A situation where two or more concurrent transactions are **indefinitely waiting** for each other to release locks (e.g., $T_1$ holds Lock A and waits for Lock B, while $T_2$ holds Lock B and waits for Lock A).
* **One Method to Handle Deadlocks:**
  * **Deadlock Detection & Recovery (Wait-for Graph):** The DBMS periodically builds a wait-for graph; if a **cycle** is detected, it selects one transaction as a **victim**, rolls it back, and releases its locks so the other transaction can proceed. *(Other methods: Timeouts, Wait-Die / Wound-Wait prevention.)*

---

### **Q40.** Differentiate between a shared lock and an exclusive lock.

**Answer:**

| Feature | Shared Lock ($S$-Lock / Read Lock) | Exclusive Lock ($X$-Lock / Write Lock) |
| :--- | :--- | :--- |
| **Operations Allowed** | Allows **reading** (`SELECT`) only. | Allows both **reading and writing** (`INSERT`, `UPDATE`, `DELETE`). |
| **Concurrency** | **Multiple** transactions can hold an $S$-lock on the same item simultaneously. | Only **one** transaction can hold an $X$-lock; blocks all other $S$- and $X$-locks. |
| **Compatibility** | Compatible with other $S$-locks; incompatible with $X$-locks. | Incompatible with both $S$- and $X$-locks. |

---
---

## Section C: 6-Mark Questions (Q1–Q26)

### **Q1.** Explain the components of the ER model with notations. Draw an ER diagram for a Hospital Management System.

**Answer:**

#### 1. Components of the ER Model & Notations
* **Strong Entity:** `[ Rectangle ]` — Independent object (e.g., `Patient`, `Doctor`).
* **Weak Entity:** `[[ Double Rectangle ]]` — Depends on a strong entity (e.g., `Bill` or `MedicalRecord`).
* **Attributes:** `( Oval )` — Properties of an entity:
  * *Key Attribute:* Underlined oval (e.g., `patient_id`).
  * *Multivalued Attribute:* Double oval (e.g., `phone_numbers`).
  * *Derived Attribute:* Dashed oval (e.g., `age` derived from `dob`).
* **Relationship:** `< Diamond >` — Association between entities (e.g., `Treats`, `Assigned_To`).
* **Cardinality:** $1:1$, $1:N$, $M:N$ written on connecting lines.

#### 2. ER Diagram: Hospital Management System
```text
 (doctor_id)  (name)  (specialty)            (patient_id)  (name)  ((phone))
      \         |        /                        \          |        /
     ┌────────────────────┐    M              N   ┌────────────────────┐
     │       DOCTOR       ├───────< TREATS >──────┤      PATIENT       │
     └────────────────────┘    (date, diagnosis)  └─────────┬──────────┘
                                                            │ 1
                                                            │
                                                       < ADMITTED >
                                                            │ 1
                                                  ┌─────────┴──────────┐
                                                  │        ROOM        │
                                                  └────────────────────┘
                                                   /                  \
                                              (room_no)           (room_type)
```
* **Relationships:**
  * `DOCTOR` — `TREATS` — `PATIENT` ($M:N$, with relationship attributes `date` and `diagnosis`).
  * `PATIENT` — `ADMITTED` — `ROOM` ($N:1$ or $1:1$ per active bed).

---

### **Q2.** For the schema `Employee(emp_id, name, salary, dept_id)` and `Department(dept_id, dept_name)`, write SQL queries for the 5 tasks.

**Answer:**

**1. List employees with department names:**
```sql
SELECT e.emp_id, e.name, d.dept_name
FROM Employee e
INNER JOIN Department d ON e.dept_id = d.dept_id;
```

**2. Find the department-wise average salary:**
```sql
SELECT d.dept_name, AVG(e.salary) AS avg_salary
FROM Department d
INNER JOIN Employee e ON d.dept_id = e.dept_id
GROUP BY d.dept_name;
```

**3. Show departments having more than 5 employees:**
```sql
SELECT d.dept_name, COUNT(e.emp_id) AS emp_count
FROM Department d
INNER JOIN Employee e ON d.dept_id = e.dept_id
GROUP BY d.dept_name
HAVING COUNT(e.emp_id) > 5;
```

**4. Find the second highest salary:**
```sql
SELECT MAX(salary) AS second_highest_salary
FROM Employee
WHERE salary < (SELECT MAX(salary) FROM Employee);
```

**5. List departments with no employees:**
```sql
SELECT d.dept_id, d.dept_name
FROM Department d
LEFT JOIN Employee e ON d.dept_id = e.dept_id
WHERE e.emp_id IS NULL;
```

---

### **Q3.** Explain the different types of SQL joins (INNER, LEFT, RIGHT, FULL, CROSS, SELF) and subqueries (correlated and non-correlated) with examples.

**Answer:**

#### 1. Types of SQL Joins
1. **`INNER JOIN`:** Returns only rows with matching keys in both tables.
   ```sql
   SELECT e.name, d.dept_name FROM Employee e INNER JOIN Department d ON e.dept_id = d.dept_id;
   ```
2. **`LEFT JOIN`:** Returns all rows from the left table and matched rows from the right (`NULL` if no match).
   ```sql
   SELECT d.dept_name, e.name FROM Department d LEFT JOIN Employee e ON d.dept_id = e.dept_id;
   ```
3. **`RIGHT JOIN`:** Returns all rows from the right table and matched rows from the left.
4. **`FULL OUTER JOIN`:** Returns all rows from both tables, placing `NULL` wherever a match is missing.
5. **`CROSS JOIN`:** Produces the Cartesian product (every row of Table A paired with every row of Table B).
   ```sql
   SELECT s.size, c.color FROM Sizes s CROSS JOIN Colors c;
   ```
6. **`SELF JOIN`:** Joins a table to itself (e.g., finding each employee's manager):
   ```sql
   SELECT e.name AS emp, m.name AS manager FROM Employee e LEFT JOIN Employee m ON e.manager_id = m.emp_id;
   ```

#### 2. Types of Subqueries
1. **Non-Correlated Subquery:** Inner query executes **once** independently and passes its result to the outer query.
   ```sql
   SELECT name FROM Employee WHERE salary > (SELECT AVG(salary) FROM Employee);
   ```
2. **Correlated Subquery:** Inner query references a column from the outer query and runs **once per outer row**.
   ```sql
   SELECT name FROM Employee e1
   WHERE salary > (SELECT AVG(salary) FROM Employee e2 WHERE e2.dept_id = e1.dept_id);
   ```

---

### **Q4.** Explain 1NF, 2NF, 3NF and BCNF with a suitable example, showing the decomposition at each step.

**Answer:**

Consider an unnormalized table:
`StudentCourse(student_id, student_name, courses, dept_id, dept_name)` where `courses` holds `"DBMS, OS"`.

#### 1. First Normal Form (1NF) — Atomic Values
* **Rule:** Eliminate repeating groups and multi-valued attributes; every cell must hold a single atomic value.
* **Decomposition:** Split `"DBMS, OS"` into separate rows:
  `SC_1NF(student_id, course_id, student_name, dept_id, dept_name)` with Composite PK `{student_id, course_id}`.

#### 2. Second Normal Form (2NF) — Remove Partial Dependencies
* **Rule:** Must be in 1NF and every non-prime attribute must depend on the **full** composite key.
* **Problem:** `student_name`, `dept_id`, `dept_name` depend only on `student_id` (partial dependency).
* **Decomposition:**
  * `Student(student_id, student_name, dept_id, dept_name)` (PK: `student_id`)
  * `Enrollment(student_id, course_id)` (PK: `{student_id, course_id}`)

#### 3. Third Normal Form (3NF) — Remove Transitive Dependencies
* **Rule:** Must be in 2NF and have no non-prime attribute depending on another non-prime attribute.
* **Problem:** In `Student`, $\text{student\_id} \rightarrow \text{dept\_id} \rightarrow \text{dept\_name}$ (transitive dependency).
* **Decomposition:**
  * `Student(student_id, student_name, dept_id)` (PK: `student_id`, FK: `dept_id`)
  * `Department(dept_id, dept_name)` (PK: `dept_id`)
  * `Enrollment(student_id, course_id)`

#### 4. Boyce-Codd Normal Form (BCNF) — Every Determinant Is a Super Key
* **Rule:** For every non-trivial FD $X \rightarrow Y$, $X$ must be a super key.
* **Example:** Suppose in `CourseInstructor(student_id, subject, professor)` each professor teaches only one subject ($\text{professor} \rightarrow \text{subject}$), while `{student_id, subject}` is the candidate key. It is in 3NF (since `subject` is prime) but **violates BCNF** because `professor` is not a super key.
* **BCNF Decomposition:**
  * `ProfSubject(professor, subject)` (PK: `professor`)
  * `StudentProf(student_id, professor)` (PK: `{student_id, professor}`)

---

### **Q5.** Explain functional dependencies and attribute closure. Find the candidate key of $R(A, B, C, D)$ with FDs $A \rightarrow B$, $B \rightarrow C$, $C \rightarrow D$. Also explain insertion, deletion and update anomalies.

**Answer:**

#### 1. Functional Dependency & Attribute Closure
* **Functional Dependency ($X \rightarrow Y$):** A constraint stating that attribute set $X$ uniquely determines attribute set $Y$.
* **Attribute Closure ($X^+$):** The set of **all attributes** that can be functionally determined from $X$ using the given set of FDs $F$. If $X^+ = R$ (all attributes of the relation) and $X$ is minimal, then $X$ is a **candidate key**.

#### 2. Finding the Candidate Key of $R(A, B, C, D)$
Given FDs: $A \rightarrow B$, $B \rightarrow C$, $C \rightarrow D$.
* Compute closure of $A$ ($A^+$):
  1. Start with $A^+ = \{A\}$
  2. Using $A \rightarrow B$: $A^+ = \{A, B\}$
  3. Using $B \rightarrow C$: $A^+ = \{A, B, C\}$
  4. Using $C \rightarrow D$: $A^+ = \{A, B, C, D\} = R$
* Since $A$ is a single attribute (minimal) and $A^+$ contains all attributes of $R$, **$A$ is the only candidate key** (note: $A$ never appears on the RHS of any FD, so no other single attribute can derive $A$).

#### 3. Database Anomalies (Caused by Redundancy)
1. **Insertion Anomaly:** Unable to insert new valid data because other unrelated data is missing (e.g., cannot add a new `Department` until at least one `Employee` is hired in it).
2. **Deletion Anomaly:** Deleting a record unintentionally deletes valuable unrelated information (e.g., deleting the last employee in a department erases the department's name and location).
3. **Update Anomaly:** Updating a duplicated fact in one row but missing other rows creates inconsistent data (e.g., changing a department's name in 2 of 50 employee rows).

---

### **Q6.** Explain the ACID properties in detail with a bank money-transfer example.

**Answer:**

Suppose Account **A** has ₹10,000 and Account **B** has ₹5,000. A transaction $T$ transfers **₹2,000** from A to B:
1. `Read(A); A = A - 2000; Write(A);` (A becomes ₹8,000)
2. `Read(B); B = B + 2000; Write(B);` (B becomes ₹7,000)
3. `COMMIT;`

1. **Atomicity (All or Nothing):**
   * If the system crashes after Step 1 (deducting ₹2,000 from A) before Step 2 (crediting B), ₹2,000 would vanish.
   * Atomicity ensures the DBMS **rolls back** Step 1 so A returns to ₹10,000. Managed by the **Transaction Recovery Manager** (using Write-Ahead Logging).
2. **Consistency:**
   * Before $T$: $A + B = ₹15,000$. After $T$: $A + B = ₹8,000 + ₹7,000 = ₹15,000$.
   * Consistency guarantees total balance and constraints (e.g., `balance >= 0`) remain valid before and after the transaction.
3. **Isolation:**
   * If another transaction $T_2$ checks the total balance while $T$ is halfway done (after Step 1), $T_2$ must **not** see the temporary sum of ₹13,000.
   * Isolation ensures $T_2$ sees either the state before $T$ or after $T$ commits. Managed by the **Concurrency Control Manager** (Locks / MVCC).
4. **Durability:**
   * Once `COMMIT` succeeds and the user sees "Transfer Complete", the new balances (₹8,000 and ₹7,000) are written permanently to non-volatile disk/WAL logs and will not be lost even if power fails one second later.

---

### **Q7.** Explain the states of a transaction with a state diagram. Describe the concurrency problems: lost update, dirty read, non-repeatable read and phantom read.

**Answer:**

#### 1. Transaction State Diagram
```text
                 ┌────────────────────┐
                 │ Partially Committed│ ──── Success ───▶ [ Committed ] ──┐
                 └─────────▲──────────┘                                   │
                           │ (Final op)                                   ▼
 [ Start ] ──▶ ┌───────────┴──────────┐                             [ Terminated ]
               │        Active        │                                   ▲
               └───────────┬──────────┘                                   │
                           │ (Error/Crash)                                │
                           ▼                                              │
                     ┌───────────┐                                        │
                     │  Failed   │ ──── Rollback ───▶ [ Aborted ] ────────┘
                     └───────────┘
```
* **Active:** Initial state while reading/writing.
* **Partially Committed:** Last statement executed; buffers flushing to disk.
* **Committed:** Permanently saved.
* **Failed:** Normal execution cannot proceed due to hardware/logic error.
* **Aborted:** Rolled back to original state before transaction began.

#### 2. Four Concurrency Problems
1. **Lost Update:** Two transactions read the same value (e.g., balance = 100) and both update it concurrently; the second write overwrites and **loses** the first update.
2. **Dirty Read:** Transaction $T_2$ reads uncommitted data modified by $T_1$. If $T_1$ later rolls back, $T_2$ has used invalid ("dirty") data.
3. **Non-Repeatable Read:** $T_1$ reads a row twice; between the two reads, $T_2$ modifies and commits that row, causing $T_1$ to get two different values for the same row.
4. **Phantom Read:** $T_1$ executes a range query twice (e.g., `WHERE salary > 50000`); between the two runs, $T_2$ inserts/deletes a matching row, causing new "phantom" rows to appear in the second read.

---

### **Q8.** Explain partitioning (horizontal and vertical; range, list and hash) with a PostgreSQL declarative partitioning example.

**Answer:**

#### 1. Horizontal vs. Vertical Partitioning
* **Horizontal Partitioning:** Splits a table **by rows** into smaller tables with the same columns (e.g., 2025 orders in one partition, 2026 orders in another).
* **Vertical Partitioning:** Splits a table **by columns** (e.g., placing frequently queried `user_id, name` in one table and bulky `profile_bio, avatar_blob` in another).

#### 2. Types of Horizontal Partitioning
1. **Range Partitioning:** Splits rows by continuous ranges (dates, prices, IDs).
2. **List Partitioning:** Splits rows by explicit discrete values (country, department, status).
3. **Hash Partitioning:** Distributes rows evenly across $N$ partitions using a hash modulus.

#### 3. PostgreSQL Declarative Range Partitioning Example
```sql
-- 1. Create parent partitioned table
CREATE TABLE orders (
    order_id SERIAL,
    order_date DATE NOT NULL,
    amount NUMERIC(10, 2)
) PARTITION BY RANGE (order_date);

-- 2. Create child partitions for 2025 and 2026
CREATE TABLE orders_2025 PARTITION OF orders
    FOR VALUES FROM ('2025-01-01') TO ('2026-01-01');

CREATE TABLE orders_2026 PARTITION OF orders
    FOR VALUES FROM ('2026-01-01') TO ('2027-01-01');
```
* **Benefit:** Queries with `WHERE order_date >= '2026-01-01'` use **partition pruning** to scan only `orders_2026`.

---

### **Q9.** Explain advanced PostgreSQL features: JSONB, arrays, CTEs, window functions and extensions, with a SQL example for each.

**Answer:**

1. **`JSONB` (Binary JSON):** Stores semi-structured JSON data in an indexable binary format.
   ```sql
   SELECT data->>'brand' FROM products WHERE data @> '{"in_stock": true}';
   ```
2. **Arrays:** Allows storing multiple values of the same data type in a single column.
   ```sql
   CREATE TABLE posts (id SERIAL, tags TEXT[]);
   SELECT * FROM posts WHERE 'postgresql' = ANY(tags);
   ```
3. **CTEs (Common Table Expressions — `WITH`):** Temporary named result sets that make complex queries modular and readable.
   ```sql
   WITH high_earners AS (SELECT * FROM Employee WHERE salary > 80000)
   SELECT dept_id, COUNT(*) FROM high_earners GROUP BY dept_id;
   ```
4. **Window Functions (`OVER`):** Performs calculations across related rows **without collapsing rows** like `GROUP BY`.
   ```sql
   SELECT name, dept_id, salary,
          DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS dept_rank
   FROM Employee;
   ```
5. **Extensions:** Plug-in modules that add new data types, indexes, and functions (e.g., `uuid-ossp`, `PostGIS`, `pg_trgm`).
   ```sql
   CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
   ```

---

### **Q10.** Explain microservices architecture with its components (services, API gateway, service registry, message broker). Compare it with a monolithic architecture.

**Answer:**

#### 1. Core Components of Microservices Architecture
1. **Independent Services:** Small, self-contained services (e.g., `Auth`, `Order`, `Payment`), each owning its own **private database**.
2. **API Gateway:** Single entry point for clients that handles routing, authentication, rate limiting, and response aggregation.
3. **Service Registry & Discovery (e.g., Consul, Eureka):** Dynamic directory where services register their IP/port so other services can locate them even as instances scale up/down.
4. **Message Broker (e.g., RabbitMQ, Apache Kafka):** Enables **asynchronous, event-driven communication** between services (e.g., `OrderPlaced` event triggers `Inventory` and `Email` services).

#### 2. Comparison: Monolithic vs. Microservices

| Feature | Monolithic Architecture | Microservices Architecture |
| :--- | :--- | :--- |
| **Codebase & Deployment** | Single codebase; entire app redeployed for any change. | Separate codebases; each service deployed independently. |
| **Database** | One large shared database. | Database-per-service pattern. |
| **Scalability** | Scales entire app as one unit. | Scales only high-load services independently. |
| **Technology Stack** | Locked to one language/framework. | Polyglot (Node.js, Python, Go, Java per service). |
| **Complexity** | Simple to develop and test initially. | High operational complexity (network latency, distributed transactions/Sagas). |

---

### **Q11.** Explain super key, candidate key, primary key, alternate key, composite key and foreign key using a Student–Course example.

**Answer:**

Consider `Student(student_id, email, roll_no, name)` and `Enrollment(student_id, course_id, grade)`:

1. **Super Key:** Any attribute set that uniquely identifies a row.
   * *Examples:* `{student_id}`, `{email}`, `{student_id, name}`, `{roll_no, email}`.
2. **Candidate Key:** A **minimal** super key with no redundant attributes.
   * *Examples:* `{student_id}`, `{email}`, `{roll_no}`.
3. **Primary Key:** The single candidate key chosen by the DBA to uniquely identify rows (`NOT NULL` and `UNIQUE`).
   * *Example:* `student_id` in `Student`.
4. **Alternate Key:** Any candidate key **not** chosen as the primary key.
   * *Examples:* `email` and `roll_no`.
5. **Composite Key:** A key made of **two or more attributes** combined to uniquely identify a row.
   * *Example:* `{student_id, course_id}` in `Enrollment`.
6. **Foreign Key:** An attribute in one table that references the Primary Key of another table to maintain **referential integrity**.
   * *Example:* `student_id` in `Enrollment` referencing `Student(student_id)`.

---

### **Q12.** Draw an ER diagram for a Library Management System including a weak entity and an M:N relationship. Convert it into relational tables.

**Answer:**

#### 1. ER Diagram (Weak Entity: `BookCopy`, M:N: `Member`–`Borrows`–`Book`)
```text
(member_id) (name)        (borrow_date)        (isbn) (title)
     \        /                 |                 \      /
  ┌──────────────┐   M     ┌─────────┐     N   ┌────────────┐
  │    MEMBER    ├─────────┤ BORROWS ├─────────┤    BOOK    │
  └──────────────┘         └─────────┘         └─────┬──────┘
                                                     │ 1
                                                ╔════╧════╗
                                                ║  HAS    ║ (Identifying)
                                                ╚════╤════╝
                                                     │ N
                                              ╔══════╧══════╗
                                              ║  BOOK_COPY  ║ (Weak Entity)
                                              ╚═════════════╝
                                               /           \
                                          (copy_no)      (status)
```

#### 2. Conversion to Relational Tables
1. **Strong Entity `Member`:** `Member(member_id PK, name)`
2. **Strong Entity `Book`:** `Book(isbn PK, title)`
3. **M:N Relationship `Borrows` (Junction Table):**
   `Borrows(member_id FK, isbn FK, borrow_date, PRIMARY KEY(member_id, isbn, borrow_date))`
4. **Weak Entity `BookCopy` (Owner PK + Partial Key):**
   `BookCopy(isbn FK, copy_no, status, PRIMARY KEY(isbn, copy_no))`

---

### **Q13.** For $R(A, B, C, D, E)$ with FDs $A \rightarrow B$, $B \rightarrow C$ and $CD \rightarrow E$, find the candidate key using attribute closure, identify the highest normal form and decompose the relation up to 3NF.

**Answer:**

#### 1. Find the Candidate Key Using Attribute Closure
* Attributes that **never appear on the RHS** of any FD: **$A$ and $D$**. Therefore, $\{A, D\}$ must be part of every candidate key.
* Compute $(AD)^+$:
  1. Start: $\{A, D\}$
  2. Using $A \rightarrow B$: $\{A, B, D\}$
  3. Using $B \rightarrow C$: $\{A, B, C, D\}$
  4. Using $CD \rightarrow E$: $\{A, B, C, D, E\} = R$
* Since neither $A^+$ nor $D^+$ alone covers $R$, **Candidate Key = $\{A, D\}$**.
* Prime attributes: $\{A, D\}$. Non-prime attributes: $\{B, C, E\}$.

#### 2. Identify the Highest Normal Form
* $A \rightarrow B$ is a **partial dependency** ($B$ depends only on $A$, a proper subset of candidate key $AD$).
* Therefore, $R$ violates 2NF. **Highest Normal Form = 1NF**.

#### 3. Decomposition up to 3NF
* **Step 1 (To 2NF — remove partial dependencies $A \rightarrow B$ and $A \rightarrow C$):**
  * $R_1(A, B, C)$ with FDs $A \rightarrow B, B \rightarrow C$ (Key: $A$)
  * $R_2(A, D, E)$ with Key: $AD$ *(Note: to preserve $CD \rightarrow E$, we include $C$ or decompose directly via 3NF synthesis).*
* **Step 2 (To 3NF — remove transitive dependency $A \rightarrow B \rightarrow C$ and preserve all FDs):**
  * $R_1(A, B)$ — Key: $A$ (preserves $A \rightarrow B$)
  * $R_2(B, C)$ — Key: $B$ (preserves $B \rightarrow C$)
  * $R_3(C, D, E)$ — Key: $CD$ (preserves $CD \rightarrow E$)
  * $R_4(A, D)$ — Key: $AD$ (ensures lossless join since it holds the original candidate key)
* All four relations are in **3NF** (and BCNF), lossless, and dependency-preserving!

---

### **Q14.** Explain lossless-join and dependency-preserving decomposition with suitable examples.

**Answer:**

#### 1. Lossless-Join Decomposition
* **Definition:** Decomposing $R$ into $R_1$ and $R_2$ is lossless if $R_1 \bowtie R_2 = R$ (no spurious tuples).
* **Condition:** $(R_1 \cap R_2)$ must be a super key of $R_1$ or $R_2$.
* **Lossless Example:** $R(A, B, C)$ with $A \rightarrow B$ decomposed into $R_1(A, B)$ and $R_2(A, C)$. Common attribute is $A$, and $A \rightarrow B$ makes $A$ a key of $R_1$ $\implies$ **Lossless**.
* **Lossy Example:** Decomposing into $R_1(A, B)$ and $R_2(B, C)$ when $B$ is not a key of either table produces extra spurious rows on join.

#### 2. Dependency-Preserving Decomposition
* **Definition:** Every original FD can be verified within a single decomposed table without joining tables: $(F_1 \cup F_2)^+ = F^+$.
* **Example:** $R(A, B, C)$ with $A \rightarrow B, B \rightarrow C$ decomposed into $R_1(A, B)$ and $R_2(B, C)$.
  * $R_1$ enforces $A \rightarrow B$; $R_2$ enforces $B \rightarrow C$; $A \rightarrow C$ is implied by transitivity $\implies$ **Dependency-preserving**.
  * If decomposed into $R_1(A, B)$ and $R_2(A, C)$, $B \rightarrow C$ cannot be checked without joining $R_1$ and $R_2$ $\implies$ **Not dependency-preserving**.

---

### **Q15.** Explain the steps of query processing (parsing, translation, optimization and execution) with a neat diagram.

**Answer:**

#### 1. Query Processing Diagram
```text
 [ SQL Query ]
       │
       ▼
 ┌───────────────────────────┐
 │ 1. Parser & Translator    │ ◀── System Catalog (Tables, Columns, Types)
 └─────────────┬─────────────┘
               │ Relational Algebra Expression
               ▼
 ┌───────────────────────────┐
 │ 2. Query Optimizer        │ ◀── Statistics (Row counts, Indexes)
 └─────────────┬─────────────┘
               │ Lowest-Cost Execution Plan
               ▼
 ┌───────────────────────────┐
 │ 3. Evaluation Engine      │ ◀──▶ Database Files & Indexes
 └─────────────┬─────────────┘
               │
               ▼
        [ Query Output ]
```

#### 2. Detailed Steps
1. **Parsing:** Scans tokens, checks SQL syntax, and verifies table/column names and user permissions against the **System Catalog**.
2. **Translation:** Converts the validated parse tree into an internal **Relational Algebra expression** (selection $\sigma$, projection $\pi$, join $\bowtie$).
3. **Optimization:** Generates multiple equivalent execution plans (e.g., choosing Hash Join vs. Nested Loop Join, Index Scan vs. Seq Scan), estimates I/O and CPU cost using table statistics, and selects the cheapest plan.
4. **Execution (Evaluation):** The execution engine runs the chosen physical operators step-by-step on disk/memory pages and streams the final rows back to the client.

---

### **Q16.** For the schema `Student(student_id, name, marks, course_id)` and `Course(course_id, course_name)`, write SQL queries for the 5 tasks.

**Answer:**

**1. Display each student with the course name:**
```sql
SELECT s.student_id, s.name, c.course_name
FROM Student s
INNER JOIN Course c ON s.course_id = c.course_id;
```

**2. Find students scoring above the average marks:**
```sql
SELECT student_id, name, marks
FROM Student
WHERE marks > (SELECT AVG(marks) FROM Student);
```

**3. Find the topper of each course using a correlated subquery:**
```sql
SELECT s1.student_id, s1.name, s1.course_id, s1.marks
FROM Student s1
WHERE s1.marks = (
    SELECT MAX(s2.marks)
    FROM Student s2
    WHERE s2.course_id = s1.course_id
);
```

**4. Count the students in each course:**
```sql
SELECT c.course_name, COUNT(s.student_id) AS student_count
FROM Course c
LEFT JOIN Student s ON c.course_id = s.course_id
GROUP BY c.course_name;
```

**5. List courses with no students:**
```sql
SELECT c.course_id, c.course_name
FROM Course c
LEFT JOIN Student s ON c.course_id = s.course_id
WHERE s.student_id IS NULL;
```

---

### **Q17.** Explain indexing in DBMS. Compare B-tree and hash indexes, and state when an index should not be used.

**Answer:**

#### 1. What Is Indexing?
An **index** is an auxiliary data structure that maps column values to physical row locations (TIDs/pointers), enabling $O(\log n)$ or $O(1)$ lookups instead of $O(n)$ full table scans.

#### 2. Comparison: B-Tree vs. Hash Index

| Feature | B-Tree Index (Default) | Hash Index |
| :--- | :--- | :--- |
| **Structure** | Balanced multi-way search tree. | Hash table (key $\to$ bucket via hash function). |
| **Supported Operators** | `=`, `<`, `<=`, `>`, `>=`, `BETWEEN`, `LIKE 'abc%'`. | **Equality (`=`) only**. |
| **Sorting (`ORDER BY`)** | Supports sorted retrieval directly. | Does **not** preserve sort order. |
| **Lookup Time** | $O(\log n)$. | $O(1)$ average. |

#### 3. When an Index Should NOT Be Used
1. **Very Small Tables:** A sequential scan is faster than reading an index + table.
2. **Write-Heavy Tables:** Frequent `INSERT`/`UPDATE`/`DELETE` operations slow down due to index maintenance.
3. **Low-Cardinality Columns:** Columns with very few distinct values (e.g., `gender`, `is_active` boolean) rarely benefit from a standard B-tree index.

---

### **Q18.** Explain lock-based concurrency control, Two-Phase Locking (2PL) and Strict 2PL. How are deadlocks detected and prevented?

**Answer:**

#### 1. Lock-Based Concurrency Control
Uses **Shared Locks ($S$-lock)** for reading and **Exclusive Locks ($X$-lock)** for writing so conflicting transactions cannot corrupt shared data concurrently.

#### 2. Two-Phase Locking (2PL) & Strict 2PL
* **2PL:** Guarantees **conflict serializability** by dividing every transaction into two phases:
  1. **Growing Phase:** Transaction may acquire locks, but **cannot release** any lock.
  2. **Shrinking Phase:** Transaction may release locks, but **cannot acquire** any new lock.
* **Strict 2PL:** A stricter version where **all Exclusive ($X$) locks are held until the transaction either commits or aborts**. This prevents **cascading rollbacks** and **dirty reads**.

#### 3. Deadlock Detection and Prevention
* **Detection (Wait-for Graph):** The DBMS tracks which transaction waits for which; a **cycle** in the graph indicates a deadlock. Recovery aborts the cheapest "victim" transaction to break the cycle.
* **Prevention (Timestamp Schemes):**
  * **Wait-Die (Non-preemptive):** Older transaction waits for younger; younger dies (aborts) if requesting a lock held by older.
  * **Wound-Wait (Preemptive):** Older transaction wounds (aborts) younger; younger waits for older.

---

### **Q19.** Explain database clustering. Compare active-active and active-passive clusters, and describe failover.

**Answer:**

#### 1. Database Clustering
Connecting multiple database servers (**nodes**) into a unified cluster to provide **High Availability (HA)**, fault tolerance, and **load balancing**.

#### 2. Active-Active vs. Active-Passive Clusters

| Feature | Active-Active Cluster | Active-Passive Cluster |
| :--- | :--- | :--- |
| **Node Role** | **All nodes** actively serve read/write traffic simultaneously. | **One primary (active)** node handles traffic; standby (**passive**) nodes wait on backup. |
| **Resource Usage** | Full utilization of all hardware. | Standby hardware sits idle until failure. |
| **Complexity** | High (requires conflict resolution and multi-master sync). | Simpler; no write conflicts. |
| **Failover Speed** | Instant (other nodes already active). | Brief switchover time to promote passive node. |

#### 3. Failover
* **Failover** is the automatic process of detecting a primary node failure (via missed **heartbeats**) and promoting a healthy standby replica to become the new primary node, redirecting client traffic with minimal downtime.

---

### **Q20.** Explain sharding strategies (range, hash and directory-based) with their advantages and challenges.

**Answer:**

**Sharding** horizontally partitions data across multiple independent database servers.

#### 1. Three Sharding Strategies
1. **Range-Based Sharding:** Splits data by value ranges (e.g., `user_id` $1\text{--}1\text{M}$ on Shard 1, $1\text{M--}2\text{M}$ on Shard 2).
   * *Pro:* Easy range queries. *Con:* Prone to **hotspots** if recent IDs get most traffic.
2. **Hash-Based Sharding:** Computes `shard = hash(shard_key) % N`.
   * *Pro:* Even data distribution (no hotspots). *Con:* Range queries hit all shards; adding a new shard requires heavy **resharding**.
3. **Directory-Based Sharding:** Uses a central **lookup table** mapping each key to its exact shard.
   * *Pro:* Flexible rebalancing. *Con:* The lookup service can become a **single point of failure** or bottleneck.

#### 2. Key Challenges of Sharding
* **Cross-Shard Joins** are slow and complex.
* **Distributed Transactions** require 2PC or Saga patterns.
* **Resharding** data when adding new servers is operationally expensive.

---

### **Q21.** Consider `Employees(employee_id, employee_name, department_id, salary)`: write the two SQL queries and explain query optimization.

**Answer:**

**1. Employees whose salary is greater than 30,000:**
```sql
SELECT employee_id, employee_name, department_id, salary
FROM Employees
WHERE salary > 30000;
```

**2. Employees department-wise in descending order of salary:**
```sql
SELECT employee_id, employee_name, department_id, salary
FROM Employees
ORDER BY department_id ASC, salary DESC;
```

**3. How Query Optimization Improves Execution:**
* **Indexing:** Creating a B-tree index on `salary` allows Query 1 to use an **Index Range Scan** instead of a full sequential table scan.
* **Composite Index:** Creating `CREATE INDEX idx_dept_sal ON Employees(department_id, salary DESC);` allows Query 2 to read rows **already in sorted order**, eliminating an expensive in-memory/disk `Sort` operation.
* **Column Projection & Statistics:** Selecting only needed columns (avoiding `SELECT *`) and keeping table statistics updated (`ANALYZE`) helps the planner pick the fastest scan.

---

### **Q22.** Explain the different types of constraints supported by PostgreSQL (PRIMARY KEY, FOREIGN KEY, UNIQUE, NOT NULL and CHECK) with suitable SQL examples. Also explain why constraints are important for maintaining data integrity.

**Answer:**

#### 1. Five Core PostgreSQL Constraints
```sql
CREATE TABLE Employees (
    emp_id    SERIAL PRIMARY KEY,                       -- 1. PRIMARY KEY (Unique + Not Null)
    email     VARCHAR(100) UNIQUE NOT NULL,             -- 2. UNIQUE & 3. NOT NULL
    salary    NUMERIC(10,2) CHECK (salary > 0),         -- 4. CHECK (Domain condition)
    dept_id   INT REFERENCES Departments(dept_id)       -- 5. FOREIGN KEY (Referential integrity)
);
```
1. **`PRIMARY KEY`:** Uniquely identifies each row; automatically enforces `UNIQUE` and `NOT NULL`.
2. **`FOREIGN KEY` (`REFERENCES`):** Ensures every value matches an existing primary key in the parent table (prevents orphan records).
3. **`UNIQUE`:** Guarantees all non-null values in a column are distinct (e.g., `email`).
4. **`NOT NULL`:** Prevents missing/`NULL` values in mandatory columns.
5. **`CHECK`:** Enforces a custom Boolean rule (e.g., `salary > 0` or `age >= 18`).

#### 2. Why Constraints Are Important
* Enforce **entity, domain, and referential integrity** directly at the database level—even if multiple applications or buggy scripts write to the database, invalid data is strictly rejected.

---

### **Q23.** Explain the SQL isolation levels and state which concurrency problems each level prevents.

**Answer:**

SQL defines **four standard isolation levels** that trade off strict consistency against concurrency performance:

1. **Read Uncommitted:** Lowest level; transactions can read uncommitted changes of others. Prevents none of the three phenomena.
2. **Read Committed (PostgreSQL Default):** A transaction only sees data committed before each statement begins. Prevents **Dirty Reads**.
3. **Repeatable Read:** Guarantees that reading the same row multiple times within a transaction always returns the same values. Prevents **Dirty Reads** and **Non-Repeatable Reads** *(PostgreSQL's MVCC snapshot also prevents Phantom Reads here)*.
4. **Serializable:** Highest level; transactions behave as if executed strictly one after another. Prevents **all** concurrency anomalies (including **Phantom Reads** and write skew).

#### Summary Table

| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read |
| :--- | :--- | :--- | :--- |
| **Read Uncommitted** | Possible | Possible | Possible |
| **Read Committed** | **Prevented** | Possible | Possible |
| **Repeatable Read** | **Prevented** | **Prevented** | Possible *(Prevented in PG)* |
| **Serializable** | **Prevented** | **Prevented** | **Prevented** |

---

### **Q24.** Explain database clustering and its working with a suitable real-world example. Also describe the role of replication, load balancing and failover in database clustering.

**Answer:**

#### 1. Working & Real-World Example
* **Database Clustering** links multiple database servers into one logical system.
* **Real-World Example (E-Commerce Sale like Amazon/Flipkart):** During a festive sale, millions of users browse products (`SELECT`) while thousands place orders (`INSERT`/`UPDATE`). A single server would crash. A cluster uses **1 Primary node** for writes and **multiple Read Replicas** for browsing.

#### 2. Three Pillars of Database Clustering
1. **Replication:** Continuously copies data changes (via WAL streaming in PostgreSQL) from the Primary node to Replica nodes so all nodes stay synchronized.
2. **Load Balancing:** A proxy/load balancer (e.g., PgBouncer, HAProxy) distributes incoming `SELECT` queries evenly across Read Replicas while routing write queries to the Primary node.
3. **Failover:** Automated monitoring watches node health via heartbeats. If the Primary server crashes, the cluster automatically promotes an up-to-date Replica to Primary and reroutes traffic, ensuring **High Availability (99.99% uptime)**.

---

### **Q25.** Consider `Employees(employee_id, employee_name, department_id, salary)`: write the SQL queries and explain how the correlated subquery works.

**Answer:**

**1. Average salary of each department:**
```sql
SELECT department_id, AVG(salary) AS avg_salary
FROM Employees
GROUP BY department_id;
```

**2. Employees whose salary is greater than the average salary of their respective department:**
```sql
SELECT e1.employee_id, e1.employee_name, e1.department_id, e1.salary
FROM Employees e1
WHERE e1.salary > (
    SELECT AVG(e2.salary)
    FROM Employees e2
    WHERE e2.department_id = e1.department_id
);
```

**3. How the Correlated Subquery Works:**
1. The outer query picks the **first employee row** (`e1`) and reads their `e1.department_id` (e.g., `dept 10`).
2. It passes `10` into the inner query (`WHERE e2.department_id = 10`), which computes the average salary **strictly for department 10**.
3. The outer `WHERE` clause compares `e1.salary` against that department's average; if greater, `e1` is included in the output.
4. This process repeats **row by row** for every employee in the table.

---

### **Q26.** What is Concurrency control in DBMS? Explain shared locks and exclusive locks with suitable examples. Also describe how locking helps maintain data consistency.

**Answer:**

#### 1. What Is Concurrency Control?
* **Concurrency Control** is the DBMS mechanism that coordinates **simultaneous transactions** accessing the same data so they execute safely without causing anomalies (lost updates, dirty reads) while maximizing system throughput.

#### 2. Shared Locks ($S$) vs. Exclusive Locks ($X$)
1. **Shared Lock ($S$-Lock / Read Lock):**
   * Acquired when a transaction wants to **read** a data item. Multiple transactions can hold $S$-locks simultaneously.
   * *Example:* Two users viewing the available seat count for a train simultaneously both hold $S$-locks on the `Seats` row.
2. **Exclusive Lock ($X$-Lock / Write Lock):**
   * Acquired when a transaction wants to **modify** (`INSERT`/`UPDATE`/`DELETE`) a data item. Only **one** transaction can hold an $X$-lock; all other $S$- and $X$-requests must wait.
   * *Example:* While User A is booking the last seat (`UPDATE Seats SET count = count - 1`), User A holds an $X$-lock so User B cannot read or book that same seat until User A commits.

#### 3. How Locking Maintains Data Consistency
* By enforcing lock compatibility rules (preventing simultaneous read-write and write-write conflicts) and following **Strict 2PL**, locking guarantees **serializability**—ensuring the final database state is identical to executing transactions one at a time, preventing double-bookings and lost updates.