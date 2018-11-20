## Introduction
This project demonstrates the use of Ansible to build, operate and deploy basic web applications. It originated from a typical on-premise requirement, so although using AWS, the first aim is to build the reference architecture as though it was a typical on-premise static infrastructure environment.  However, ephemeral infrastructure considerations, i.e. dynamic inventory, are looked at also.

A key aim of the project is to use best practices throughout, including:
1. *Infrastructure as code:* CloudFormation templates to automate deployment of environments.
1. *Security practices:* SSH keys stored securely in Parameter Store.
1. *Environment Segregation:* Separation of test, staging and production environments to reduce risk of unintended playbook or command execution against production environment.
1. *Infrastructure Scalability:* Scalable web server infrastructure.
1. *Playbook Re-usability:* Reusable playbooks, with a scalable and extensible design, allowing deployment of different web applications.
1. *Access Control:* Control and audit of playbook execution in production.
1. *Deployment pipeline:* Version control and package deployment of Ansible components to environments.
1. *Zero-touch production deployment:* Removal of SSH access to production environment.

## Build steps
* Step 1 - [Add keys to parameter store](https://github.com/Alex-Burgess/AnsibleHelloWorld/wiki/Step-1:-Add-Keys-To-Parameter-Store)
* Step 2 -  [Build Infrastructure Stack](https://github.com/Alex-Burgess/AnsibleHelloWorld/wiki/Step-2:-Build-Stack)
* Step 3 - [Use Ansible to deploy demo web application to test environment](https://github.com/Alex-Burgess/AnsibleHelloWorld/wiki/Step-3:-Deploy-Demo-Web-App-To-Test)
* Step 4 - [Make simple update to demo web application](https://github.com/Alex-Burgess/AnsibleHelloWorld/wiki/Step-4:-Make-Simple-Demo-Web-Update)
* Step 5 - [Deploy additional web application](https://github.com/Alex-Burgess/AnsibleHelloWorld/wiki/Step-5:-Deploy-Additional-Web-Application)
* Step 6 - [How to use Dynamic Inventory with Ansible](https://github.com/Alex-Burgess/AnsibleHelloWorld/wiki/Step-6:-Ansible-Dynamic-Inventory)
* Step 7 - [Create and deploy new site using Ansible](https://github.com/Alex-Burgess/AnsibleHelloWorld/wiki/Step-7:-Create-and-deploy-new-site-using-Ansible)
* Step 8 - [Build and deploy a new web app](https://github.com/Alex-Burgess/AnsibleHelloWorld/wiki/Step-8:-Create,-Build-and-deploy-new-web-app)
* Step 9 - [Deploy web application to staging and prod](https://github.com/Alex-Burgess/AnsibleWebDemo/wiki/Step-9:-Deploy-web-application-to-staging-and-prod)
* Step 10 - [Full workflow when performing updates to web apps](https://github.com/Alex-Burgess/AnsibleWebDemo/wiki/Step-10:-Full-workflow-when-performing-updates-to-web-apps)
* Step 11 - [Deploy changes to Ansible playbooks](https://github.com/Alex-Burgess/AnsibleWebDemo/wiki/Step-11:-Deploy-changes-to-Ansible-playbooks)
