**AWS Step functions** : 
AWS Step Functions is a visual workflow service that helps developers use AWS services to build distributed applications, automate processes, orchestrate microservices, and create data and machine learning (ML) pipelines. AWS Step Functions is a serverless orchestration service that lets you integrate with AWS Lambda functions and other AWS services to build business-critical applications. Through Step Functions' graphical console, you see your application’s workflow as a series of event-driven steps.  
 
Step Functions are based on state machines and tasks. In Step Functions, a workflow is called a state machine, which is a series of event-driven steps. Each step in a workflow is called a state. A Task state represents a unit of work that another AWS service, such as AWS Lambda, performs. A Task state can call any AWS service or API.   

Step Functions has two workflow types. Standard workflows have exactly once workflow execution and can run for up to one year. This means that each step in a Standard workflow will execute exactly once. Express workflows, however, have at least one workflow execution and can run for up to five minutes. This means that one or more steps in an Express Workflow can potentially run more than once, while each step in the workflow executes at least once.

Use Cases
* Automate extract, transform, and load (ETL) processes
* Orchestrate large-scale parallel workloads
* Orchestrate microservices
* Automate security and IT functions
  


Resources / links  
1. * https://aws.amazon.com/step-functions/
1. * https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html



Express versus Standard state machines. ; Step functions; Parameter store. 

Transit gate; VPC peering