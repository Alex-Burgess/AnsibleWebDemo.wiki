The cloudformation stack templates the building of the environment(s).  It allows for the POC environment to be torn down and rebuilt as required.  

1. Update Params file.  The default is for the stack to build just the Test environment.
  1. ImageID: Specify AMI for region
  1. PurchaseOption: Specify Spot or OnDemand.
  1. BuildProd, BuildStaging: Specify true or false.
  1. \*AnsibleControllerDesiredCapacity: Specify number of Ansible controller instances.
  1. \*WebserverDesiredCapacity: Specify number of webserver instances.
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

## Update stack
To update the stack:
```
$ aws cloudformation update-stack \
 --stack-name ansiblehelloworld \
 --template-url https://s3.amazonaws.com/alex-demo-files/cf-templates/ansible-hello-world/main.template \
 --parameters file://main_params.json \
 --capabilities CAPABILITY_NAMED_IAM
```      

Note, the stack builds instances using instance userdata and metadata.  If you are unfamiliar with cfn help scripts and how this happens see the following walkthrough for a guide [Updating Stacks Walkthrough](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/updating.stacks.walkthrough.html  ).

## Delete Stack
To delete the stack:
```
$ aws cloudformation delete-stack --stack-name ansiblehelloworld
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
