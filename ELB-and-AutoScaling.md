# Elastic Load Balancer

https://aws.amazon.com/elasticloadbalancing/features/#compare

_**Three Types :-**_

### 1. Application Load Balancer
**Protocols:** HTTP, HTTPS

### 2. Network Load Balancer
**Protocols:** TCP, UDP, TLS

### 3. Classic Load Balancer
**Protocols:** TCP, SSL/TLS, HTTP, HTTPS

# Auto Scaling

* Auto Scaling Group can span across multiple AZs with in a region (but not across regions)
* **Deleting** Auto Scaling Group
  * When you delete an Auto Scaling group, its desired, minimum, and maximum values are set to 0. As a result, the instances are terminated. 
  * https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-process-shutdown.html
* Launch Configurations
  * A launch configuration is an instance configuration template that an Auto Scaling group uses to launch EC2 instances. (AMI, the instance type, a key pair, one or more security groups, and a block device mapping)
* Auto scale tagging
  * https://docs.aws.amazon.com/autoscaling/ec2/userguide/autoscaling-tagging.html
  * The maximum number of tags per resource is 50.
  * The maximum number of tags that you can add or remove using a single call is 25.
  * The maximum key length is 128 Unicode characters.
  * The maximum value length is 256 Unicode characters.
  * Tag keys and values are case-sensitive.
  * Do not use the aws: prefix in your tag names or values, because it is reserved for AWS use. You can't edit or delete tag names or values with this prefix, and they do not count toward your limit of tags per Auto Scaling group.

