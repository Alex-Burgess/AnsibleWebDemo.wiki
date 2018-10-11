The cloudformation stack templates the building of the environment(s).  It allows for the POC environment to be torn down and rebuilt as required.  

1. Upload CloudCormation template to repo bucket (replace bucket with own bucket):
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
