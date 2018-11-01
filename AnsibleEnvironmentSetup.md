1. Get the Ansible Controller IPs:
    ```
    $ aws ec2 describe-instances --query 'Reservations[*].Instances[*].{PrivateIpAddress:PrivateIpAddress,  PublicIpAddress:PublicIpAddress, State:State.Name}' --filters 'Name=tag:Environment,Values=test' 'Name=tag:Type,Values=AnsibleController' 'Name=tag:Application,Values=AnsibleWebDemo1' 'Name=instance-state-name,Values=running'
    ```
1. Copy Ansible files to Ansible controller:
    ```
    $ ssh ec2-user@<ansible_public_ip>
    $ sudo -i -u ansible
    $ cd /app/ansible/
    $ curl -L https://github.com/Alex-Burgess/AnsibleHelloWorld/tarball/master | tar zx --wildcards "*/ansible/*" --strip-components=2
    ```
1. Get Webserver IPs and update inventory file(s):
    ```
    $ aws ec2 describe-instances --query 'Reservations[*].Instances[*].{IP:PrivateIpAddress,AZ:Placement.AvailabilityZone}' --filters 'Name=tag:Environment,Values=test' 'Name=tag:Type,Values=Webserver' 'Name=tag:Application,Values=AnsibleWebDemo1' 'Name=instance-state-name,Values=running' --output text

    vi inventories/testing/helloworld.com_hosts
    ```
1. Basic test of configured servers:
    ```
    $ ssh-agent bash
    $ ssh-add ~/.ssh/ansible_test
    $ cd /app/ansible/AnsibleWebDeployment
    $ ansible webservers -m ping -e 'ansible_ssh_user=apache'
    ```

    Note: Host key cheking has been turned off in the ansible.cfg file.  If setting this as a default wasn't desired, it's possible to set this at the command line. After the first execution of the command with `StrictHostKeyChecking=no`, the host key is added to knowhosts and you can run the command without host key checking as follows.
    ```
    $ ansible webservers -m ping -e 'ansible_ssh_user=apache' --ssh-common-args='-o StrictHostKeyChecking=no'
    ```
1. Copy the webserver content to AC:
    ```
    $ cd /app/applications/
    $ curl -L https://github.com/Alex-Burgess/AnsibleHelloWorld/tarball/master | tar zx --wildcards "*/helloworld.com/*" --strip-components=1
    ```
1. Build webserver environment.  Note, the playbook is configured to run on one instance at a time, so this has been overriden to 2 instances at a time:
    ```
    $ cd /app/ansible/AnsibleWebDeployment
    $ ansible-playbook -i inventories/testing/helloworld.com_hosts main.yml --extra-vars "rolling_update_var=2"
    ```
1. The stack outputs a load balanced url for testing the httpd installation (e.g. http://demowebfarma-test-lb-1424222102.eu-west-1.elb.amazonaws.com/html/).  To retrieve this:
    ```
    $ aws cloudformation describe-stacks --stack-name demowebfarmA  --query 'Stacks[*].Outputs[?OutputKey==`TestStackLB`].OutputValue' --output text

    ```

## Useful Information
### Use Dynamic Inventory instead of Static inventory
See [Dynamic Ansible Inventory](https://github.com/Alex-Burgess/AnsibleHelloWorld/wiki/AnsibleInventory#dynamic-inventory) for more information.

### Describe Webserver Instances
```
$ aws ec2 describe-instances --query 'Reservations[*].Instances[*].{PrivateIpAddress:PrivateIpAddress,  PublicIpAddress:PublicIpAddress, State:State.Name}' --filters 'Name=tag:Environment,Values=test' 'Name=tag:Type,Values=Webserver' 'Name=tag:Application,Values=AnsibleWebDemo1' 'Name=instance-state-name,Values=running'
```

### Describe Ansible Controller Instances
```
$ aws ec2 describe-instances --query 'Reservations[*].Instances[*].{PrivateIpAddress:PrivateIpAddress,  PublicIpAddress:PublicIpAddress, State:State.Name}' --filters 'Name=tag:Environment,Values=test' 'Name=tag:Type,Values=AnsibleController' 'Name=tag:Application,Values=AnsibleWebDemo1' 'Name=instance-state-name,Values=running'
```
