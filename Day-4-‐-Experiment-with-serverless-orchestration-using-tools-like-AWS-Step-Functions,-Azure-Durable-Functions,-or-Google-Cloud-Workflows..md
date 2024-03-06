AWS Step Functions provides serverless orchestration for modern applications. Orchestration centrally manages a workflow by breaking it into multiple steps, adding flow logic, and tracking the inputs and outputs between the steps. AWS Step Functions allows you to seamlessly integrate with AWS Lambda functions and other AWS services to build business-critical applications.

**What are Step Functions' features?**
* Visual and easy-to-use workflow configuration
* Built-in error handling, timeouts, and parallel processing flow for distributed applications
* Direct integration with 220 AWS services and over 10,000 APIs
* Integrate with virtually any SaaS application directly from your workflow
* Coordination of distributed components
* Component Reusability enables robust and efficient application development
* Built-in error handling
* High availability and fault-tolerant workflows    

## Examples
### Simple timer example   
![Simple timer example](https://github.com/zoopaworld/CozyCloudCrewChallenge/blob/20149463accd5b2e6bf55d46c6ff79e702f8c11b/step%20functions%20simple.png)
A timer with a 10-second delay

### HelloWorld example
![Hello world example](https://github.com/zoopaworld/CozyCloudCrewChallenge/blob/20149463accd5b2e6bf55d46c6ff79e702f8c11b/step%20functions%20hello%20world%20example.png)   
A hello world example with 2 parallel state branching    

### Lamda orchestration service
![State machine configuration](https://github.com/zoopaworld/CozyCloudCrewChallenge/blob/6e3751639a3ce900e34f628667ba47aa755ebcdd/step%20functions%20stock.png)    
State machine configuration  

![Execution out using sample data](https://github.com/zoopaworld/CozyCloudCrewChallenge/blob/6e3751639a3ce900e34f628667ba47aa755ebcdd/step%20functions%20stock%202.png)   
Execution output using sample data



_**Resources / links**_    
1. https://catalog.workshops.aws/stepfunctions/en-US/introduction/workflows
1. https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html
1. https://youtu.be/QXh2WF1EJvs?si=JKPMVCbHobb7Y23K
1. https://docs.aws.amazon.com/step-functions/latest/dg/sample-lambda-orchestration.html