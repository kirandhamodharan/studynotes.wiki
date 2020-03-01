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

### Auto-scaling
* Set Min / Max capacity and enable auto-scaling for AWS to take of capacity automatically

### Burst Capacity (applicable for a partition)
* Whenever you're not fully using a partition's throughput, DynamoDB reserves a portion of that unused capacity for later bursts of throughput to handle usage spikes
* DynamoDB currently retains up to 5 minutes (300 seconds) of unused read and write capacity. 

### Adaptive Capacity
* Adaptive capacity is enabled automatically for every DynamoDB table, at no additional cost
* DynamoDB adaptive capacity enables your application to continue reading and writing to hot partitions without being throttled, provided that traffic does not exceed your table’s total provisioned capacity or the partition maximum capacity
* Automatically and instantly increasing throughput capacity for partitions that receive more traffic

### DynamoDB Streams
* A DynamoDB stream is an ordered flow of information about changes to items in a DynamoDB table
* DynamoDB Streams helps ensure the following:
  * Each stream record appears exactly once in the stream.
  * Order (sequence) is maintained
* Stream can contain the new, old, both new/old or just the key based on what is configured
* Triggers - Lambda functions can be triggered based on streams
* TTL define an attribute as TTL - can also process the streams records of the expired items

### Global Tables
*  fully managed solution for deploying a multiregion, multi-master database
* replication of the table is set across multiple regions
* None of the new or existing replica tables in the global table can contain any data [this may not be a requirement in the new version (2019.11.21). check..]

### DynamoDB Accelerator (DAX)
* caching service that enables you to benefit from fast in-memory performance for demanding applications

