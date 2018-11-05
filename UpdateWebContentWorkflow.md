1. Create and checkout a new git branch on local machine:
    ```
    $ git checkout -b poc-site-features
    ```
1. Make changes to web content. e.g. edit index.html:
    ```
    vi index.php
    ...
    <font>new content</font>
    ...
    ```
1. Test content on local machine.  Run php server and browser to index.php.
    ```
    php -S localhost:8000
    ```
1. Commit changes to git on local machine:
    ```
    $ git add helloworld.com/httpContent/html/index.html
    $ git commit -m "Updating content of index.html"
    ```
1. Push changes to remote branch:
    ```
    $ git push -u origin poc-site-features
    ```
1. On test Ansible controller, run playbook to deploy changes to web servers:
    ```
    $ sudo -i -u ansible
    $ cd /app/ansible/AnsibleWebDeployment
    $ ansible-playbook -i inventories/testing/webfarmA_hosts main.yml -e "git_branch_var=poc-site-features"
    ```
1. Test load balancer url in browser: http://ansiblehelloworld-test-lb-1998216944.eu-west-1.elb.amazonaws.com/
