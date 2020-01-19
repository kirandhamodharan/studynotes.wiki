# Storage Gateway
AWS Storage Gateway is a hybrid cloud storage service that gives you on-premises access to virtually unlimited cloud storage. Data is stored (or backed up) in AWS S3. 
* **3 Types**
  1. File-based
  2. volume-based (Cached Volumes and Stored Volumes), and 
  3. tape-based

## File Gateways
![File Gateway](https://docs.aws.amazon.com/storagegateway/latest/userguide/images/file-gateway-concepts-diagram.png)
* NFS or SMB protocol
* Files written to a file share become objects in Amazon S3, with the path as the key[ gateway asynchronously updates the objects in Amazon S3 as you change the files]

## Volume Gateways
### Cached Volumes
* Amazon S3 is primary data storage, while frequently accessed data is retained locally in storage gateway
* In the cached volumes solution, AWS Storage Gateway stores all your on-premises application data in a storage volume in Amazon S3
* You can take incremental backups, called snapshots, of your storage volumes in Amazon S3. These point-in-time snapshots are also stored in Amazon S3 as Amazon EBS snapshots. When you take a new snapshot, only the data that has changed since your last snapshot is stored
* You can't access the Volume data directly using Amazon S3 API or Amazon S3 Management Console

![Cached Volume Gateway](https://docs.aws.amazon.com/storagegateway/latest/userguide/images/aws-storage-gateway-cached-diagram.png)
### Stored Volumes
* Primary data is stored locally, while data is also backed up to AWS asynchronously
* This solution is ideal if you want to keep data locally on-premises, because you need to have low-latency access to all your data, and also to maintain backups in AWS
![Stored Volume Gateway](https://docs.aws.amazon.com/storagegateway/latest/userguide/images/aws-storage-gateway-stored-diagram.png)


## Tape Gateway 
* Durable, cost-effective solution to archive your data in the AWS Cloud
![Tape Gateway](https://docs.aws.amazon.com/storagegateway/latest/userguide/images/Gateway-VTL-Architecture2-diagram.png)