# Databases
## Relational (SQL) Database
* RDBMS
* ACID
  * Atomic - All operations in a transaction succeed or every operation is rolled back.
  * Consistent - On the completion of a transaction, the database is structurally sound.
  * Isolated - Transactions do not contend with one another.
  * Durable - The results of applying a transaction are permanent, even in the presence of failures.

## NoSQL (NoSQL) Databases
* The BASE Consistency Model
  * Basic Availability
  * Soft-state
  * Eventual Consistent
* Types
  1. Key-Value Store. Eg: DynamoDB
  2. Document - Supports documents or Collection of key-values [DocumentDB, MongoDB]
  3. Column-based - RedShift
  4. GraphDB - Neptune, Neo4j

## Self-Managed Database in AWS
* Create an EC2 instance and install DB
* By default, not highly available as EC2 is in one instance
* Managed completely by the user