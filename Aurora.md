# Aurora
* Compatible with **MySQL** and **PostgreSQL**
* Provides roughly five times the performance of MySQL and three times the performance of PostgreSQL
* Storage is not defined when creating the instance. Scales up
* Each of the Read replica can be independently used.
* Writer and Reader Endpoints
* Clone - faster in Aurora. Differential data is stored
* Backtrack - Go back to a particular point
* Backups are continuous and incremental 
* Auto-scaling of # of replicas is possible
* Amazon Aurora Multi-Master is Now Generally Available (Aug 2019 released)

![Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/images/AuroraArch001.png)


* Parallel Query - refers to the ability to push down and distribute the computational load of a single query across thousands of CPUs in Aurora’s storage layer. Without Parallel Query, a query issued against an Amazon Aurora database would be executed wholly within one instance of the database cluster; this would be similar to how most databases operate.
  * Parallel Query is a good fit for analytical workloads requiring fresh data and good query performance, even on large tables. Workloads of this type are often operational in nature

### Aurora Global Database
Aurora Global Database is designed for globally distributed applications, allowing a single Amazon Aurora database to span multiple AWS regions. It replicates your data with no impact on database performance, enables fast local reads with low latency in each region, and provides disaster recovery from region-wide outages.

### Aurora Serverless
* Serverless
* Query Editor
* DB instances are moved to warm pool if not used for a specific time
* capacity is measured in Aurora Capacity Units (ACUs). 1 ACU = 1 CPU + 2 GB 