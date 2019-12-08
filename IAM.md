* User - individual users
* Groups - group of users. Groups cannot belong to other groups
* Roles - attached to principals so that they have some access
* IAM Policies 
***
* By default, new users have no access. [root account has all access by default]
* Implicit deny overrides allow

### IAM Policies 
```
"Statement": [
    {
        "Effect": "Allow",
        "Action": "s3:ListBucket",
        "Resource": "arn:aws:s3:::mybucket"
    }
]
```
Note the below fields of the JSon :-
1. Effect : Allow / Deny
2. Action : Apis to which access needs to be given or reked
3. Resource: Resource on this action can be applied. "*" matches all

```
{
    "Sid": "AllowListBucketOfASpecificUserPrefix",
    "Action": ["s3:ListBucket"],
    "Effect": "Allow",
    "Resource": ["arn:aws:s3:::examplebucket"],
    "Condition":{  "StringLike":{"s3:prefix":["${aws:username}/*"] }
    }
}
```
* **Resource Policy**: Policy applied to a resource. Eg: Bucket policy for a S3 bucket. Resource policy will have "Principal" field to which the policy is attached.
* IAM policies attached to Users / Groups are referred to as **Identity policies**.