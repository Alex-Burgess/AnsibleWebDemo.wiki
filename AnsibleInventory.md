# Static Inventory
Notes on how static inventory works:

1. Each site/service has it's own inventory file, with one per environment. e.g.
    ```
    inventories/
      production/
        helloworld.com_hosts
      staging/
        helloworld.com_hosts
      testing/
        helloworld.com_hosts
    ```
1. The inventory file defines groups based on purpose and geography/location.  e.g.
    ```
    [eu-west-1a-webservers]
    10.0.0.147

    [eu-west-1b-webservers]

    [eu-west-1c-webservers]
    10.0.2.90

    [webservers:children]
    eu-west-1a-webservers
    eu-west-1b-webservers
    eu-west-1c-webservers
    ```
1. The playbook, defines that it is intended to be run against webservers: e.g.
    ```
    ---
    - name: Configuration
      hosts: webservers
      ...
      tasks:
        .. etc
    ```
1. It is then possible to run a command on specific groups, e.g. just one AZ:
    ```
    $ ansible-playbook -i inventories/testing/helloworld.com_hosts main.yml --limit eu-west-1a-webservers
    ```

# Host / Group Vars
As stated above, we have defined in our playbook that it will be run against instances in the webservers group.  Variables for this group can be defined in the inventory file as follows:
```
[webservers:vars]
ansible_ssh_user=apache
ansible_ssh_private_key_file=/home/ansible/.ssh/ansible_test
```

It's better practice to include the variables in a group_vars file.  A clear inventory and group_vars structure is below:
```
inventories/
  production/
    helloworld.com_hosts
    group_vars/
      webservers.yml
  staging/
    helloworld.com_hosts
    group_vars/
      webservers.yml
  testing/
    helloworld.com_hosts
    group_vars/
      webservers.yml
```

The webservers.yml configuration then includes the variables:
```
---
ansible_ssh_user: apache
ansible_ssh_private_key_file: /home/ansible/.ssh/ansible_test
```

# Rolling Updates
The playbooks have been written to update 2 instances at a time.  This is defined by using the serial keyword in the playbook. In this example, there is a default variable if a variable is not supplied e.g.
```
---
- hosts: webservers
  serial: "{{ rolling_update_var | default('1') }}"
  ... etc
```

Note: The serial value must be global for the entire playbook, so it cannot be set in a group_vars file.  One method of setting the variable is to user `-e | --extra-vars` at the command line on play execution.  For example, to perform the restart.yml play one instance at a time:
```
$ ansible-playbook -i inventories/testing/helloworld.com_hosts genericPlaybooks/restart.yml --extra-vars "rolling_update_var=1"
```

# Dynamic Inventory
When working with cloud services, it is very likely that instances will be short lived and therefore maintaining static inventory files is laborious.  Dynamic inventory solves this.  Useful documentation on both [ansible](https://docs.ansible.com/ansible/latest/user_guide/intro_dynamic_inventory.html#example-aws-ec2-external-inventory-script) and [aws](https://aws.amazon.com/blogs/apn/getting-started-with-ansible-and-dynamic-amazon-ec2-inventory-management/) sites.

After creating the ec2.py and ec2.ini files and assuming you have the boto module installed and the awscli configured with access keys, you can run the script locally.  To quickly overcome python issues, I needed to run it using python3 and not python2.

```
$ python3 ec2.py --list
```

However, when using the dynamic inventory script on an instance, it's best practice to use an IAM instance profile instead of access keys.  The instance profile for this project just allowed `ec2:Describe*`.  Also note, python version issues were not a problem so it can be run just as:
```
$ ec2.py --list
```

The ec2.ini file contains the configuration for use with the ec2.py script.  For this project there were some useful updates:
- Defined a region: `regions = eu-west-1`
- Exclude rds instances from inventory: `rds = False`
- Exclude elasti-cache instances from inventory: `elasticache = False`

If either rds or elastic-cache inventory was required, the IAM instance profile would need to allow actions for these services.

To run a ping command:
```
$ ansible -i ec2.py -e 'ansible_ssh_user=apache' -m ping tag_Name_HelloWorldWebserver
```

To run a command against multiple tags:
```
$ ansible -i ec2.py -e 'ansible_ssh_user=apache' -m ping "tag_Environment_test:&tag_Name_HelloWorldWebserver"
```

Or a second option:
```
$ ansible -i ec2.py --limit "tag_Environment_test:&tag_Name_HelloWorldWebserver" -e 'ansible_ssh_user=apache' -m ping all
```


When using dynamic inventory with playbooks, there are more considerations though.

Firstly the playbook host definition needs to be updated, e.g. to a set of tags:
```
---
- hosts: tag_Environment_test:&tag_Name_HelloWorldWebserver
  serial: "{{ rolling_update_var | default('1') }}"
  become: yes
  tasks:
  ...
```

Next, we need to configure the group vars in alignment with the new dynamic method of grouping our hosts:
```
vi group_vars/tag_Environment_test.yml
```
Content:
```
---
ansible_ssh_user: apache
ansible_ssh_private_key_file: /home/ansible/.ssh/ansible_test
```

Then Command:
```
ansible-playbook -i dynamicInventories/ec2.py genericPlaybooks/restart.yml
```

To facilitate the use of dynamic inventory in this project, an option to provide a group name as an additional variable was made available in playbooks.  In practice you not naturally do this as you would be working with either static or dynamic.

Playbook update:
```
---
- hosts: "{{ dynamic_tag_var | default('webservers') }}"
  serial: "{{ rolling_update_var | default('1') }}"
  become: yes
  tasks:
  - name: Start Apache
    service: name=httpd state=restarted
```

Command example:
```
ansible-playbook -i dynamicInventories/ec2.py genericPlaybooks/restart.yml -e 'dynamic_tag_var=tag_Environment_test:&tag_Name_HelloWorldWebserver'
```
