1. Everyone should complete the pre-requisite here by spinning up an EC2 instance as per this page (no need to run through the other parts of the lab):

https://catalog.workshops.aws/general-immersionday/en-US/basic-modules/10-ec2/ec2-linux/2-ec2

2. Because we will hit a rate limit if everyone in the class creates an RDS database at the same time, please choose one person in your breakout room to create the RDS instance and the secret (when you get to that point).  Then, to access RDS from EC2, you will need to modify the security group associated with RDS.

Here are instructions on setting up RDS - you can put all resources you create in the default VPC:

https://catalog.workshops.aws/general-immersionday/en-US/basic-modules/50-rds/rds

Please run through all the steps, except for the deletion, which you can save for later.

Some important notes:

When setting up the database, any 5.7.x version should be OK - 5.7.33 is not a version you will see in the dropdown anymore.  Please keep all names unique - you can prepend names with your breakout room number to ensure uniqueness.

You will notice that what's missing from the instructions is the option to choose one EC2 instance in your breakout room to connect to the database at the time of RDS creation - you can go ahead and do that (you should have also setup a security group earlier with an inbound rule for a given EC2 instance):

<img width="822" alt="Screen Shot 2023-05-24 at 10 13 34 AM" src="https://github.com/varoonsahgal/cg-cloud-foundations/assets/25653204/79fcf220-1f23-434e-b89f-9e3fc583ff7e">


For secrets manager, you should actually be able to setup the secret directly via the RDS page - you will likely have to add permissions to your user to secret manager.  So you should be able to skip that step in the instructions

# Troubleshooting
Once you've setup the DB and your EC2 instances,  everyone should be able to connect their respective EC2 instance to RDS.  In other words, a single RDS instance is able to handle multiple EC2 connections.

However, you will notice that by default your EC2 instance will not connect - your job is to figure out why!  Try logging into the EC2 instance and looking at the PHP files that are used to connect to the database - you will have to edit some of the configuration in the `/var/www/html` directory since that is where Apache looks to serve up the webpages and stores config pages as well.

You will likely have to edit the secret name and database name since we are using unique names that don't match up with the instructions to get the RDS link on this page to work:

<img width="870" alt="Screen Shot 2023-05-24 at 10 25 20 AM" src="https://github.com/varoonsahgal/cg-cloud-foundations/assets/25653204/bab7fd4c-6def-452f-8f86-4c731be9dedc">


Also note that you can add the secrets manager policy to your IAM user yourself:

<img width="1221" alt="Screen Shot 2023-03-06 at 5 43 54 PM" src="https://user-images.githubusercontent.com/25653204/223270081-07b208cb-c4dc-44e3-9c22-110a334d3837.png">
