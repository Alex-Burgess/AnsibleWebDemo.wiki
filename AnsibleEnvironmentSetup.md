1. Update inventory file(s), e.g. IT_hosts, STAGING_hosts, etc.
1. Copy Anisble files to Ansible controller:
      ```
      $ cd AnsibleHelloWorld
      $ scp -r ansible/AnsibleHelloWorld ansible@xx.xxx.xx.xxx:/app/ansible/
      ```
1. Basic test of configured servers: (Note put key in ansible user on AC, so can ssh and scp as ansible user.)
      ```
      $ ssh ansible@<ip>
      $ sudo -i -u ansible
      $ ssh-agent bash
      $ ssh-add ~/.ssh/ansible
      $ cd /app/ansible/AnsibleHelloWorld
      $ ansible webservers -m ping
      ```
1. Copy the webserver content to AC:
      ```
      $ scp -r helloworld.com ansible@xx.xxx.xx.xxx:/app/applications/
      ```
1. Build webserver environment:
      ```
      $ ansible-playbook -i inventories/testing/IT_hosts main.yml
      ```
1. Test the httpd installation:
http://<ip>/ansiblehelloworld.com/test_page2.html
or
http://ec2-<ip>.eu-west-1.compute.amazonaws.com
