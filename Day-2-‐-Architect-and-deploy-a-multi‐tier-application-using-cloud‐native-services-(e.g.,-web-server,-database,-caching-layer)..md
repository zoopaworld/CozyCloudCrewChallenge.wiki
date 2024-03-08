Multi-tier solution architecture (webserver, database, & cache layer)   
![Multi-tier solution architecture (webserver, database, & cache layer)](https://github.com/zoopaworld/CozyCloudCrewChallenge/blob/f705b56b701717581a3c074dee3e9f38a83d82a5/multi%20tier%20architecture%20Ebuka%20.png)    

## Solution Architecture
I have designed a solution architecture within my vpc (virtual private cloud) that leverages managed servers with AWS Elastic Beanstalk. The managed servers handle the scalability and availability of the system. It also manages the application hosting.  

The application is connected to a relational database to handle application information and table storage and is also connected to a blob storage S3 via AWS Lambda.  Other services such as AWS Cognito and Active Directory are leveraged for IAM; CloudWatch for monitoring; WAF for firewall protection and Route53 for DNS management.    

> _AI assisted explanation_     
> At the heart of this architecture, there is an application that is hosted on AWS and accessible via both a Desktop client and a Mobile client. The application is designed to handle a large number of users, as indicated by the presence of Auto Scaling, Load Balancer, and EC2 (Elastic Compute Cloud) instances.

> To ensure high availability and reliability, the architecture includes several monitoring and security tools. AWS CloudWatch is used to monitor the application's performance and logs, while WAF (Web Application Firewall) is used to protect the application from web exploits and attacks. Additionally, the application uses Amazon Cognito for user authentication and authorization, which helps to manage user identities and access to the application.

> The application also includes several backend services, such as API Gateway, Lambda, Elastic cache, and RDS (Relational Database Service). API Gateway is used to create, publish, maintain, and monitor APIs at any scale, while Lambda is a serverless computing service that runs the application's code in response to events and automatically manages the underlying compute resources. Elastic cache is a caching system to enhance the retrieval of frequent in-memory data, while RDS is a relational database service that makes it easy to set up, operate, and scale a relational database in the cloud.

> Finally, the architecture includes some additional services, such as Active Directory, which is a directory service that enables users to locate resources and other users in a network, and Elastic Beanstalk, which is an easy-to-use service for deploying and managing applications in multiple languages, including Java, .NET, Node.js, PHP, Python, Ruby, and Go.

> Overall, this architecture provides a robust and scalable solution for hosting and managing a complex application in the cloud.      

## Deployment Steps    
_To be shown_

