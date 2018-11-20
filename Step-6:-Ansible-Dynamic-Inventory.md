# Dynamic Inventory
When working with cloud services, it is very likely that instances will be short lived and therefore maintaining static inventory files is laborious.  Dynamic inventory solves this problem.  Useful documentation on both [ansible](https://docs.ansible.com/ansible/latest/user_guide/intro_dynamic_inventory.html#example-aws-ec2-external-inventory-script) and [aws](https://aws.amazon.com/blogs/apn/getting-started-with-ansible-and-dynamic-amazon-ec2-inventory-management/) sites.

## Setup
After creating the ec2.py and ec2.ini files and assuming you have the boto module installed and the awscli configured with access keys, you can run the script locally.  (Note, I exlicitly used python3 to execute the script to quickly overcome so local issues)

```
$ python3 ec2.py --list
```

When using the dynamic inventory script on an instance, it's best practice to use an IAM instance profile instead of access keys.  The instance profile for this project just allowed `ec2:Describe*` as I was only looking to get ec2 inventory and not more.  On the instance ec2.py can be run with the default python setup:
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
$ ansible -i ec2.py -e 'ansible_ssh_user=apache' -m ping tag_Type_Webserver
```

## Further Commands
To run a command against multiple tags:
```
$ ansible -i ec2.py -e 'ansible_ssh_user=apache' -m ping "tag_Environment_test:&tag_Type_Webserver"
```

Or, a second option:
```
$ ansible -i ec2.py --limit "tag_Environment_test:&tag_Type_Webserver" -e 'ansible_ssh_user=apache' -m ping all
```

## Dynamic Inventory and Playbooks
When using dynamic inventory with playbooks, there are more considerations though.

Firstly the playbook host definition needs to be updated, e.g. to a set of tags:
```
vi myplay.yml
---
- hosts: tag_Environment_test:&tag_Type_Webserver
  serial: "{{ rolling_update_var | default('1') }}"
  become: yes
  tasks:
  ...
```

Next, we need to configure the group vars in alignment with the new dynamic method of grouping our hosts (Note group_vars should be at the same level as the ec2.py files):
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
ansible-playbook -i ec2.py myplay.yml
```

## Accommodating Dynamic Inventory and Static Inventory in the same Play
To facilitate the use of dynamic inventory in addition to static inventory, an option to provide a group name as an additional variable was made available in playbooks.  In practice you not naturally do this as you would be working with either static or dynamic.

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
ansible-playbook -i ec2.py site.yml -e 'dynamic_tag_var=tag_Environment_test:&tag_Type_Webserver'
```

## Current Solution
Using group_vars with dynamic inventory had a few challenges:
1. Specifying variables for each tag, had limitations with the intersection of environment (e.g. test) and server type (e.g. webservers).
1. Making a playbook available to both dynamic and static inventory meant maintaining two sets of group_vars.

In this situation, as I was using roles, a cleaner solution was to maintain two main site yml files, one for static and one for dynamic.

The static file, simply referenced the webservers hosts:
```
- name: Installation
  hosts: webservers
  roles:
    - web
```

And executed with the relevant web apps inventory file:
```
ansible-playbook -i inventories/testing/webappA_hosts site.yml
```

For the dynamic main playbook, I used j2 templating with extra vars specified at execution, to include the relevant variables files:
```
- name: Installation
  hosts: tag_Environment_{{ env }}:&tag_Type_Webserver:&tag_Application_{{ webapp }}
  vars_files:
    - inventories/{{ env }}/group_vars/all.yml
    - inventories/{{ env }}/group_vars/{{ webapp }}.yml
  roles:
    - web
```

Execution:
```
ansible-playbook -i ec2.py site_dynamic.yml -e "env=test webapp=webappA"
```

**Next: [Step 7 - Create and deploy new site using Ansible](https://github.com/Alex-Burgess/AnsibleHelloWorld/wiki/Step-7:-Create-and-deploy-new-site-using-Ansible)**
