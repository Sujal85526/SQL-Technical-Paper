# SQL Database Concepts: A Technical Overview

## 1. ACID Properties

Four fundamental properties that guarantee reliable database transactions:

**Atomicity**: All operations in a transaction succeed or all fail. No partial commits.

**Consistency**: Database remains in a valid state before and after transaction. All constraints are satisfied.

**Isolation**: Concurrent transactions don't interfere. Each transaction sees a consistent snapshot.

**Durability**: Committed changes persist even after system failures (via write-ahead logging).

---

## 2. CAP Theorem

In distributed systems, you can only guarantee two of three properties:

**Consistency (C)**: All nodes see the same data simultaneously.

**Availability (A)**: System responds to every request, even if some nodes fail.

**Partition Tolerance (P)**: System continues operating despite network partitions.

**Trade-offs:**
- **CP Systems**: Prioritize consistency (PostgreSQL, MySQL) - may become unavailable during partitions
- **AP Systems**: Prioritize availability (Cassandra, DynamoDB) - may serve stale data during partitions
- **CA Systems**: Only possible in single-node systems (not practical for distributed)

---

## 3. Joins

Combine rows from multiple tables based on related columns.

**INNER JOIN**: Returns only matching rows from both tables.

**LEFT JOIN**: Returns all rows from left table + matching rows from right (NULL for unmatched).

**RIGHT JOIN**: Returns all rows from right table + matching rows from left (NULL for unmatched).

**FULL OUTER JOIN**: Returns all rows from both tables (NULL for unmatched).

**CROSS JOIN**: Returns Cartesian product (all combinations).

**Self JOIN**: Table joins with itself (useful for hierarchical data).

---

## 4. Aggregations and Filters in Queries

**Aggregate Functions**: Perform calculations on rows, return single value.
- `COUNT()`, `SUM()`, `AVG()`, `MIN()`, `MAX()`

**GROUP BY**: Groups rows with same values. Used with aggregate functions.

**HAVING**: Filters groups after aggregation (WHERE filters rows before aggregation).

**Example:**
```sql
SELECT department_id, AVG(salary) AS avg_salary
FROM employees
GROUP BY department_id
HAVING AVG(salary) > 50000;
```

---

## 5. Normalization

Process of organizing data to reduce redundancy and improve integrity by dividing large tables into smaller, related tables.

**1NF (First Normal Form)**: Each column contains atomic values, each row is unique, no repeating groups.

**2NF (Second Normal Form)**: Must be in 1NF. All non-key attributes fully depend on primary key (no partial dependencies).

