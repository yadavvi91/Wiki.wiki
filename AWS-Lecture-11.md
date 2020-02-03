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