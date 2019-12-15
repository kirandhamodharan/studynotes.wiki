* Share VPC resources across accounts within Organization and outside

* Subnets in default VPCs cannot be shared
* After a subnet is shared, the participants can view, create, modify, and delete their application resources in the subnets shared with them. 
* Participants cannot view, modify, or delete resources that belong to other participants or the VPC owner. 
* Participants however can reference Security Groups of owner or other participants

AZ ID
* Same Availability Zone name do not always refer to same AZ in different account. AZ ID will be same
   Eg:- us-east-1a in one account may be different from us-east-1a in another