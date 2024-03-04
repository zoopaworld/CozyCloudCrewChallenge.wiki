Highly available resources switch to back up when a Failure occurs (examples Auto scaler, load balancer, Elastic IP, Route 53, CloudWatch). Aim is 99.9999% uptime.  Redundancy; Typically within availability zone and region

Fault-tolerant systems continue functioning without requiring a switch (i.e. its architecture is "fault-tolerant"). Examples (S3, RDS, SQS, SimpleDB) Aim is 0% downtime. Redundancy; Global level redundancy (typically across multiple regions)

Fault tolerance >> Highly Available (all Highly available architecture is not Fault-tolerant, but all Fault-tolerant systems are highly available)