The task is VPC peering. For this, we have to create 2 VPCs, each having 2 subnets (1 public, 1 private).

Then we create 2 EC2 instances (1 for each subnet in each VPC, so in all 4 EC2 instances).

Now, we login into the VPC1 - EC2-public using a key - key1. Then copy key2 from local machine to (VPC1) EC2-public. Now, from this public EC2 instance, connect to the (VPC1) EC2-private using the copied key - key2 and its private/local IP (something like 10.0.1.134).

Do the same thing for VPC2.

Say if we install httpd in (VPC1) EC2-public, we will be able to access the webpage at its public IP. If we login into the (VPC) EC2-private via the (VPC) EC2-public; and try to install httpd like so - sudo yum install httpd - it will fail, because our EC2-private is connected to a private subnet which isn't connected to an internet gateway (IGW) and is thus not able to connect to internet to download packages.

NOTE: We get error like these -

```bash
----- Copying the key of VPC1 EC2-private instance from local machine to VPC1 EC2-public instance
vishal@AE-LP-692:~/AWS$ rsync -Pav -e "ssh -i aws_lecture2_key_pair.pem" aws_lecture_3_key_pair.pem ec2-user@18.222.110.250:/home/ec2-user/
sending incremental file list
aws_lecture_3_key_pair.pem
          1,688 100%    0.00kB/s    0:00:00 (xfr#1, to-chk=0/1)

sent 1,811 bytes  received 34 bytes  283.85 bytes/sec
total size is 1,688  speedup is 0.91
vishal@AE-LP-692:~/AWS$ 


----- We are logging into VPC1 EC2-public

vishal@AE-LP-692:~/AWS$ ssh -i aws_lecture2_key_pair.pem ec2-user@18.222.110.250
Last login: Sat Feb 15 09:21:15 2020 from 124.123.105.5


----- Here we are logging from VPC1 EC2-public to EC2-private

[ec2-user@ip-10-0-1-97 ~]$ ssh -i aws_lecture_3_key_pair.pem ec2-user@10.0.2.153
Last login: Sat Feb 15 09:21:20 2020 from 10.0.1.97

       __|  __|_  )
       _|  (     /   Amazon Linux AMI
      ___|\___|___|

https://aws.amazon.com/amazon-linux-ami/2018.03-release-notes/
3 package(s) needed for security, out of 5 available
Run "sudo yum update" to apply all updates.
[ec2-user@ip-10-0-2-153 ~]$ sudo -i

[root@ip-10-0-2-153 ~]# yum install httpd
Loaded plugins: priorities, update-motd, upgrade-helper
Could not retrieve mirrorlist http://repo.us-east-2.amazonaws.com/latest/main/mirror.list error was
12: Timeout on http://repo.us-east-2.amazonaws.com/latest/main/mirror.list: (28, 'Connection timed out after 5001 milliseconds')
http://packages.us-east-1.amazonaws.com/2018.03/main/c31535f74c6e/x86_64/repodata/repomd.xml?instance_id=i-0c6199d671f7369ef&region=us-east-2: [Errno 12] Timeout on http://packages.us-east-1.amazonaws.com/2018.03/main/c31535f74c6e/x86_64/repodata/repomd.xml?instance_id=i-0c6199d671f7369ef&region=us-east-2: (28, 'Connection timed out after 5001 milliseconds')
Trying other mirror.
```

-----

If we are try to connect from `(VPC1) EC2-public <publicIP>` to `(VPC2) EC2-public <publicIP>` then it works (since it goes via the public internet connection).

However, if we try to connect from `(VPC1) EC2-public <publicIP>` to `(VPC2) EC2-public <privateIP>` OR any other things like - `(VPC1) EC2-public <publicIP>` to `(VPC2) EC2-private <publicIP>` (or any other combinations), it will fail.

-----


After we have created the VPC Peering connections, we have to go and edit the routes and add paths(CIDR ranges) for other VPCs.

For e.g.: say we created 3 VPCs, 2 Route Tables for each (2 Subnets for each etc. etc.), we have to go and edit every route table to add the CIDR ranges of the other VPCs.

# Say the IP ranges are as follows -

```
VPC1 - 10.0.0.0/16
VPC2 - 192.168.0.0/16
VPC3 - 172.0.0.0/16
```


These are the route tables for VPCs -
```
VPC1 - RT1-public, RT1-private
VPC2 - RT2-public, RT2-private
VPC3 - RT3-public, RT3-private
```


Now, the RT1-public will have the following CIDR ranges

```bash
RT1-public
10.0.0.0/16
0.0.0.0/0 (Since this is connected to the internet)
```
We will have to add the other CIDR ranges
```bash
192.168.0.0/16
172.168.0.0/16
```
to both RT1-public and RT1-private if we want to SSH into the machines for the other VPCs.

Similarly, we will have to add the CIDR ranges of `<VPC1 and VPC3 to VPC2>` and `<VPC1 and VPC2 to VPC3>` of their respective route tables.
