Identity and Access Management (AMI)

Identity Providers

Configure Provider > SAML / OpenID Connect
SAML has something like Manifest file (needs a file)
OpenID Connect (needs a URL)

-----

Users -> Policy -> EC2FullAccess 

7 users
1, 2 - EC2FullAccess, S3ReadOnly
3, 4 - S3FullAccess, CloudWatchReadOnly
5, 6, 7 - CloudWatchFullAccess

Rather than create every user and assign Policies to a user,
we can create group and assign Policies to group and make user a part of a group

Create groups - 
Developer - EC2FullAccess
Storage Admin - S3FullAccess
Monitoring - CloudWatchFullAccess

Then we can assign users 1, 2 a part of Developer group and then assign more policy to individual users like S3ReadOnly to users 1, 2. We can do the same things for other users as well.


**NOTE:** When we create a user and assign it to a group, we get a **Access Key ID** and **Secret Access Key**. We should download this, if we don't we will not be able to access the AWS Services for this user.

**NOTE:** This is different from private-public key used for SSH access.

-----


