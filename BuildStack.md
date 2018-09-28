## Cloudformation Stack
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
       --parameters file://main_params.json
      ```
1. Update stack:
      ```
      $ aws cloudformation update-stack \
       --stack-name ansiblehelloworld \
       --template-url https://s3.amazonaws.com/alex-demo-files/cf-templates/ansible-hello-world/main.template \
       --parameters file://main_params.json
      ```      
