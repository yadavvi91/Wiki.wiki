### S3 Service

100 free buckets. Maximum size of an object in a bucket is 5TB.

Service level logging for log of every bucket access. Object level logging for log of every file/object.

**NOTE:** EFS is like NFS (can be only done via EC2 instance), where S3 can be accessed by APIs (i.e. HTTP protocol via browser or other applications).

Types of access for accessing objects -
* Standard
* Standard IA
* Intelligent Teering
* One Zone IA
* Glacier

We can create bucket policy by clicking on policy generator.

----

Everything in AWS has an ARN (Amazon Resource Number) which we can use to uniquely identify the resource, be it a bucket, an IAM user or anything else. This IAM ARN number we can use to give specific access to a bucket to the specific user.

