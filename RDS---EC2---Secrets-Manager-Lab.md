First, complete the pre-requisite here by spinning up an EC2 instance as per this page (no need to run through the rest of the lab):

https://catalog.workshops.aws/general-immersionday/en-US/basic-modules/10-ec2/ec2-linux/2-ec2

Second, execute the tutorial here - you can put all resources you create in the default VPC:

https://catalog.workshops.aws/general-immersionday/en-US/basic-modules/50-rds/rds

When setting up the database, any 5.7.x version should be OK - 5.7.33 is not a version you will see in the dropdown anymore.  Please keep all names unique - you can prepend names with your breakout room number to ensure uniqueness.

For secrets manager, go to this link: https://us-west-2.console.aws.amazon.com/secretsmanager/landing?region=us-west-2


Because we will hit a rate limit if everyone in the class creates an RDS database at the same time, please choose one person in your breakout room to create the RDS instance and the secret (when you get to that point).  Then, to access RDS from EC2, you will need to modify the security group associated with RDS.

You can add the secrets manager policy to your IAM user yourself:

<img width="1221" alt="Screen Shot 2023-03-06 at 5 43 54 PM" src="https://user-images.githubusercontent.com/25653204/223270081-07b208cb-c4dc-44e3-9c22-110a334d3837.png">