**3NF (Third Normal Form)**: Must be in 2NF. No transitive dependencies (non-key attributes don't depend on other non-key attributes).

**BCNF (Boyce-Codd Normal Form)**: Stricter 3NF - every determinant must be a candidate key.

**Benefits**: Reduces redundancy, prevents update anomalies, improves integrity, saves storage.

**Denormalization**: Sometimes used for performance to reduce joins (trades storage for speed).

---

## 6. Indexes

Data structures that speed up data retrieval by allowing quick lookups without scanning entire tables.

**Types:**
- **Primary Index**: Auto-created on primary key (ensures uniqueness)
- **Secondary Index**: Created on non-key columns (improves query performance)
- **Composite Index**: Index on multiple columns (column order matters)
- **Unique Index**: Ensures unique values in indexed columns

**Index Structures:**
- **B-Tree**: Most common, efficient for equality/range queries and sorting
- **Hash**: Very fast equality lookups, less flexible

**Clustered vs Non-Clustered:**
- **Clustered**: Determines physical data order (one per table, usually primary key)
- **Non-Clustered**: Separate structure with pointers to data (multiple allowed)

**Trade-offs:**
- **Benefits**: Faster SELECT/JOIN operations, enforces uniqueness
- **Drawbacks**: Extra storage, slower INSERT/UPDATE/DELETE (index maintenance), over-indexing hurts performance

---

## 7. Transactions

Sequence of database operations executed as a single logical unit. Ensures data consistency and integrity (must satisfy ACID properties).

**States**: Active → Partially Committed → Committed / Failed → Aborted

**Control Statements:**
```sql
BEGIN TRANSACTION;  -- or START TRANSACTION
COMMIT;             -- Save changes
ROLLBACK;           -- Undo changes
SAVEPOINT name;     -- Create checkpoint
ROLLBACK TO name;   -- Rollback to checkpoint
```

---

## 8. Locking Mechanism

Prevents concurrent transactions from interfering, ensuring data consistency.

**Lock Types:**
- **Shared Lock (Read)**: Multiple transactions can read, prevents writes (used for SELECT)
- **Exclusive Lock (Write)**: Only one transaction, prevents reads/writes (used for INSERT/UPDATE/DELETE)

**Lock Granularity:**
- **Row-Level**: Locks individual rows (high concurrency, more overhead) - most modern databases
- **Table-Level**: Locks entire tables (low concurrency, less overhead) - older systems
- **Page-Level**: Locks groups of rows (balanced approach)

**Lock Modes:**
- **Optimistic**: Assumes rare conflicts, checks at commit (uses version/timestamp)
- **Pessimistic**: Assumes common conflicts, locks during transaction

**Deadlocks**: Circular dependency where transactions wait for each other's locks.
- **Prevention**: Lock ordering, timeouts, deadlock detection/rollback

**Lock Escalation**: Database may escalate many row locks to table lock to reduce overhead.

---

## 9. Database Isolation Levels

Define how transactions are isolated from each other, controlling what data one transaction can see from concurrent transactions.

**READ UNCOMMITTED** (Lowest): Can read uncommitted data (dirty reads). Fastest, least safe, rarely used.

**READ COMMITTED**: Only reads committed data. Prevents dirty reads, allows non-repeatable/phantom reads. Default in PostgreSQL, Oracle.

**REPEATABLE READ**: Consistent snapshot. Prevents dirty/non-repeatable reads, may allow phantom reads. Default in MySQL InnoDB.

**SERIALIZABLE** (Highest): Transactions execute serially. Prevents all anomalies. Slowest, safest.

**Read Phenomena:**
- **Dirty Read**: Reading uncommitted data (prevented by READ COMMITTED+)
- **Non-Repeatable Read**: Different values on re-read (prevented by REPEATABLE READ+)
- **Phantom Read**: New rows appear on re-query (prevented by SERIALIZABLE)

**Trade-off**: Higher isolation = more consistency, less concurrency, slower. Lower isolation = less consistency, more concurrency, faster.

---

## 10. Triggers

Stored procedures that automatically execute in response to table/view events. Used to enforce business rules, maintain integrity, and automate actions.

**Types:**
- **BEFORE**: Execute before event, can modify/prevent operation
- **AFTER**: Execute after event, used for logging/notifications/cascading
- **INSTEAD OF**: Execute instead of event, primarily for views

**Events**: INSERT, UPDATE, DELETE

**Example (PostgreSQL):**
```sql
CREATE TRIGGER employee_audit
AFTER INSERT OR UPDATE OR DELETE ON employees
FOR EACH ROW
EXECUTE FUNCTION audit_log();
```

**Use Cases**: Data validation, audit logging, cascading operations, computed columns.

**Trade-offs:**
- **Advantages**: Centralized logic, automatic execution, integrity enforcement
- **Disadvantages**: Hidden logic (hard to debug), performance overhead, cascading effects, difficult to test

**Best Practice**: Keep simple, document well, avoid recursion, use for cross-cutting concerns.

---

## Conclusion

These fundamental SQL and database concepts are essential for building robust, efficient, and scalable database systems. Each concept addresses critical aspects: transaction reliability (ACID), distributed system design (CAP), data retrieval (Joins, Aggregations), database structure (Normalization, Indexes), and concurrency control (Transactions, Locking, Isolation Levels, Triggers).

---

## References

1. PostgreSQL Documentation. https://www.postgresql.org/docs/

2. MySQL Documentation. https://dev.mysql.com/doc/
