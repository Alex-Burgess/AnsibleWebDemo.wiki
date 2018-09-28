
### Build whole Environment
      ```
      $ ansible-playbook -i inventories/testing/IT_hosts main.yml
      ```

### Via sudo
      ```
      $ sudo -u ansible /home/ansible/.local/bin/ansible-playbook -i inventories/testing/IT_hosts main.yml
      ```

### Test ping on servers of specified type
      ```
      $ ansible webservers -m ping
      ```

### Run command on servers of specified type
      ```
      $ ansible webservers -m command -a "hostname"
      ```

### Run shell commands on servers of specified type
      ```
      $ ansible webservers -a "hostname"
      ```

### Run command with become:
      ```
      $ ansible webservers -a "id" --become --become-user=root
      ```
