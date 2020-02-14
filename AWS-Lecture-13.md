#### Creating our own AMI image type

We create an instance (free tier) with Amazon AMI and then install `httpd` and make it start on bootup like so -
```bash
[root@ip-172-31-2-2 html]# vim index.html
[root@ip-172-31-2-2 html]# 
[root@ip-172-31-2-2 html]# chkconfig httpd on
[root@ip-172-31-2-2 html]# 
```

Now, we right click on the running instance and say "Image > Create Image"; this will create a new AMI which will have the basic Amazon AMI plus `httpd` that we installed (and a simple html page that we created). However, we will still have to specify the `HTTP 80` port. 

**NOTE:** If we do not do `chkconfig httpd on`, in all the instances that we have created, using the AMI that we have created, the `service httpd status` will not be running, we will have to go manually and start the instances.

**NOTE:** Port adding is infra level. OS and installed software is OS level. Infra level things aren't available in the AMI instances that we create.

-------------

#### Load Balancers

Load Balancers support both Application layer and Transport layer (of the OSI layer)

Basic supports both types of layer. Advanced is of type Application and Network (for transport layer).

-------------

#### What is the difference between using an Apache HTTPD as a load balancer for a number of instances of Tomcat Containers running AND something like an EC2 load balancer?

An EC2 load balancer can be both on Transport as well as Application layer. Whereas an Apache HTTPD server (acting as a load balancer) acts on the Application layer (since it gets HTTP traffic and then routes it to different Tomcat instances).

Plus, an Apache HTTPD server is a whole server in itself, it will need things like storage etc. (i.e. more resources) as compared to an EC2 load balancer (which can be either hardware based or something software based like Linux Virtual Server)