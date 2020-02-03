```bash
[ec2-user@ip-172-31-17-160 ~]$ sudo -i
[root@ip-172-31-17-160 ~]# man sudo
[root@ip-172-31-17-160 ~]# 

[root@ip-172-31-17-160 ~]# yum install httpd
Loaded plugins: priorities, update-motd, upgrade-helper
Resolving Dependencies
--> Running transaction check

[root@ip-172-31-17-160 ~]# rpm -qa httpd
httpd-2.2.34-1.16.amzn1.x86_64
[root@ip-172-31-17-160 ~]# 

[root@ip-172-31-17-160 ~]# service httpd status
httpd is stopped
[root@ip-172-31-17-160 ~]# service httpd start
Starting httpd:                                            [  OK  ]
[root@ip-172-31-17-160 ~]# 
```
Now it shows the first page for httpd

```bash
[root@ip-172-31-17-160 ~]# cd /var/www/html
[root@ip-172-31-17-160 html]# vim index.html
[root@ip-172-31-17-160 html]# cd ~
[root@ip-172-31-17-160 ~]# service httpd stop
Stopping httpd:                                            [  OK  ]
[root@ip-172-31-17-160 ~]# service httpd start
Starting httpd:                                            [  OK  ]
[root@ip-172-31-17-160 ~]# cd -
/var/www/html
```

Now we can see whatever is there in index.html

Now, download a free HTML template website from https://www.free-css.com/free-css-templates/page250/onnext and copy the contents to /var/www/html. When we restart the service, it will show the css template website.

```bash
[root@ip-172-31-17-160 www]# mkdir website
[root@ip-172-31-17-160 www]# cd website/
[root@ip-172-31-17-160 website]# ls
[root@ip-172-31-17-160 website]# wget https://www.free-css.com/free-css-templates/page250/onnext
--2020-02-03 02:49:22--  https://www.free-css.com/free-css-templates/page250/onnext
.....
[root@ip-172-31-17-160 website]# unzip onnext.zip 
Archive:  onnext.zip
   creating: onnext/
   creating: onnext/css/
  inflating: onnext/css/animate.css  
.....
[root@ip-172-31-17-160 website]# ls
onnext  onnext.zip
[root@ip-172-31-17-160 website]# cd onnext
[root@ip-172-31-17-160 onnext]# ls
css  fonts  images  index.html  js  mail  style.css  uploads
[root@ip-172-31-17-160 onnext]# cd ../../
[root@ip-172-31-17-160 www]# ls
cgi-bin  error  html  icons  website

[root@ip-172-31-17-160 www]# cp -R website/onnext/* html/
cp: overwrite ‘html/index.html’? y
[root@ip-172-31-17-160 www]# service httpd restart
Stopping httpd:                                            [  OK  ]
Starting httpd:                                            [  OK  ]
[root@ip-172-31-17-160 www]# 
```