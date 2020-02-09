When creating a VPC, it creates a route table by default. Similarly a security group is created by default. (NOTE: The number of times we create a VPC, it creates security groups that number of times.)

**NOTE:** When a VPC is created it DOES NOT create a internet gateway or subnet by default. We only specify the CIDR range when creating a VPC.

**NOTE:** When a VPC is created, it creates a default `Route Table`.

When we create a subnet, it asks for a VPC and CIDR range within the range of the VPC CIDR. By default this subnet is connected to the default route table (which is created when we create the VPC).

Route tables can be thought of as NAT and Internet Gateway as 1 public IP that we have.

When we create a IGW, it is not attached to a VPC, we have to right click and assign it to a correct VPC.

When a subnet is created, it is by default associated to the default route table that is created when a VPC is created. We should now connect one of the two subnets to a private route table (i.e. one which is not connected to the internet)

-----

Copy the key file from the local machine to the remote machine (one with internet access) so that we can access another remote machine (the private one). We can use this command -

```bash
rsync -Pav -e "ssh -i $HOME/.ssh/somekey" username@hostname:/from/dir/ /to/dir/
```