# RDS

### Features
* Multi-AZ --> For disaster recovery. AWS automatically takes care of pointing to secondary if primary fails
* Read Replica --> Another copy for performance improvements. The primary and secondary have separate DNS

### NoSQL
* Collection -> Document -> Key/value pairs

### Dataware housing solution -- RedShift

### ElastiCache
* in-memory cache. Applications can retrieve data (that does not change often) from ElastiCache instead of DB
* Types of ElastiCache engines - **MemcacheD** and **Redis**