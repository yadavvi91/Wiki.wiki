Elastic Beanstalk

```bash
2:50pm
    Environment health has transitioned from Pending to Ok. Initialization completed 9 seconds ago and took 2 minutes.
2:50pm
    Successfully launched environment: VishalFlipkart-env
2:50pm
    Application available at VishalFlipkart-env.u3beeh3can.us-east-2.elasticbeanstalk.com.
2:50pm
    Waiting for EC2 instances to launch. This may take a few minutes.
2:49pm
    Added instance [i-0a342578ab786e234] to your environment.
2:49pm
    Created EIP: 3.17.32.191
2:48pm
    Created security group named:
    awseb-e-gxriupxgts-stack-AWSEBSecurityGroup-17SLHVHBAN51F
2:48pm
    Environment health has transitioned to Pending. Initialization in progress (running for 13 seconds). There are no instances.
2:48pm
    Using elasticbeanstalk-us-east-2-683116224829 as Amazon S3 storage bucket for environment data.
2:48pm
    createEnvironment is starting.
```

This is how Elastic Beanstalk runs. It creates a Security Group, Elastic IP, EC2 instance, URLs etc. etc.

By default it creates a `T2-micro` instance.