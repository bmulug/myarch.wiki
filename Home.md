What is AWS responsibility vs us ?
CPU/Network/Physical etc

We need to take care of all these
Security
* IAM security 
* DB Credentials , Rotation
* Private subnet
* Security group , Access from who ?
* Encryption at REST
* Encryption transit (TLS)

Performance
* EBS type, IOPs, Server type, Memory 
* Read Replicas

High Availability
* How many AZs - Primary which AZ , which AZ standby ? 3rd AZ
* DNS
* Pipelines connectivity through DNS , App connectivity using DNS

Reliability
* Hygiene factors - Connections , Size , # of TCP/IP, Shared file space , PROCs

Resiliency
* Read Replicas?

* Cost Control
* Backup/snapshot/Transaction logs - cleanup
* Multi schema in Non-Prod

Disaster Recovery
* Backup, Schedule, Synchronous/Asynch , Multi region or Multi AZ ?
* Snapshots
* RTO 
* RPO

Operational Excellence
* Operability 
* Measurability 

Deployment
* CI
* CD