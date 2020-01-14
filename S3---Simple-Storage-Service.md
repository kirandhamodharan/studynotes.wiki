# Simple Storage Service (S3)
A simple storage service that offers an extremely durable, highly available, and infinitely scalable data storage infrastructure

## Storage classes
* ***S3 Standard*** - for general-purpose storage of frequently accessed data. Availability - 99.99%
* ***S3 Intelligent-Tiering*** - for data with unknown or changing access patterns. Availability - 99.99%
* Infrequent Access
  * ***S3 Standard-Infrequent Access*** (S3 Standard-IA). (Availability - 99.9%) and
  * ***S3 One Zone-Infrequent Access*** (S3 One Zone-IA) for long-lived, but less frequently accessed data. (Availability - **99.5**%). Unlike WC2 respources, users do not pick the Availability Zone.
* Archive (Availability - 99.99%)
  * ***Amazon S3 Glacier*** (S3 Glacier) and 
  * ***Amazon S3 Glacier Deep Archive*** (S3 Glacier Deep Archive) for long-term archive and digital preservation (that is accessed once or twice in a year. Have a min of 180 days of storage). 

Durability - **11 9's (99.999999999)** for all storage classes
Availability Zones -   atleast 3 (except for S3 One zone-IA which is 1)  
Reduced Redundancy Storage - 99.99% durability and 99.99% availability
https://aws.amazon.com/s3/reduced-redundancy/

