# AWS Scalable Three-Tier Architecture

This project documents the evolution of a WordPress application from a single, monolithic EC2 instance into a highly available, self-healing, multi-tier cloud architecture on AWS.

---

## 📐 Architecture Diagram

![AWS 3-Tier Architecture Stage 5](<images/STAGE5 - ASG & ALB.png>)

> *Architecture design based on [Adrian Cantrill's AWS Elastic WordPress Evolution Lab](https://github.com/acantril/learn-cantrill-io-labs/tree/master/aws-elastic-wordpress-evolution).*

---

## Stage 1: Centralized Secrets & Monolithic Deployment

To establish solid security practices from the start, I configured AWS Systems Manager (SSM) Parameter Store to hold critical environment variables—including database credentials, endpoints, and identifiers (`DBUser`, `DBPassword`, etc.). Storing credentials securely in Parameter Store eliminated hardcoded secrets on the instance and set up the foundation for dynamic instance bootstrapping during scaling.

Using these parameters, I manually built a single-tier WordPress application on an Amazon EC2 Linux instance via the command line.

![SSM Parameter Store](<images/Screenshot 2026-08-03 214709.png>)

---

## Stage 2: Automated Instantiation via Launch Templates

After testing the manual setup, I terminated the original EC2 instance and transitioned to using AWS Launch Templates to automate server creation with minimal administrative overhead. 

However, at this stage, the infrastructure remained a monolithic single point of failure. Because the database engine and local application storage lived on the exact same instance, launching multiple instances for horizontal scaling was not yet possible without causing database syncing errors and data drift.

![Launch Template Details 1](<images/Screenshot 2026-08-03 215627.png>)
![Launch Template Details 2](<images/Screenshot 2026-08-03 215405.png>)

---

## Stage 3: Decoupling the Database Layer (Amazon RDS)

To enable true multi-tier scaling, I decoupled the database tier from the application server. I created a managed Amazon RDS (MySQL) database instance within isolated private subnets and updated Parameter Store with the new database endpoint.

With the database tier separated, the architecture transitioned into a 2-tier system. The database layer can now scale, backup, and manage failover independently of the compute instances.

![RDS Overview](<images/Screenshot 2026-08-03 223302.png>)
![RDS Private Subnets & Network](<images/Screenshot 2026-08-03 223355.png>)

---

## Stage 4: Shared File Storage with Amazon EFS

To ensure application state consistency across multiple web instances, I detached local media uploads from individual instances and mounted an Amazon Elastic File System (EFS) volume. This transformed the compute layer into a stateless web tier.

![EFS File System Overview](<images/Screenshot 2026-08-03 215939.png>)
![EFS Network Targets](<images/Screenshot 2026-08-03 220027.png>)

---

## Stage 5: High Availability & Elasticity

### 1. Application Load Balancer (ALB) & Traffic Distribution

To route incoming user web traffic efficiently, I created an internet-facing Application Load Balancer (`A4LWORDPRESSALB`) spanning three public Availability Zones (`us-east-1a`, `us-east-1b`, and `us-east-1c`). 

I configured an HTTP listener on port 80 to forward traffic to the target group `A4LWORDPRESSALBTG`, which continuously runs health checks to ensure traffic is only routed to healthy EC2 instances.

![ALB Overview and Multi-AZ Configuration](<images/Screenshot 2026-08-03 220147.png>)
![Target Group Health Checks](<images/Screenshot 2026-08-03 222551.png>)

### 2. Auto Scaling Group (ASG) & Dynamic Elasticity

To handle traffic spikes and eliminate single points of failure, I deployed an Auto Scaling Group (`A4LWORDPRESSASG`) with a capacity limit set between 1 and 3 instances. 

The ASG uses dynamic CloudWatch alarm policies (`WordpressHIGHCPU` and `WordpressLOWCPU`) to automatically scale EC2 capacity up or down based on load. It also monitors instance health and automatically replaces failed instances across multiple Availability Zones without human intervention.

![Auto Scaling Group Capacity & Settings](<images/Screenshot 2026-08-03 222653.png>)
![Auto Scaling Activity Logs & Alarm Triggers](<images/Screenshot 2026-08-03 222815.png>)
![Active Multi-AZ EC2 Instances](<images/Screenshot 2026-08-03 222918.png>)

### 3. Live Application Access via ALB DNS

To confirm the entire multi-tier pipeline is working end-to-end, the application is accessed directly through the public Application Load Balancer DNS endpoint (`a4lwordpressalb-1364061952.us-east-1.elb.amazonaws.com`) rather than hitting individual EC2 instance IP addresses.

![WordPress Application Live via ALB DNS](<images/Screenshot 2026-08-03 221651.png>)

---

## Key Takeaways
* Built multi-AZ fault tolerance for high availability.
* Secured database secrets using SSM Parameter Store without hardcoded credentials.
* Decoupled compute, database, and storage tiers for independent scaling.
