AWS Lecture 2

In this chapter we will see instances based on pricing point.

There are other types of instances -
1. On-Demand instance - Normal one that we are creating is on demand.
2. Spot instance - Amazon has spare servers, it auctions this. Pricing can vary based on time. (Not a free service).
3. Dedicated instance - Entire rack in a datacenter (i.e. one hardware resource for you). It costs more money.
4. Reserved instance - If we want to use it for 1 year, on-demand instances cost per hour, whereas reserved instances are kind of cheaper.
5. Dedicated hosts - Not just a rack, entire machine is for you.

VPC - 

SubNets - Numbers of datacenters in that zone (by default).

Auto assign Public IP - gives a public IP to our instance. Without this we cannot access the instance over Internet.

Placement group - Different instances in different machine (spread), different instances in same machine (cluster).

Capacity Reservation - Normal EC2 instances we want to reserve for some time. We will get some discount. For e.g. some thing like a Flipkart which needs some instances for a week or two during sale. They don't need dedicated rack/server (i.e. hardware), just the EC2 instances.

Shutdown behaviour - "Terminate" on shutdown or just "Stop" on shutdown.

IAM Role - for e.g. S3 permissions to access EC2 and vice-versa

Enabling termination protection - Terminate button will get disabled. (Not exactly. The termination button has to be enabled before we can terminate an instance)

Monitoring - Basic is available, advanced costs you.

Tenancy - this is the "Dedicated instance, Dedicated host OR Shared" part that we saw before.

Elastic Inference - More RAM + performance

T2/T3 unlimited - More sizing for e.g. T2 micro etc.

Userdata - Some script to run over here (you as in the user gives this, not AWS). This runs only once, when the server is instantiated. There can be things like installing `httpd` server. **NOTE:** If there are more than 1 instance, these scripts would be run on every instance.

---

### Add Storage 

Delete on Termination - This will delete the harddisk(EBS) when the EC2 instance is terminated.

---

The harddisk is only EBS (i.e. the software that we install is also in EBS). So theorectically, if we have not done "Delete on Termination" for EBS, even though our EC2 instance is down, EBS can still be recovered. **NOTE:** Even if we do a "Delete on Termination" (???) there are Rest APIs using which we can get data from the EBS even when the instance is terminated.
