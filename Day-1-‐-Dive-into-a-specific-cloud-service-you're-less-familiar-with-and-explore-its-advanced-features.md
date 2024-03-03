## **AWS Step functions** :   
AWS Step Functions is a visual workflow service that helps developers use AWS services to build distributed applications, automate processes, orchestrate microservices, and create data and machine learning (ML) pipelines. AWS Step Functions is a serverless orchestration service that lets you integrate with AWS Lambda functions and other AWS services to build business-critical applications. Through Step Functions' graphical console, you see your application’s workflow as a series of event-driven steps.  
 
Step Functions are based on state machines and tasks. In Step Functions, a workflow is called a state machine, which is a series of event-driven steps. Each step in a workflow is called a state. A Task state represents a unit of work that another AWS service, such as AWS Lambda, performs. A Task state can call any AWS service or API.   

Step Functions has two workflow types. Standard workflows have exactly once workflow execution and can run for up to one year. This means that each step in a Standard workflow will execute exactly once. Express workflows, however, have at least one workflow execution and can run for up to five minutes. This means that one or more steps in an Express Workflow can potentially run more than once, while each step in the workflow executes at least once.

Use Cases
* Automate extract, transform, and load (ETL) processes
* Orchestrate large-scale parallel workloads
* Orchestrate microservices
* Automate security and IT functions  

**Resources / links **   
1. * https://aws.amazon.com/step-functions/
1. * https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html    



## **Parameter store ** 
Parameter Store, a capability of AWS Systems Manager, provides secure, hierarchical storage for configuration data management and secrets management. You can store data such as passwords, database strings, Amazon Machine Image (AMI) IDs, and license codes as parameter values. You can store values as plain text or encrypted data. You can reference Systems Manager parameters in your scripts, commands, SSM documents, and configuration and automation workflows by using the unique name that you specified when you created the parameter.   

**Key Features:**
* Secure Storage: Parameter Store ensures the security of your sensitive data.
* Plaintext, Encrypted, and Validated Parameters: You can store parameters in plaintext or encrypted form.
* Integration with Other AWS Services: Parameter Store seamlessly integrates with other AWS services and features.
* Tagging and Versioning: Organize and create tag parameters, and manage different versions of parameters.
* Parameter Policies: Assign policies to control access to parameters.
* Hierarchies and Labels: Organize parameters hierarchically and apply labels

**How can Parameter Store benefit my organization?**  
Parameter Store offers these benefits:
* Use a secure, scalable, hosted secrets management service with no servers to manage.
* Improve your security posture by separating your data from your code.
* Store configuration data and encrypted strings in hierarchies and track versions.
* Control and audit access at granular levels.
* Store parameters reliably because Parameter Store is hosted in multiple Availability Zones in an AWS Region.

**Use Cases:**
* Application Configuration: Store configuration settings for your applications.
* Secrets Management: Securely manage secrets like API keys, tokens, and passwords.
* AMI IDs: Use Parameter Store to store AMI IDs for EC2 instances.
* Hybrid and Multicloud Environments: Set up Parameter Store for hybrid environments.
* Edge Devices: Configure SSM Agent on edge devices using Parameter Store  

**Who should use Parameter Store?**
* Any AWS customer who wants to have a centralized way to manage configuration data.
* Software developers who want to store different logins and reference streams.
* Administrators who want to receive notifications when their secrets and passwords are or aren't changed.

**Resources / links   **   
1. https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html
1. https://www.rahulpnath.com/blog/aws-parameter-store/
1. https://medium.com/awesome-cloud/aws-difference-between-secrets-manager-and-parameter-store-systems-manager-f02686604eae   

**_## Further reading_**   
**## Transit gate VS VPC peering  ** 
Ref: https://medium.com/awesome-cloud/aws-difference-between-vpc-peering-and-transit-gateway-comparison-aws-vpc-peering-vs-aws-transit-gateway-3640a464be2d