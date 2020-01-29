IaC is the process of writing the code of the provisioning and configuration steps of infrastructure components to automate its deployment in a repeatable and consistent manner.

The benefits of IaC are as follows:
* The standardization of infrastructure configuration reduces the risk of error.
* The code that describes the infrastructure is versioned and controlled in a source code manager.
* The code is integrated into CI/CD pipelines.
* Deployments that make infrastructure changes are faster and more efficient.
* There's better management, control, and a reduction in infrastructure costs.

The languages and tools used to code the infrastructure can be of different types; that is, scripting and declarative types.

## Scripting 
Bash, PowerShell, or any other languages that use the different clients (SDKs) provided by the cloud provider. 

**Problem** 
with these languages and tools is that they require a lot of lines of code because we need to manage the different states of the manipulated resources and it is necessary to write all of the steps of the creation or update of the desired infrastructure.

**Benefit**: very useful for tasks that automate repetitive actions to be performed on a list of resources (selection and query) or that require complex processing with a certain logic to be performed on infrastructure resources such as a script that automates the deletion of VMs that carry a certain tag. 

## Declarative type
Terraform and Vagrant, Ansible, Azure ARM template, PowerShell DSC, Puppet and Chef.
The user only has to write the final state of the desired infrastructure and the tool takes care of applying it.

In a cloud infrastructure, IaC is divided into several typologies:
* The deployment and provisioning of the infrastructure
* The server configuration and templating
* The containerization
* The configuration and deployment in Kubernetes

IaS practise and processes:
* Everything must be automated in the code
* The code must be in a source control manager:
* The infrastructure code must be with the application code:
* Separation of roles and directories - you can create one directory for provisioning and for configuring VMs and another directory that will contain the code for testing the integration of the complete infrastructure.
* Integration into a CI/CD process:
* The code must be idempotent - cripts must take into account the state of the infrastructure when running it and not generate an error if the resource to be created already exists or if a resource to be deleted has already been deleted
* To be used as documentation - The code of the infrastructure must be clear and must be able to serve as documentation.
* The code must be modular 
* Having a development environment: