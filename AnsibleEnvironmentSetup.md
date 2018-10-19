1. Get the Ansible Controller IPs:
    ```
    $ aws ec2 describe-instances --query 'Reservations[*].Instances[*].{PrivateIpAddress:PrivateIpAddress,  PublicIpAddress:PublicIpAddress, State:State.Name}' --filters 'Name=tag:Environment,Values=test' 'Name=tag:Type,Values=AnsibleController' 'Name=tag:Application,Values=AnsibleHelloWorld' 'Name=instance-state-name,Values=running'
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
    $ aws ec2 describe-instances --query 'Reservations[*].Instances[*].PrivateIpAddress' --filters 'Name=tag:Environment,Values=test' 'Name=tag:Type,Values=Webserver' 'Name=tag:Application,Values=AnsibleHelloWorld' 'Name=instance-state-name,Values=running' --output text

    vi inventories/testing/TEST_hosts
    ```
1. Basic test of configured servers: (Note put key in ansible user on AC, so can ssh and scp as ansible user.)
      ```
      $ ssh-agent bash
      $ ssh-add ~/.ssh/ansible_test
      $ cd /app/ansible/AnsibleWebDeployment
      $ ansible webservers -m ping -e 'ansible_ssh_user=apache'
      ```

      Note: You can run the command without host key checking as follows.  This only needs to be run once and then the host key is added.
      ```
      $ ansible webservers -m ping -e 'ansible_ssh_user=apache' --ssh-common-args='-o StrictHostKeyChecking=no'
      ```
1. Copy the webserver content to AC:
      ```
      $ cd /app/applications/
      $ curl -L https://github.com/Alex-Burgess/AnsibleHelloWorld/tarball/master | tar zx --wildcards "*/helloworld.com/*" --strip-components=1
      ```
1. Build webserver environment:
      ```
      $ ansible-playbook -i inventories/testing/TEST_hosts main.yml
      ```
1. Test the httpd installation:
http://<ip>/ansiblehelloworld.com/test_page2.html
or
http://ec2-<ip>.eu-west-1.compute.amazonaws.com

## Useful Information
### Describe Webserver Instances
```
$ aws ec2 describe-instances --query 'Reservations[*].Instances[*].{PrivateIpAddress:PrivateIpAddress,  PublicIpAddress:PublicIpAddress, State:State.Name}' --filters 'Name=tag:Environment,Values=test' 'Name=tag:Type,Values=Webserver' 'Name=tag:Application,Values=AnsibleHelloWorld' 'Name=instance-state-name,Values=running'
```

### Describe Ansible Controller Instances
```
$ aws ec2 describe-instances --query 'Reservations[*].Instances[*].{PrivateIpAddress:PrivateIpAddress,  PublicIpAddress:PublicIpAddress, State:State.Name}' --filters 'Name=tag:Environment,Values=test' 'Name=tag:Type,Values=AnsibleController' 'Name=tag:Application,Values=AnsibleHelloWorld' 'Name=instance-state-name,Values=running'
```
