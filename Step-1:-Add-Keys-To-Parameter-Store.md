The Ansible setup requires the creation and distribution of keys to enable ssh between hosts.  As there is no separation between environments at the network level, the isolation is achieved by using a different key for each environment.  So, there are 3 keys, one each for test, staging and prod.  The AWS Parameter Store is used to store the keys as it's free, supports a hierarchical structure as well as encryption.

A pre-requisite for this task, is that the user (or script, or instance) must have IAM permissions for ssm command execution.  Additionally, the procedure to create keys for all environments extends to roughly 10 commands, so is a prime candidate for automation, however for clarity the full manual steps have been shown.

To add the keys to the Parameter Store:
1. Create the key:
    ```
    $ mkdir /tmp/ansible
    $ ssh-keygen -f /tmp/ansible/ansible_test -C ansible_test -b 2048 -t rsa -q -N ""
    ```
1. Add a the key to the parameter store:
    ```
    aws ssm put-parameter --name "/Ansible/HelloWorld/test/private_key" --value "`cat /tmp/ansible/ansible_test`" --type SecureString
    aws ssm put-parameter --name "/Ansible/HelloWorld/test/public_key" --value "`cat /tmp/ansible/ansible_test.pub`" --type SecureString
    ```
1. Check the get (if you have permission):
    ```
    $ aws ssm get-parameter --name "/Ansible/HelloWorld/test/private_key" --with-decryption
    ```
1. Delete the local key:
    ```
    rm -Rf /tmp/ansible
    ```
1. Repeat the process for additional environments substituting *staging* and *prod* for test.  (See [Additional Parameter Store Information](https://github.com/Alex-Burgess/AnsibleHelloWorld/wiki/Additional-Parameter-Store-information) for the full command list if required.)


**Next: [Step 2 - Build Infrastructure Stack](https://github.com/Alex-Burgess/AnsibleHelloWorld/wiki/Step-2:-Build-Stack)**
