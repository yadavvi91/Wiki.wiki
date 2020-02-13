#### Creating our own AMI image type

We create an instance (free tier) with Amazon AMI and then install `httpd` and make it start on bootup like so -
```bash
[root@ip-172-31-2-2 html]# vim index.html
[root@ip-172-31-2-2 html]# 
[root@ip-172-31-2-2 html]# chkconfig httpd on
[root@ip-172-31-2-2 html]# 
```

Now, we right click on the running instance and say "Image > Create Image"; this will create a new AMI which will have the basic Amazon AMI plus `httpd` that we installed (and a simple html page that we created). However, we will still have to specify the `HTTP 80` port. 

**NOTE:** Port adding is infra level. OS and installed software is OS level. Infra level things aren't available in the AMI instances that we create.

-------------

#### Load Balancers

Load Balancers support both Application layer and Transport layer (of the OSI layer)

Basic supports both types of layer. Advanced is of type Application and Network (for transport layer).
