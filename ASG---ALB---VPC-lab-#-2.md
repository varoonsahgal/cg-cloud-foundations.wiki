
Run through this lab and the optional section on VPC endpoints as well:

https://catalog.workshops.aws/general-immersionday/en-US/advanced-modules/network

Some notes:

- In step 4 where it asks you to create a NAT gateways - please do NOT do that - please select "None" for NAT gateway since we are limited to 5 NAT gateways per account we will not be able to do that one
- when creating the ec2 instance, remember to add your name to make it unique
- please be sure to create all resources in the us-west-2 region (even if instructions say otherwise)
- when using your the VPC that you created in part 1 for the EC2 lab (part 2), be sure to use the public subnet (not private!)
- For the security group name and description, you can just put in "your initials - web server"
- be sure to select auto-assign public IP
- when creating the IAM Role - add your initials to `SSMInstanceProfile`

and then please execute this tutorial as well:

https://catalog.workshops.aws/general-immersionday/en-US/advanced-modules/compute


`

