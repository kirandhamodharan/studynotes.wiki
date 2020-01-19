# RDS
* 6 DB Engines supported - Aurora, MySQL, PostgreSQL, MariaDB, Oracle, SQLServer
* Subnet groups -> Group of Subnets  
* **Encryption** at rest
  * TDE (Transparent data encryption) is supported by few databases Oracle, MS SQL
  * KMS keys can be used otherwise
  * can be enabled only when the database is created
* Backup
  * Backed up to S3
  * Automatic backup
    * Data retention: Default 7 days when created using console or 1 day when created using API
    * 35 days MAX
    * 0 means disable backup
    * Automatic backup also backs up transaction logs. So you can go to any point for which the data is available
  * Manual backup
    * Explicit back ups. Can restore to that one point
    * Restoring - Create a new DB from the backup
* Monitoring
  * Enable detailed monitoring (available in CloudWatch)
  * Granularity can be set from 1 to 60 sec
  * Additionally, database logs can be exported to CloudWatch
* Multi-AZ --> High Availability
  * For disaster recovery. AWS automatically takes care of pointing to secondary if primary fails
  * Synchronous replication happens between Primary and Secondary
  * cannot access secondary directly.
  * between two Availability Zones within a single Region
  * Automated backups are taken from standby
* ReadReplica --> Another copy for performance improvements. The primary and secondary have separate DNS
  * Asynchronous replication
  * Can be within an Availability Zone, Cross-AZ, or Cross-Region
  * Can be manually promoted to a standalone database instance
* Database Option Groups --> Group and easily enable any optional functionality, such as Oracle or SQL Server data encryption, or MySQL 5.6 memcached support.
* Automated backups (system snapshots and transaction logs) can be retained when you delete a database instance for the retention period
* IAM authentication is possible for DB access
* Two models for licensing - License included or Bring your own license
* Reserved instances can be used to save cost.




### NoSQL
* Collection -> Document -> Key/value pairs

### Dataware housing solution -- RedShift

### ElastiCache
* in-memory cache. Applications can retrieve data (that does not change often) from ElastiCache instead of DB
* Types of ElastiCache engines - **MemcacheD** and **Redis**