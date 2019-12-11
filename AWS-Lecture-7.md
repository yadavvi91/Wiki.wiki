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

