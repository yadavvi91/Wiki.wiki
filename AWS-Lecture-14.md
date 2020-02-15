The task is VPC peering. For this, we have to create 2 VPCs, each having 2 subnets (1 public, 1 private).

Then we create 2 EC2 instances (1 for each subnet in each VPC, so in all 4 EC2 instances).

Now, we login into the VPC1 - EC2-public using a key - key1. Then copy key2 from local machine to (VPC1) EC2-public. Now, from this public EC2 instance, connect to the (VPC1) EC2-private using the copied key - key2 and its private/local IP (something like 10.0.1.134).

Do the same thing for VPC2.

Say if we install httpd in (VPC1) EC2-public, we will be able to access the webpage at its public IP. If we login into the (VPC) EC2-private via the (VPC) EC2-public; and try to install httpd like so - sudo yum install httpd - it will fail, because our EC2-private is connected to a private subnet which isn't connected to an internet gateway (IGW) and is thus not able to connect to internet to download packages.