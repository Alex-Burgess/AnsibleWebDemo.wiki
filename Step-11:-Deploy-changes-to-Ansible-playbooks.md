Placeholder to show how pipeline deploys updates to ansible.

## Manual update of playbooks on server
Useful commands to update ansible project components. It may be necessary to clean all the files, but we want to keep the inventory:
```
$ cd /app/ansible
$ rm AnsibleHelloWorld/*
$ rm -rf AnsibleHelloWorld/roles
$ rm -rf AnsibleHelloWorld/genericPlaybooks
```

Get latest files from github, without overwriting inventory files:
```
$ curl -L https://github.com/Alex-Burgess/AnsibleHelloWorld/tarball/poc-site-features | tar zx --wildcards "*/ansible/*" --exclude "*/inventories/*" --strip-components=2
```
