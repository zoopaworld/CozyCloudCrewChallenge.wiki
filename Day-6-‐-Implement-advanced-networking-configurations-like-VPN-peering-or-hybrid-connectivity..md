

![VPC peering between two (2) regions](https://github.com/zoopaworld/CozyCloudCrewChallenge/blob/906319aac3f8836ebe35aae0a3c5cebba157bd8b/Day%206%20-%20architecture%20diagram%20VPC%20peering.jpg)    
_VPC peering between two (2) regions_   


This architecture shows an EC2 instance in the us-east-2 region (Ohio), connected to the us-west-2 region (Oregon) over a peering connection. Additional access is set using the route tables to enable traffic flow, and setting the security groups for the EC2 and RDS instances to let traffic in from the external VPC resource.      

>  **_AI-assisted explanation_**     
> The image shows a diagram of a multi-region VPC peering setup between two Amazon Web Services (AWS) Virtual Private Clouds (VPCs) in the Ohio (us-east-2) and Oregon (us-west-2) regions.

> The VPC in the Ohio region has a CIDR block of 172.31.0.0/16 and has a public subnet with a CIDR block of 172.31.0.0/20. The VPC in the Oregon region has a CIDR block of 192.168.0.0/16 and has a public subnet with a CIDR block of 192.168.0.0/20 and a private subnet with a CIDR block of 192.168.0.0/25.

> The public subnets in both VPCs are connected to the internet via an internet gateway, which allows resources in the public subnets to be accessible from the internet.

> The VPCs are peered together using a VPC peering connection, which allows resources in both VPCs to communicate with each other as if they were in the same network. The VPC peering connection is represented by the arrow connecting the two VPCs.

> The diagram also shows two Amazon Elastic Compute Cloud (EC2) instances, one in each VPC, and an Amazon Relational Database Service (RDS) instance in the Oregon VPC. The EC2 instances and the RDS instance are represented by the Amazon EC2 and Amazon RDS icons, respectively.

> Overall, the diagram shows a typical multi-region VPC peering setup in AWS, which allows resources in different regions to communicate with each other securely and efficiently. This setup can be useful for disaster recovery, data replication, and low-latency connectivity between regions.    

## Deployment steps
1. Create VPC or use the default from two regions of choice (for this I picked us-west-2 and us-east-2)
1. Create public subnet and private subnets in both your VPCs
1. Configure the route tables for your public and private subnet, attaching an internet gateway as needed. 
1. Create an EC2 instance within public subnet
1. Create RDS instance with a private subnet
1. Create a peering connection between both VPCs
1. Accept peering request from requestor to acceptor
1. Configure route tables for both VPCs to allow peering connection traffic. 
1. Configure the route table of RDS to allow traffic from external EC2 traffic
1. Configure the route table of EC2 to be able to send traffic to RDS
1. Test connection.      


![](https://github.com/zoopaworld/CozyCloudCrewChallenge/blob/bdb580fbfaa91d2a96d804a98753c90c52de01da/Day%206%20-%20EC%40%20ohio.png)     
![](https://github.com/zoopaworld/CozyCloudCrewChallenge/blob/bdb580fbfaa91d2a96d804a98753c90c52de01da/Day%206%20-%20pcx.png)    
![](https://github.com/zoopaworld/CozyCloudCrewChallenge/blob/bdb580fbfaa91d2a96d804a98753c90c52de01da/Day%206%20-%20route%20table.png)     
![](https://github.com/zoopaworld/CozyCloudCrewChallenge/blob/bdb580fbfaa91d2a96d804a98753c90c52de01da/Day%206%20-%20route%20table%202.png)     
![](https://github.com/zoopaworld/CozyCloudCrewChallenge/blob/bdb580fbfaa91d2a96d804a98753c90c52de01da/Day%206%20-%20RDS.png)    
![](https://github.com/zoopaworld/CozyCloudCrewChallenge/blob/bdb580fbfaa91d2a96d804a98753c90c52de01da/Day%206%20-%20RDS%202.png)      
![](https://github.com/zoopaworld/CozyCloudCrewChallenge/blob/5bc5d7399e282c3494222b7f6eb82ef6c8f7d4f4/Day%206%20-%20ec2-rds.png)     



_**Resources / links**_
1. https://stackoverflow.com/questions/59416491/connect-to-rds-in-a-different-region-from-ec2-instance
1. https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/tutorial-connect-ec2-instance-to-rds-database.html

