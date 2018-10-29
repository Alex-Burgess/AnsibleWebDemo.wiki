## Introduction
This project demonstrates the use of Ansible to build, operate and deploy webserver environments. Although the project makes use of AWS for its infrastructure, the project originates from a typical on-premise infrastructure environment, so the AWS infrastructure is deployed in reasonably similar fashion to this.

The projects aim is to implement various components with best practices to:
- Provide a scalable webserver environment deployment design using Ansible
- Prevent/reduce the risk of unintended playbook or command execution against the production environment
- Provide control/audit of playbook execution in production

With the goals in mind, the core design concepts are the following:
1. *Environment segregation:* Separation of test, staging and production environments.  Ansible playbooks should be developed in a test environment and tested before execution against production)
1. *Playbook structure:* A scalable and extensible design allowing the deployment of different webserver environments.
1. *Deployment:* In this situation, we mean treating the deployment of the Ansible playbooks/project as a typical application, employing versioning and packaging best practices before deployment to production. Jenkins is likely to be employed. One consideration is to explore remove SSH access to production servers.
1. *Access control:* The expectation is to review the use of Ansible Tower to provide control over playbook and command execution in staging/production environments.

## Build steps
1. Add keys to parameter store - [steps](https://github.com/Alex-Burgess/AnsibleHelloWorld/wiki/AddKeysToParameterStore)
1. Create cloudformation stack that builds vpc, sgs, iam and instances for ansible controllers and webservers - [Build Stack](https://github.com/Alex-Burgess/AnsibleHelloWorld/wiki/BuildStack)
1. Deploy ansible environment - [Deploy](https://github.com/Alex-Burgess/AnsibleHelloWorld/wiki/AnsibleEnvironmentSetup)
1. Operate webserver environment (Run playbooks):
   1. [Useful Commands](https://github.com/Alex-Burgess/AnsibleHelloWorld/wiki/UsefulAnsibleCommands)
   1. [Ansible Inventory](https://github.com/Alex-Burgess/AnsibleHelloWorld/wiki/AnsibleInventory)
   1. [Update Ansible Components Workflow](https://github.com/Alex-Burgess/AnsibleHelloWorld/wiki/UpdateAnsibleComponentsWorkflow)
   1. [Update Web Content Workflow](https://github.com/Alex-Burgess/AnsibleHelloWorld/wiki/UpdateWebContentWorkflow)
