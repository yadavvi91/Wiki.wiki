AWS Lecture 3

Difference between .pem, .ppk and id_rsa.pub etc. etc.

* https://stackoverflow.com/questions/17670446/what-is-the-difference-between-various-keys-in-public-key-encryption
* https://stackoverflow.com/questions/20367694/whats-the-difference-between-ppk-and-pem-where-pem-is-stored-in-amazons-ec2

We cannot access via password. We are using default AMI (i.e. the ones created by Amazon), which only works with SSH. Only when we create our own Image (similar to AMI), will we be able to connect using password.

We can do SSH using both the public DNS as well as public IP.
