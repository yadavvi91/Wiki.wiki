When creating a VPC, it creates a route table by default. Similarly a security group is created by default. (NOTE: The number of times we create a VPC, it creates security groups that number of times.)

NOTE: When a VPC is created it DOES NOT create a internet gateway or subnet by default. We only specify the CIDR range when creating a VPC.

When we create a subnet, it asks for a VPC and CIDR range within the range of the VPC CIDR. By default this subnet is connected to the default route table (which is created when we create the VPC).

Route tables can be thought of as NAT and Internet Gateway as 1 public IP that we have.

-----

