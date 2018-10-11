The ansible setup requires the creation and distribution of keys to enable ssh between hosts.

## Key Creation - Manual steps
How to add a key to the parameter store:

1. Create the key:
    ```
    $ mkdir /tmp/ansible
    $ ssh-keygen
    Generating public/private rsa key pair.
    Enter file in which to save the key (/Users/myuser/.ssh/id_rsa): /tmp/ansible/ansible_test
    Enter passphrase (empty for no passphrase):
    Enter same passphrase again:
    Your identification has been saved in /tmp/ansible/ansible_test.
    Your public key has been saved in /tmp/ansible/ansible_test.pub.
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
1. Delete the key:
    ```
    rm -Rf /tmp/ansible
    ```
1. Repeat for all environments, i.e. staging and prod.  The end result is as follows:
    ```
    $ aws ssm describe-parameters --query Parameters[*].Name
    [
        "/Ansible/HelloWorld/prod/private_key",
        "/Ansible/HelloWorld/prod/public_key",
        "/Ansible/HelloWorld/staging/private_key",
        "/Ansible/HelloWorld/staging/public_key",
        "/Ansible/HelloWorld/test/private_key",
        "/Ansible/HelloWorld/test/public_key"
    ]
    ```

## Automated Key Creation
In reality we have to manage 3 keys (test, staging, prod) and so creating and managing keys could become a repetitive process.  There are also security considerations, e.g. preventing the production key from ever being exposed (more thought).

Bash script?
Cloudformation stack?
Build machine?

## IAM Policy for EC2 to get parameters
