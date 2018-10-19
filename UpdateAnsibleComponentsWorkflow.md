Useful command to update ansible project components.

NOTE: This doesn't remove files that were deleted.

NOTE 2: In time this should be replaced by the pipeline as we don't want to pulling files for each 1 test, 2 staging and 2 prod servers manually.

```
curl -L https://github.com/Alex-Burgess/AnsibleHelloWorld/tarball/poc-site-features | tar zx --wildcards "*/ansible/*yml" --strip-components=2
```
