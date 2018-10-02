## Automated AMI Creation:
TODO ITEM.

## Helpful commands for creating an AMI:
Useful link: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/creating-an-ami-ebs.html

1. Launch an instance using CLI (can be default VPC):
      ```
      aws ec2 run-instances
       --image-id ami-xxxxxxxx \
       --count 1 \
       --instance-type t2.micro \
       --key-name MyKeyPair \
       --security-group-ids sg-xxxxxxxx \
       --subnet-id subnet-xxxxxxxx \
       --iam-instance-profile Name=EC2-Describe-Tags-Instance-Profile \
       --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=MyInstance}]'
      ```
1. SSH to instance. Update packages and make customisations
      ```
      ssh ec2-user@<ip>
      sudo yum install
      ```
1. Find the instance if necessary:
      ```
      $ aws ec2 describe-instances --query 'Reservations[*].Instances[*].{InstanceID:InstanceId,ImageId:ImageId,Tags:Tags}' --filter "Name=tag:Name,Values=AMI Work"
      ```
1. Stop instance:
      ```
      aws ec2 stop-instances --instance-ids i-xxxxxxxxxxxxxxxxx
      ```
1. Check state:
      ```
      $ aws ec2 describe-instances --query 'Reservations[*].Instances[*].{InstanceID:InstanceId,ImageId:ImageId,Tags:Tags,State:State}' --filter "Name=tag:Name,Values=AMI Work"
      ```
1. Create image (For Ansible Controller):
      ```
      $ aws ec2 create-image --instance-id i-xxxxxxxxxxxxxxxxx --name "ansiblecontroller-1.0.1" --description "Control instance AMI for Ansible Hello World application"
      $ aws ec2 create-tags --resources ami-xxxxxxxxxxxxxxxxx --tags Key=Name,Value=AnsibleController Key=Application,Value=AnsibleHelloWorld Key=Version,Value=1.0.1 Key=Environment,Value=Test
      ```
1. Create image (For Webserver):
      ```
      $ aws ec2 create-image --instance-id i-xxxxxxxxxxxxxxxxx --name "helloworldwebserver-1.0.1" --description "Webserver instance AMI for Ansible Hello World application"
      $ aws ec2 create-tags --resources ami-xxxxxxxxxxxxxxxxx --tags Key=Name,Value=HelloWorldWebserver Key=Application,Value=AnsibleHelloWorld Key=Version,Value=1.0.1 Key=Environment,Value=Test
      ```
1. Cleaning up old AMIs:
      ```
      aws ec2 deregister-image --image-id ami-xxxxxxxxxxxxxxxxx
      ```
1. Terminate Instance:
      ```
      aws ec2 terminate-instances --instance-id i-xxxxxxxxxxxxxxxxx
      ```
