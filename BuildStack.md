The cloudformation stack templates the building of the environment(s).  It allows for the POC environment to be torn down and rebuilt as required.  

1. Update Params file.
AMIs
Spot or not
A choice of up to 3 environments, Test, Staging, Prod.

1. Upload CloudFormation template to repo bucket (replace bucket with own bucket):
      ```
      $ cd AnsibleHelloWorld/cloudformation
      $ aws s3 cp . s3://alex-demo-files/cf-templates/ansible-hello-world/ --recursive --include “*.template”
      ```
1. Create stack:
      ```
      $ aws cloudformation create-stack \
       --stack-name ansiblehelloworld \
       --template-url https://s3.amazonaws.com/alex-demo-files/cf-templates/ansible-hello-world/main.template \
       --parameters file://main_params.json \
       --capabilities CAPABILITY_NAMED_IAM
      ```
1. Update stack:
      ```
      $ aws cloudformation update-stack \
       --stack-name ansiblehelloworld \
       --template-url https://s3.amazonaws.com/alex-demo-files/cf-templates/ansible-hello-world/main.template \
       --parameters file://main_params.json \
       --capabilities CAPABILITY_NAMED_IAM
      ```      

## Build an environment stack for testing:
description:
```
$ aws cloudformation create-stack --stack-name testAcStack \
 --template-body file://environment.template \
 --parameters ParameterKey=InstanceKeyName,ParameterValue=AlexMain \
  ParameterKey=InstanceProfileName,ParameterValue=DescribeEC2TagsInstanceProfile \
  ParameterKey=ImageID,ParameterValue=ami-xxxxxx \
  ParameterKey=SecurityGroupIDs,ParameterValue="sg-xxxxxx " \
  ParameterKey=SubnetIDs,ParameterValue="subnet-xxxxxx\,subnet-xxxxxx\,subnet-xxxxxx" \
  ParameterKey=AppName,ParameterValue=TestAnsibleController
```
