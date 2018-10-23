Useful command to update ansible project components.

NOTE: In time this should be replaced by the pipeline as we don't want to pulling files for each 1 test, 2 staging and 2 prod servers manually.


Change to ansible directory:
```
$ cd /app/ansible
```

It may be necessary to clean all the files, but we want to keep the inventory:
```
$ rm AnsibleHelloWorld/*yml
$ rm -rf AnsibleHelloWorld/genericPlaybooks
```

Get latest files from github, without overwriting inventory files:
```
$ curl -L https://github.com/Alex-Burgess/AnsibleHelloWorld/tarball/poc-site-features | tar zx --wildcards "*/ansible/*" --exclude "*/inventories/*" --strip-components=2
```
