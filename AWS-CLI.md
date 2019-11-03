### S3
* `aws s3 ls` -- list buckets
* `aws s3 mb s3://<bucket name> --region us-east-2` -- create bucket
* `aws s3 cp s3://<bucket>/<file> s3://<target bucket>/<target file>` -- copy from one bucket to another
* `aws s3 cp <file path on local machine> s3://<bucket>` -- copy (upload) from local machine to bucket
* `aws s3 rm s3://<bucket>/<file>` -- delete a file from S3
* `aws s3 rb s3://<bucket>` -- delete a bucket
### EC2
* `aws ec2 start-instances --instance-ids <i-??>` -- start a EC2 instance
* `aws ec2 stop-instances --instance-ids <i-??>` -- stop a EC2 instance
* `aws ec2 run-instances --image-id ami-<> --count 1 --instance-type t2.micro --key-name <your key> --security-group-ids sg-<sg id> --subnet-id subnet-<subnet> --tag-specifications 'ResourceType=instance,Tags=[{Key=createMode, Value=CLI}]' 'ResourceType=volume,Tags=[{Key=createMode, Value=CLI1}]'` -- create a EC2 instance