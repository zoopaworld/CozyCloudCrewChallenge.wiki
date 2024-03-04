**Highly available** resources switch to back up when a failure occurs. Or scale to meet demand as needed.       
Examples include Auto scaler, load balancer, Elastic IP, Route 53, and CloudWatch.      
Aim is 99.9999% uptime.  Redundancy - Typically within availability zones and regions.

**Fault-tolerant** systems continue functioning without requiring a switch (i.e. its architecture is "fault-tolerant").   
Examples include S3, RDS, SQS, and SimpleDB.  
Aim is 0% downtime. Redundancy - Global level redundancy (typically across multiple regions)

Fault tolerance >> Highly Available (all Highly available architectures _are not_ Fault-tolerant, but all Fault-tolerant systems are highly available)

**Best Practices:**   
* Multi-AZ Deployment: Use multiple availability zones (AZs) within a region to enhance fault tolerance.
* Database Replication: Set up read replicas and automated backups for databases.
* Content Delivery Networks (CDNs): Cache content closer to users for faster access and better availability.
* Health Checks: Regularly monitor the health of resources and replace unhealthy instances.
* Immutable Infrastructure: Treat infrastructure as code and replace instances instead of patching them.      

![](https://github.com/zoopaworld/CozyCloudCrewChallenge/blob/f705b56b701717581a3c074dee3e9f38a83d82a5/multi%20tier%20architecture%20Ebuka%20.png)   
[Multi-tier solution architecture (webserver, database, & cache layer)] 

### Solution Explanation
Using the architecture from _Day 2_; the components for high availability are captured by the elastic beanstalk managed service. Cloudwatch and Route53 are also leveraged for application monitoring and DNS resolution. This ensures that the application is highly available. For Storage services, global-level infrastructure services such as RDS and S3 have been leveraged to ensure data availability and redundancy. This ensures high fault tolerance for our data. The data is also protected via a secure firewall to ensure unwarranted access is eliminated. 

    
_**Reference**_   
https://www.locuz.com/blog-details/building-resilient-cloud-infrastructure-ensuring-high-availability-fault-tolerance