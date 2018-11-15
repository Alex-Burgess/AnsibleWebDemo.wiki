# Static Inventory
Notes on how static inventory works:

1. Each site/service has it's own inventory file, with one per environment. e.g.
    ```
    inventories/
      prod/
        webfarmA_hosts
      staging/
        webfarmA_hosts
      test/
        webfarmA_hosts
    ```
1. The inventory file defines groups based on purpose and geography/location.  e.g.
    ```
    [webservers:children]
    webfarmA

    [webfarmA:children]
    eu-west-1a-webservers
    eu-west-1b-webservers
    eu-west-1c-webservers

    [eu-west-1a-webservers]

    [eu-west-1b-webservers]
    10.0.1.170

    [eu-west-1c-webservers]
    10.0.2.138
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
    $ ansible-playbook -i inventories/test/webfarmA_hosts main.yml --limit eu-west-1a-webservers
    ```

# Host / Group Vars
For our web apps, we have a number of variables that need to be set.  This is done using  group_vars, so that they are automatically included in relation to the inventory file.
We have defined a top level group in each of the inventory files, which refers to the web app that is being deployed.  Groups have been defined for this web app group, e.g. `webfarmA.yml`.  There is also an All group, `all.yml`.

The inventory and group_vars directory is as follows:
```
inventories/
  prod/
  ...
  staging/
  ...
  test/
    webfarmA_hosts
    webfarmB_hosts
    group_vars/
      all.yml
      webfarmA.yml
      webfarmB.yml
```

*all.yml*
```
---
ansible_ssh_user: apache
ansible_ssh_private_key_file: /home/ansible/.ssh/ansible_test
```

*webfarmA.yml*
```
---
sites:
  - helloworld.com
  - monitoring.com

webfarm_tmp_root_path: /tmp/git_checkout/webfarmA
app_html_src_path: "{{ webfarm_tmp_root_path }}/sites/{{ site }}/html"
app_config_src_path: "{{ webfarm_tmp_root_path }}/sites/{{ site }}/config"
app_config_app_ini_file: "{{ app_config_src_path }}/app.ini.test"
web_farm_httpd_path: "{{ webfarm_tmp_root_path }}/config/httpd"
```

The configuration makes use of j2 templating to allow for efficient variable definition.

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
$ ansible-playbook -i inventories/test/webfarmA_hosts genericPlaybooks/restart.yml --extra-vars "rolling_update_var=1"
```
