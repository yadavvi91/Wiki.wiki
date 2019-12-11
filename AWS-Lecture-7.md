AWS Lecture 7

Open a port 80 for HTTP traffic. For this we have to go to the Security Groups and add an `Inbound Rule` which allows HTTP traffic with source "Anywhere".

After this we can install the `httpd` server. The Linux AMI uses `yum` for installation. Do things using `sudo`.

1. Install - `sudo yum install httpd`
2. Open the port 80 (NOTE: When we go back to this screen again, it will show 2 entries each for 22 and 80 because 1 each is for IPv4 and IPv6)
3. Start/Restart - `sudo service httpd start/restart`
4. Now when we visit the public IP - say - 13.62.146.249, we can see the default AMI page
5. Create a file in `/var/www/html` - index.html
6. Restart the service. Now we can see the contents of index.html

----

Sometimes we want `httpd` to start when the EC2 instance restarts, we have to use the command `chkconfig` to make it start always along with the machine reboot.

```
[ec2-user@ip-172-31-18-22 ~]$ sudo chkconfig httpd on
[ec2-user@ip-172-31-18-22 ~]$ sudo service httpd start
Starting httpd:                                            [  OK  ]
```

**NOTE:** `chkconfig` is a CentOS/RedHat command.

For Ubuntu read this - https://stackoverflow.com/a/34932580

---

Create Elastic IP

> Elastic IP (Similar to Instance on the left hand side) -> Allocate Elastic IP Address -> Allocate

NOTE: Private IP is static, public IP keeps on changing.

We are assigning a fixed public IP to our instance so that when the EC2 instance is restarted (i.e. stopped/started), the public IP remains the same.

In the **Allocate screen**, we will be asked the EC2 instance to be associated with this Elastic IP, at the same time it will also ask for the private IP of that instance. Once this is done, we can go to the EC2 instance screen and see that we see this Allocated IP as the public IP of the instance.

**NOTE:** While using elastic IP address, first disassociate the elastic IP with the instance and then release the elastic IP.

**NOTE:** Everyday, we will have to terminate the instance and release the Elastic IP address.

**NOTE:** Any website domain needs a static IP address. That is one usecase. Another usecase is that the client needs to copy files from some another server. Everytime we cannot use the changing instance names. So we can give the client the fixed public IP (Elastic IP) using which they can connect to machines.

---