## S3 Storage classes
![](https://github.com/kirandhamodharan/studynotes/blob/master/aws/S3_Types.png)

## S3 Life Cycle
Potential paths
![](https://github.com/kirandhamodharan/studynotes/blob/master/aws/S3_life_cycle.png)

## Versioning
* By default, no versions. If you upload a file with the same key (name), it will override existing one.
* **bucket level** - Versioning is enabled at _bucket level_
* When versioning is enabled, VersionId is added to the object.
* Deleting only adds a delete marker to the object. (delete marker can be deleted as well)

### Size of files
* 0 bytes to a maximum of 5 terabytes
* 5 gigabytes - largest object that can be uploaded in a single PUT
  * For objects larger than 100 megabytes, consider using the ***Multipart Upload*** capability
* Minimum capacity charge per object - 128KB for Infrequently accessed; 40KB for Glaciers. For IA, if the size is less than 128KB, it will treated as regular.

### Encryption
1. Server-side
  * **SSE-S3** --> Server-Side Encryption with Amazon S3-Managed Keys. AWS uses its own enterprise-standard keys.
  * **SSE-KMS** --> Server-Side Encryption with Customer Master Keys (CMKs) Stored in AWS KMS. [Differences from SSE-SE - different access for KMS. you can control the keys (like rotation), KMS logging]
  * **SSE-C** --> Server-Side Encryption with Customer-Provided Keys

2. Client-side
  * encrypting data before sending it to Amazon S3
  * * You can use  Customer Master Keys (CMKs) Stored in AWS KMS or any other key on your System
* Encryption is done for individual objects,  at Bucket level, you can set the default encryption behavior (that can be different when set at object level).
* Bucket policies can be used to enforce encryption

### S3 cost
* Prices for 
  * Storage Used
  * Data Transferred In 
  * Data Transferred Out
  * Data Requests (# of PUT, GET requests. DELETE is free)
  * Data Retrieval for Infrequent Access (Standard-Infrequent Access (S3 Standard-IA) and S3 One Zone-IA storage classe)
* Prices vary across Amazon S3 Regions.
* no Data Transfer charge for data transferred within an Amazon S3 Region via a COPY request. However, there are charges to copy across regions
* Accessed from another AWS account - buckets can be configured as a "Requester Pays bucket" so that requester pays the cost of requests and downloads

## Security
By default, all Amazon S3 resources—buckets, objects, and related subresources are private and only the resource owner has access.  

Mechanisms for security:-
* Identity and Access Management (IAM) policies,
* bucket policies,
* Access Control Lists (ACLs), and
* Query String Authentication

IAM Policies and Bucket Policies and ACLs

* IAM policies specify what actions are allowed or denied on what AWS resources (S3 is one of them)
* You attach S3 bucket policies at the bucket level (i.e. you can’t attach a bucket policy to an S3 object), but the permissions specified in the bucket policy apply to all the objects in the bucket.
  * S3 bucket policy JSON looks similar to the IAM policy JSON, except you also mention the use (Principal) in the S3 bucket policy. In the IAM policy, the principal is the User, Group or Role that is the policy is attached to
* S3 ACLs - 3 ACLs is a legacy access control mechanism that predates IAM. As a general rule, AWS recommends using S3 bucket policies or IAM policies for access control. 
  * S3 ACL is a sub-resource that’s attached to every S3 bucket and object.
* **the authorization decision depends on the union of all the IAM policies, S3 bucket policies, and S3 ACLs that apply. (In accordance with the principle of least-privilege)**
### Pre-sign 
* Pre-sign to get a temporary URL that can access the object.
`aws s3 presign <s3://...>`

### Amazon VPC Endpoint for Amazon S3
* You can limit access to your bucket from a specific Amazon VPC Endpoint or a set of endpoints using Amazon S3 bucket policies

### Amazon Macie
Amazon Macie is an AI-powered security service that helps you prevent data loss by automatically discovering, classifying, and protecting sensitive data stored in Amazon S3.

### Retrieve data from Amazon S3 Glacier
* Expedited, Standard, and Bulk Retrievals
* If an object archived in Amazon S3 Glacier is deleted or overwritten within 90 days of being archived, there will be an early deletion fee. 

## Bucket names
* DNS complaint
* 3 - 63 chars. No uppercase or underscores
* URLs
  * Virtual-hosted–style URL
    * `http://{bucket}.s3.{aws-region}.amazonaws.com` [aws-region used to be optional]
  * path-style URL [This will NOT be supported from Sep 30, 2020]
    * `http://s3.{aws-region}.amazonaws.com/{bucket}`

## S3 Transfer Acceleration

* enables fast, easy, and secure transfers of files over long 
distances between your client and an S3 bucket
* takes advantage of Amazon CloudFront’s globally distributed edge locations
* endpoints
  * `bucketname.s3-accelerate.amazonaws.com` or
  * `bucketname.s3-accelerate.dualstack.amazonaws.com` (IPv6)

### Query in Place
* run sophisticated queries against data stored without the need to move data into a separate analytics platform
* S3 offers multiple query in place options, including S3 Select, Amazon Athena, and Amazon Redshift Spectrum
* **S3 Select**
  * ou can use S3 Select to retrieve a subset of data using SQL clauses, like SELECT and WHERE, from objects stored in CSV, JSON, or Apache Parquet format
  * works with objects that are compressed with GZIP or BZIP2
* **Amazon Athena**
  * interactive query service
  * To get started, just log into the Athena Management Console, define your schema, and start querying
  * Athena uses Presto with full standard SQL support 
* **Amazon Redshift Spectrum**
  * Feature of Amazon Redshift that enables you to run queries against exabytes of unstructured data in Amazon S3 with no loading or ETL required

### S3 Event Notifications
Amazon S3 event notifications can be sent in response to actions in Amazon S3 like PUTs, POSTs, COPYs, or DELETEs. Notification messages can be sent through either ***Amazon SNS***, ***Amazon SQS***, or directly to ***AWS Lambda***

* No cost specifically for setting up S3 Event Notifications. Costs for SNS, SQS and Lambda apply.

### S3 Transfer Acceleration
Amazon S3 Transfer Acceleration enables fast, easy, and secure transfers of files over long distances between your client and your Amazon S3 bucket. S3 Transfer Acceleration leverages Amazon CloudFront’s globally distributed AWS Edge Locations.
* ***.s3-accelerate.amazonaws.com*** or ***.s3-accelerate.dualstack.amazonaws.com*** for the “dual-stack” endpoint. 
* S3 Transfer Acceleration vs Amazon CloudFront’s PUT/POST: S3 Transfer Acceleration optimizes the TCP protocol and adds additional intelligence between the client and the S3 bucket, making S3 Transfer Acceleration a better choice if a higher throughput is desired. If you have objects that are ***smaller than 1GB*** or ***if the data set is less than 1GB in size***, you should consider using Amazon CloudFront's PUT/POST commands for optimal performance.
* S3 Transfer Acceleration is HIPAA eligible

[Storage Gateway](https://docs.aws.amazon.com/storagegateway/latest/userguide/WhatIsStorageGateway.html)

## Storage Management
### S3 Object Tagging
* key-value pairs applied to S3 objects which can be created, updated or deleted at any time during the lifetime of the object. 
* With these, you’ll have the ability to create Identity and Access Management (IAM) policies, setup S3 Lifecycle policies, and customize storage metrics. 
* Object tags are a tool you can use to enable simple management of your S3 storage.
* Cost - There is some cost involved
### Storage Class Analysis
* This new S3 feature automatically identifies infrequent access patterns to help you transition storage to S3 Standard-IA
* Cost: Yes
### S3 Inventory
* You can configure S3 Inventory to provide a CSV, ORC, or Parquet file output of your objects and their corresponding metadata on a daily or weekly basis for an S3 bucket or prefix.
* Cost: Yes
### S3 Batch Operations
* S3 Batch Operations is a feature that you can use to automate the execution, management, and auditing of a specific S3 request or Lambda function across many objects stored in Amazon S3.
### S3 Object Lock
* Amazon S3 Object Lock is a new Amazon S3 feature that blocks object version deletion during a customer-defined retention period so that you can enforce retention policies as an added layer of data protection or for regulatory compliance.
* Needs to be enabled at bucket level(during creation)
* Legal hold is similar, but with no expiration time (typically when you need to lock a file for legal investigations).
* Cross-region replication is supported for buckets with Object lock enabled.
### S3 CloudWatch Metrics
* You can use the AWS Management Console to enable the generation of 1-minute CloudWatch request metrics for your S3 bucket or configure filters for the metrics using a prefix or object tag. 
### S3 Lifecycle Management
* S3 Lifecycle management provides the ability to define the lifecycle of your object with a predefined policy and reduce your cost of storage. 
* No additional cost
### Cross-Region Replication
* Automatically replicates data between AWS Regions.
* SSE-S3, SSE-KMS and un-encrypted are supported
* SSE-C (Encrypted using Customer Managed Keys) are not supported
* **Object ownership**
  * By default, it will be same as the source (can be changed when replication is set up)
  * If replicated to another account, you could end up with a bucket with owner from another user
* Life cycle events are not replicated

## Amazon S3 and IPv6
* You can get started by pointing your application to Amazon S3’s new “dual-stack” endpoint, which supports access over both IPv4 and IPv6.
* Current limitations: IPv6 support is not currently available when using Website Hosting and access via BitTorrent. All other features should work as expected when accessing Amazon S3 using IPv6.

# Glacier
* Contains "VAULT" and archives
* Vault name is unique for the region for the account (unlike S3 that is global)
* 1000 vaults per region
* No user defined metadata is stored on archive
* Archive can have a description that is set when creating
* No updates are done to the archives after they are created.
* Retrieval
  * Types
    * Standard (3- 5 hrs)
    * Expedited (1 - 2 min for 250 GB)
    * Bulk (5 - 7 hrs) - Most economical
  * You can retrieve part of a archive if you know the details 
 