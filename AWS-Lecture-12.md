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

-----

When we created 3 VPCs, why did we give different IP ranges?

**For e.g.:** 1 VPC - 10.0.0.0/18 (2 subnets - 10.0.0.0/23, 10.0.2.0/23), 2nd VPC - 192.0.0.0/18 (2 subnets - 192.0.0.0/23, 192.0.2.0/23) and 3rd VPC - 172.0.0.0/18 (2 subnets - 172.0.0.0/23, 172.0.2.0/23)

Why did we need 3 different IP ranges?

Because suppose we want to connect 2 VPCs - VPC1, VPC2 - if both of them had the same IP range, then suppose 1 EC2 in VPC1 has IP 10.0.0.101, and 1 EC2 in VPC2 has IP 10.0.0.101; when both the networks are joined, how will we distinguish between the two.