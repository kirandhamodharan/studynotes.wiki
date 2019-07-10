# Elastic Compute Cloud (EC2) and Elastic Block Store (EBS)
### EC2 Instance Types
![](https://github.com/kirandhamodharan/studynotes/blob/master/aws/EC2_InstanceTypes.png)

* In what ways can you modify a reserved instance?  
https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ri-modifying.html#ri-modification-limits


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

* Instance stores
  * temporary block-level storage
  * low-durability, high-IOPS storage that is included for free with the hourly cost of an instance.
  * Lifetime
    * the data in an instance store persists only during the lifetime of its associated instance.
    * If an instance **reboots** (intentionally or unintentionally), data in the instance store persists.
    * However, data is lost when the instance stops, terminates or the underlying disk drive fails
  * If you create an AMI from an instance, the data on its instance store volumes isn't preserved
  * If you change the instance type, an instance store will not be attached to the new instance type.
  * Not all instance types are supported for Instance Store[only some high end ones are supported]

## Elastic Block Store
* while taking a snapshot of an Amazon Elastic Block Store (Amazon EBS) volume, there is NO downtime
* While restoring an Amazon Elastic Block Store (Amazon EBS) volume from a snapshot, data will be available immediately. The volume is created immediately but the data is loaded lazily. This means that the
* volume can be accessed upon creation, and if the data being requested has not yet been restored, it will be restored upon first request.
* Different EBS volumes for different IOPS