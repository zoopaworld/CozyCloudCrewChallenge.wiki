## Identity Federation in AWS     
Identity federation is a system of trust between two parties to authenticate users and convey information needed to authorize their access to resources. Here’s how it works:    
1.	Identity Provider (IdP): The IdP is responsible for user authentication. It verifies user identities and provides authentication tokens.
2.	Service Provider (SP): The SP controls access to resources (such as services or applications). It relies on the IdP to authenticate users and receive information about them.
3.	Assertion: After authenticating a user, the IdP sends an assertion to the SP. This assertion contains the user’s sign-in name and other attributes necessary for establishing a session and determining resource access.   

**AWS offers solutions for federating different user groups:**    
**Workforce Federation:**
* AWS IAM Identity Center: Ideal for defining federated access permissions based on group memberships in a centralized directory.
* AWS Identity and Access Management (IAM): Suitable for managing permissions based on user attributes or multiple directories.   

**Customer-Facing Applications:**
* Use SAML 2.0, Open ID Connect (OIDC), or OAuth 2.0 to add federation support to web and mobile applications.      

![](https://github.com/zoopaworld/CozyCloudCrewChallenge/blob/9b19ab8f1119654f25ccd64669a3b7cb9fe9ad86/Day%207%20Identity%20federation%202.png)    
Identity federation using security token and AWS cognito
 
![](https://github.com/zoopaworld/CozyCloudCrewChallenge/blob/9b19ab8f1119654f25ccd64669a3b7cb9fe9ad86/Day%207%20Identity%20federation.png)   
Cognito federated services using multiple IDPs and serving multiple applications     


## Advanced Threat Detection with Amazon GuardDuty
Amazon GuardDuty is a threat detection service that continuously monitors AWS accounts and workloads for malicious activity and unauthorized behavior.    
**Key features:**
* Machine Learning: GuardDuty uses ML, anomaly detection, and threat intelligence to identify and prioritize potential threats.
* Security Findings: Detailed security findings help with visibility and remediation.
* Integration: Works seamlessly with IAM permissions and policies for federated users and roles across all AWS accounts.   

GuardDuty complements other services like AWS Security Hub, which provides a comprehensive view of security alerts and compliance status.     

![](https://github.com/zoopaworld/CozyCloudCrewChallenge/blob/9b19ab8f1119654f25ccd64669a3b7cb9fe9ad86/Day%207%20Guard%20duty.png)     
Amazon Guard duty for intelligent threat detection      



## Key services learned / explored    

**Access versus Authorization:** Access and authorization are two important concepts in security. Access refers to the ability to access a resource, while authorization refers to the permissions that determine what actions can be performed on a resource. For example, you may have access to a file, but you may not have permission to modify it.    

**Amazon WAF (Shield):** Amazon WAF (Web Application Firewall) is a service that helps protect your web applications from common web exploits and attacks. It allows you to create rules to block or allow traffic based on IP addresses, HTTP headers, and other criteria. Shield is a related service that provides additional protection against distributed denial-of-service (DDoS) attacks.    

**Amazon GuardDuty:** Amazon GuardDuty is a threat detection service that continuously monitors your AWS accounts and workloads for malicious activity and unauthorized behavior. It uses machine learning, anomaly detection, and other techniques to identify potential threats and sends alerts to help you respond quickly.    

**Secrets Manager:** AWS Secrets Manager is a service that helps you manage secrets, such as API keys, passwords, and certificates, for your applications. It allows you to store, rotate, and retrieve secrets securely, and integrates with other AWS services to help you enforce security policies and best practices.    

**Key Management Service:** AWS Key Management Service (KMS) is a service that allows you to manage cryptographic keys for your applications. It enables you to create, store, and manage the keys used to encrypt and decrypt data, and integrates with other AWS services to provide encryption and decryption functionality.    

**AWS IAM:** AWS Identity and Access Management (IAM) is a service that allows you to manage access to AWS resources and services. It enables you to create and manage users, groups, roles, and permissions, and provides a centralized way to control who can access what resources in your AWS account.    

**AWS Organizations:** AWS Organizations is a service that allows you to manage multiple AWS accounts as a single entity. It enables you to create and manage organizational units (OUs), move accounts between OUs, and apply policies to groups of accounts. It also provides consolidated billing and account management functionality.     

**AWS Identity Center:** AWS Identity Center is a service that allows you to manage identity and access for your applications and services. It provides a centralized way to manage users, groups, and permissions, and integrates with other AWS services to provide secure access and authentication functionality.    

**AWS Directory Service:** AWS Directory Service is a service that allows you to set up and manage directory services in the cloud. It enables you to create and manage directories based on Microsoft Active Directory, Amazon Cloud Directory, and other directory services, and integrates with other AWS services to provide secure access and authentication functionality.     

**AWS AD Connector:** AWS AD Connector is a service that allows you to connect your on-premises Microsoft Active Directory (AD) to AWS. It enables you to manage access to AWS resources and services using your existing AD credentials and integrates with other AWS services to provide secure access and authentication functionality.     

**AWS SSO:** AWS Single Sign-On (SSO) is a service that allows you to manage access to multiple AWS accounts and applications using a single set of credentials. It enables you to create and manage users, groups, and permissions and integrates with other AWS services to provide secure access and authentication functionality.     

**AWS Cognito:** AWS Cognito is a service that allows you to manage user identity and access for your mobile and web applications. It enables you to create and manage user pools, authenticate users, and synchronize data across devices, and integrates with other AWS services to provide secure access and authentication functionality.    

**Resources / links**
1. https://aws.amazon.com/identity/federation/
1. https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers.html
1. https://jumpcloud.com/blog/aws-iam-vs-aws-sso
