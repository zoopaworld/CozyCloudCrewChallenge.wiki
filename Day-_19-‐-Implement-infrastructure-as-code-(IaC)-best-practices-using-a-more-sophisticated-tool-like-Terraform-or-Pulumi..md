**Terraform** is an _infrastructure as code (IaC)_ tool that empowers you to define, create, modify, and manage your cloud and on-premises resources in a consistent and efficient manner.

### **Definition and Purpose:**

* **Infrastructure as Code (IaC)**: Terraform allows you to express your infrastructure requirements using human-readable configuration files. These files describe the desired state of your infrastructure components, such as virtual machines, networks, storage, and more. 
* **Declarative Approach**: You define what you want, and Terraform figures out how to achieve it. It’s like telling a chef what dish you want, and they handle the cooking process.
* **Consistency and Scalability**: Terraform ensures that your infrastructure remains consistent across environments (development, staging, production) and scales seamlessly.       

![Infrastructure as code - overview](https://github.com/zoopaworld/CozyCloudCrewChallenge/blob/99feff2d6c2fb1b98e4fefda1f10178518433950/AExplanation-of-how-IaC-works.jpg)       
Fig 1: Infrastructure as a code      

### **How Terraform Works**       
**Providers:**    
 Terraform interacts with cloud platforms and services through their APIs. Providers enable Terraform to work with various platforms (e.g., AWS, Azure, Google Cloud, Kubernetes) by providing resource definitions.      

![Terraform](https://github.com/zoopaworld/CozyCloudCrewChallenge/blob/99feff2d6c2fb1b98e4fefda1f10178518433950/Eterraform-1.png)     
Fig 2: Terraform          

![Terraform Config Files](https://github.com/zoopaworld/CozyCloudCrewChallenge/blob/99feff2d6c2fb1b98e4fefda1f10178518433950/Dterraform-config-files-e1605834689106.png)       
Fig 3: Terraform config files    
   
### **Workflow**    

* **Write**: You define resources in configuration files (e.g., VMs, security groups, load balancers) across multiple cloud providers.
* **Plan**: Terraform generates an execution plan based on your configuration and existing infrastructure. It shows what changes it will make.
* **Apply**: Upon approval, Terraform applies the changes in the correct order, respecting resource dependencies. For example, it recreates a VPC before scaling VMs.     

**State File**: Terraform maintains a state file that tracks the real infrastructure. It acts as a source of truth, helping Terraform determine necessary changes.      

![Terraform Lifecycle](https://github.com/zoopaworld/CozyCloudCrewChallenge/blob/99feff2d6c2fb1b98e4fefda1f10178518433950/Bterraform-lifecycle.png)  
Fig 4: Terraform lifecycle         

![Terraform API Calls](https://github.com/zoopaworld/CozyCloudCrewChallenge/blob/99feff2d6c2fb1b98e4fefda1f10178518433950/CTerraform-provider-api-call.png)       
Fig 5: Terraform API calls    

### **Why Use Terraform?**
* **Immutable Infrastructure**: Terraform treats infrastructure as immutable. Instead of modifying existing resources, it recreates them. This simplifies upgrades and changes.
* **Versioning and Reusability**: Configuration files are versioned, allowing collaboration and reuse across projects.
* **Multi-Cloud and Hybrid Environments**: Terraform works across various cloud providers and on-premises environments.
* **Consistent Workflow**: Whether you’re provisioning a single VM or a complex architecture, Terraform provides a consistent process.  
    
**Resources**

[https://developer.hashicorp.com/terraform/tutorials/aws-get-started/infrastructure-as-code](https://developer.hashicorp.com/terraform/tutorials/aws-get-started/infrastructure-as-code)     
[https://geekflare.com/terraform-for-beginners/](https://geekflare.com/terraform-for-beginners/)      
[https://k21academy.com/terraform-iac/terraform-beginners-guide/](https://k21academy.com/terraform-iac/terraform-beginners-guide/)    
[https://www.youtube.com/watch?v=l5k1ai_GBDE&ab_channel=TechWorldwithNana](https://www.youtube.com/watch?v=l5k1ai_GBDE&ab_channel=TechWorldwithNana)    
