# DynamoDB
* Key-Value based NoSQL DB
* Software as a Service (SAAS) - No service visible to the user
* Scope - limited within a region. Data does not leave a region (unless configured explicitly)

### Table 
* Item = Row [400KB size limit]
* Schemaless - Only mandatory element is the Primary Key
* Primary Key - contains a Partition Key and a Sort Key 
* Attributes -- elements that are non-mandatory

### Read and Write Capacity Units [Query and Scan]
* Read and Write Capacity Units (RCU and WCU) are specified at table creation time
* When an Item (row) is read, memory for all the attributes of that items are consumed.
* 1 RCU = 4KB and 1 RCU = 1 KB
  * If an item read is 3 KB still 1 RCU is consumed
* **Query**
  * Query with Partition Key alone - billed for all items returned. 
  * Query with Partition Key and Sort Key - results are narrowed and billed for the items returned
  * **Filter** - You can also filter by other attributes, however this does not impact the capacity consumed
* **Scan**
  * Everything in the table is returned
  * Use - Search is not restricted by Primary Key. Any attribute can be used as filter

### Partitions
* 10GB MAX
* 1000 WCU / 3000 RCU MAX

### Consistency model
* Eventual consistency
* Some operations allow Immediate consistency
* Save using eventual consistency - only 1/2 of capacity units are consumed [compared to full capacity in Immediate consistency operations]

### Backups and restore
* Data, Meta-data, Capacity Units, and _Indexes_ are backed
* Backups are stored in **S3**
* In addition, point in time recovery can be enabled. Allows restore to any point in 35 days

### Encryption - can be enabled if needed [not by default]

### Transaction
* Newer feature - Atomic transaction is now supported

### Reserved capacity
* Save using reserved capacity if known earlier

