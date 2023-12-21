
## Deployment Overview
This section outlines the deployment architecture of the WebCube solution, explaining how various components are deployed and interact in the production environment.

## Environment Setup
Detailed steps for setting up the necessary infrastructure for different environments:

- **Development Environment:** Mainly did through local development for year 1, maybe can be improve through CI/CD & real dev deployment in the future.
- **Production Environment:** Deployed through OpsWebCube repository that stored Terraform code.

## Prerequires before using this project

First you will need to learn more about :  
<br>
 <img src="https://user-images.githubusercontent.com/31406378/108641411-f9374f00-7496-11eb-82a7-0fa2a9cc5f93.png" width="50" height="50"> 
[What is Terraform ?](https://developer.hashicorp.com/terraform/intro)                        <img src="https://wiki.deimos.fr/images/c/ce/Openstack-logo.png" width="50" height="50"> 
[What is OpenStack ?](https://www.openstack.org/)                           <img src="https://cdn.icon-icons.com/icons2/2407/PNG/512/docker_icon_146192.png" width="50" height="50"> 
[What is Docker ?](https://docs.docker.com/get-started/overview/)  

</br>

## Understanding the code & infra architecture

First of all, the infra conception was done through several ideas the first year of this project according to needs. 
You will see of course a **DNS** that will be used for the communication facilities between instances.  
The main part will be the **Web-App** instance that store a docker-compose which deploy 3 containers (nginx proxy, frontend, backend).  
There was an LSP server that wasn't deployed on this project but maybe can be used in the future (see source code of container [here](https://github.com/theolurat/eclipse.jdt.ls-docker)).  
We choose **MariaDB** database, so there is a server in the backend for that (which store data for application used purpose)
Then we choose to implement a **RabbitMQ** server that will manage compilation/test jobs and communicate with both **Compiler** that will create .jar files by compiling java code.  
Finally, we choose to use **NFS** server for the synchronisation of users code (/code) between web-app & compiler, so it will centralize and allow them to share files between each others.  

Actually, **7 instances were deployed**, but of course it's **scalable** so you can expand infra if needed.  

You should read attentively the OpsWebCube README.md file in order to understand the Terraform code :   
https://github.com/IDE-PFE-S9/OpsWebCube/blob/main/README.md  

## Understanding networking of the project

See network tabs below:

| Instance    | Public Network | Private Network |
| ----------- | -------------- | --------------- |
| dns         | True           | True            |
| web-app     | True           | True            |
| mariadb     | False          | True            |
| rabbitmq    | False          | True            |
| nfs         | False          | True            |
| compiler1   | False          | True            |
| compiler2   | False          | True            |

**Public Network  = 192.168.1.0/24**  
**Private Network = 172.24.0.0/24**

## Tips to manipulate Infra

In order to deploy infra follow Readme.md of OpsWebCube repository :  

**https://github.com/IDE-PFE-S9/OpsWebCube/blob/main/README.md#usage-with-gitlab-cicd-pipelines**

## Monitoring and Logging

Describing the monitoring and logging strategies implemented in WebCube:

    Monitoring Tools: [List of tools and their purpose in monitoring the infrastructure]
    Logging Practices: [Description of logging practices and tools used]

## Security Practices

Security is paramount. This section covers the security measures implemented:

    Security Measures: [Description of security measures in place]
    Best Security Practices: [List of best practices followed]

## Scaling and Performance Optimization

Guidelines and strategies for scaling the WebCube solution and optimizing its performance:

    Scaling Strategies: [Details on how WebCube can be scaled]
    Performance Optimization: [Tips and techniques for optimizing performance]

## Troubleshooting

Providing solutions to common deployment and infrastructure-related issues:

    Common Issue 1: Networks issues behind OpenStack solutions so instances are not launching as expected.
    Common Issue 2: [Description and resolution]
    [Additional issues and resolutions]
