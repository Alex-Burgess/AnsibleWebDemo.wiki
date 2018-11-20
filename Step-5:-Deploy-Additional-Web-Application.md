Now to demonstrate re-usability playbooks by deploying webappA.


Merge in require informaiton from this page. [Ansible Inventory](https://github.com/Alex-Burgess/AnsibleHelloWorld/wiki/AnsibleInventory)

What is webappA - Structural components.

- Stack. New parameters file for webappA. Deploy stack
```
cd /Users/alexburgess/Development/AnsibleWebDemo/cloudformation
aws cloudformation create-stack \
 --stack-name WebAppA \
 --template-url https://s3.amazonaws.com/ansible-hello-world/cloudformation/webservers.template \
 --parameters file://params_webappA.json \
 --capabilities CAPABILITY_NAMED_IAM
```

- Inventory
Get webappA test webservers:
```
$ aws ec2 describe-instances --query 'Reservations[*].Instances[*].{IP:PrivateIpAddress,AZ:Placement.AvailabilityZone}' --output text --filters 'Name=instance-state-name,Values=running' 'Name=tag:Type,Values=Webserver' 'Name=tag:Environment,Values=test' 'Name=tag:WebApp,Values=webappA'  

vi inventories/test/webappA_hosts
```

- Group_vars
Note that in the webappA_hosts file, webservers has a child group of webappA.  This ensures that the webappA group_vars is used.  (Note there isn't a group_vars file for ansiblewebdemo as it used the default roles variables.)

- Webapp config
Web app A config, has multiple hosts.  THe two hosts are defined in vhost.conf.
Runnign helloworld.com on port 80 and monitoring.com on port 8080.

- Sites
Site are populated under sites/ in the root of the project.  Sites could easily moved into their own repository.


Run ansible playbook
Files are already deployed.
ansible-playbook -i inventories/test/webappA_hosts site.yml


Test local host:
http://54.76.3.221
http://54.76.3.221:8080/monitoring/

Application load balancers
Load balancers are rules:
```
aws cloudformation describe-stacks --query 'Stacks[*].Outputs[?OutputKey==`URL`].OutputValue' --output text --stack-name WebAppA
http://webappA-test-1903552920.eu-west-1.elb.amazonaws.com
```

monitoring rule:
http://webappa-test-1903552920.eu-west-1.elb.amazonaws.com/monitoring/


We haven't changed playbook.  We'ved added config for new webapp only.

**Next: [Step 6 - How to use Dynamic Inventory with Ansible](https://github.com/Alex-Burgess/AnsibleHelloWorld/wiki/Step-6:-Ansible-Dynamic-Inventory)**
