### Creating the Windows instance and connecting via a Linux using a RDP connection.

To connect to Windows via Linux, we need a special tool like Remmina Remote Desktop Client which helps with RDP protocol.

To connect, we have to provide the same private key that we used while creating the Windows instance. Only .pem file works (.ppk doesn't work). This .pem file is used to decrypt the password. We can now copy and use this password.

**NOTE:** We get some error like "your libfreerdp does not support h264". To avoid this issue create the connection from the "+" button at the top left while using the Remmina Remote Desktop Client. Specify the "Color Depth" as something different than the default one (GFX AVC444 (32bpp) works for me). Specify the Server, username, password. The "domain" can be left empty.

---

### Linux Command

When we have logged in via another user (say ec2-user) and then we want to login as the root user, we can run the following command `sudo -i`. (In the AMI instance, we don't have to give any passwords while doing a `sudo -i` and it switches to the `root` user).

The HOME directory for the **root** user is `/root`, whereas the HOME directory for the **ec2-user** is `/home/ec2-user` (thus this seems different than the Ubuntu machine).

To get the IP of the current machine we use - `hostname -i`

---
