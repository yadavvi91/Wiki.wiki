#### AMI

OS Apps and Data - AMI (Amazon Machine Image)

#### Instance Type - RAM and CPU

* General Purpose -- Normal Server
* Memory Optimized -- Good RAM performance needed - e.g. Stock trading
* Storage Optimized -- Where you need good storage
* Compute Optimized -- CPU intensive operations
* GPU instance -- Graphics performance needed

---

EBS (Elastic Block Storage) -- type SSD/Magnetic

SSD types - 
* General Purpose
* Provisioned IOPS (I/O Performance)

--- 

#### Network 

#### Security

* Key based authentication

#### Firewall

Protects server from un-authorized access. This is like ID card access for employees is different from that of Cooks/Maids

---

#### Terminologies

* AZ - Availability Zones
* Instance - VM/Server - all are the same thing
* EBS (Elastic Block Storage) **NOTE:** Anything in AWS world with 'E' means Elastic

---

Steps for bringing up an instance -
1. OS (AMI)
2. Instance Type (RAM/CPU/Storage etc. etc.)
3. Configure Instance Details (free tier 10 instances)
    1. NOTE: without network we cannot access our instance.
    2. Sub-Network -> 65536 is allocated in the network.
    3. We cannot directly use the network, we should divide it into sub-nets.
    4. Default 1 network
    5. Default 2 sub-networks (equal to the number of datacenters in the zone)
4. Storage - Use only 8GB (only 30GB total is available).
5. Tags
6. Security Group - by default open port 22 for SSH in Linux, and RDP port (3389) for Windows.
7. Review instance launch

After this launch the instanct

---

To delete an instance

Instances -> Actions -> Instances -> Terminate