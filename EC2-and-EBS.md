# Elastic Compute Cloud (EC2) and Elastic Block Store (EBS)
## AMI

### AMI kinds
1. Amazon Quick Start AMIs --> popular choices
2. AWS Marketplace AMIs --> production-ready images provided and supported by industry vendors
3. Community AMIs --> usually built to meet a specific need
4. Private AMIs --> images created from your own instance deployments as private AMIs. incorporating autoscaling is an use case.
* A particular AMI will be available in only a single region (Need to copy it to another region to access it there)
### What it contains
* When you create an AMI, snapshot of all EBS volumes associated with the instance are taken. AMI is a configuration that points to the snapshots (and has permission details).
* You can give permissions to different accounts or make it public.

## EC2 Instance Types
![](https://github.com/kirandhamodharan/studynotes/blob/master/aws/EC2_InstanceTypes.png)

* In what ways can you modify a reserved instance?  
https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ri-modifying.html#ri-modification-limits

* _Burstable_ :- accumulate CPU credits when instance is underutilized and it can be applied during high-demand periods.

* Elastic IP address - By default, when an instance is restarted, the public IP address can change. If the address is to be kept constant, use Elastic IP address.

* EC2 instance details
* `curl http://169.254.169.254/latest/meta-data` - Log on to the EC2 instance and run the command to get details of the instance. Dynamic Configuration of IPv4 Link-Local Addresses

* **Amazon Elastic Inference** -- Amazon Elastic Inference allows you to attach low-cost GPU-powered acceleration to Amazon EC2 (and Amazon SageMaker instances or Amazon ECS tasks) to reduce the cost of **_running deep_** learning inference by up to 75%.

* Enhanced networking - features?  
Enhanced networking uses single root I/O virtualization (SR-IOV) to provide high-performance networking capabilities on supported instance types.   
Enhanced networking provides higher bandwidth, higher packet per second (PPS) performance, and consistently lower inter-instance latencies.  
There is **no additional charge** for using enhanced networking.

* Placement group?  
https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/placement-groups.html  
  * When you launch a new EC2 instance, the EC2 service attempts to place the instance in such a way that all of your instances are spread out across underlying hardware to minimize correlated failures. You can use placement groups to influence the placement of a group of interdependent instances to meet the needs of your workload. Depending on the type of workload, you can create a placement group using one of the following placement strategies:  
  1. Cluster – packs instances close together inside an Availability Zone. This strategy enables workloads to achieve the low-latency network performance necessary for tightly-coupled node-to-node communication that is typical of HPC applications.  
  2. Partition – spreads your instances across logical partitions such that groups of instances in one partition do not share the underlying hardware with groups of instances in different partitions. This strategy is typically used by large distributed and replicated workloads, such as Hadoop, Cassandra, and Kafka.  
  3. Spread – strictly places a small group of instances across distinct underlying hardware to reduce correlated failures.  
  * There is **no charge** for creating a placement group.

* Instance stores (ephemeral storage)
  * temporary block-level storage
  * low-durability, high-IOPS storage that is included for free with the hourly cost of an instance.
  * Lifetime
    * the data in an instance store persists only during the lifetime of its associated instance.
    * If an instance **reboots** (intentionally or unintentionally), data in the instance store persists.
    * However, data is lost when the instance stops, terminates or the underlying disk drive fails
  * High performance (High Throughput and IO) since there is no network involved. The storage is in the same host as EC2.
  * If you create an AMI from an instance, the data on its instance store volumes isn't preserved
  * If you change the instance type, an instance store will not be attached to the new instance type.
  * Not all instance types are supported for Instance Store[only some high end ones are supported]

## Elastic Block Store

* **1. Provisioned IOPS SSD (io1) volumes**
  * **SSD backed**
  * designed for critical, I/O intensive database and application workloads, as well as throughput-intensive database and data warehouse workloads, such as HBase, Vertica, and Cassandra.
  * Max IOPS/Volume - 64,000
  * Use Cases - I/O-intensive NoSQL and relational databases

* **2. General purpose SSD (gp2) volumes**
  * **SSD backed**
  * suitable for a broad range of transactional workloads, including dev/test environments, low-latency interactive applications, and **boot volumes**
  * Max IOPS/Volume - 16,000
  * Use Cases - Boot volumes, low-latency interactive apps, dev & test

* **3. Throughput optimized HDD (st1) volumes**
  * **HDD backed**
  * ideal for frequently accessed, throughput intensive workloads with large datasets and large I/O sizes, such as MapReduce, Kafka, log processing, data warehouse, and ETL workloads. 
  * Use Cases - Big data, data warehouses, log processing
  * maximum throughput of 500 MB/s per volume.

* **4. Cold HDD (sc1) volumes**
  * **HDD backed**
  * ideal for less frequently accessed workloads with large, cold datasets
  * Use Cases - Colder data requiring fewer scans per day
  * maximum throughput of 250 MB/s per volume.
  * lowest cost per GB of all EBS volume types

![](https://github.com/kirandhamodharan/studynotes/blob/master/aws/EBS_VolumeTypes.png)    

* while taking a snapshot of an Amazon Elastic Block Store (Amazon EBS) volume, there is NO downtime
* While restoring an Amazon Elastic Block Store (Amazon EBS) volume from a snapshot, data will be available immediately. The volume is created immediately but the data is loaded lazily. This means that the
* volume can be accessed upon creation, and if the data being requested has not yet been restored, it will be restored upon first request.
* Different EBS volumes for different IOPS
* When you create an EBS volume in an Availability Zone, it is automatically replicated within that zone to prevent data loss due to failure of any single hardware component. 

# AWS Systems Manager
* Helps to manage on-premises and cloud infrastructure. Can schedule patching etc

# Placement Groups
* Group EC2 instances to get low-latency.
* 2 placement group strategies
* * Cluster - same AZ
* * Spread - separate instances physically to reduce risk
