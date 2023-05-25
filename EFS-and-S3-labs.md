Go ahead and execute the lab here - note that you will need to grant yourself access to EFS - you can attach the `amazonelasticfilesystemfullaccess` policy to your user to do so:

Also please clear up any VPC's that you may have created earlier - you might have to go to Internet Gateway (in the left hand side of VPC menu) and detach the IG gateway from your VPC before you can delete the VPC completely.

https://catalog.workshops.aws/general-immersionday/en-US/basic-modules/60-s3/efs

Then, execute the lab here on S3 as well:

https://catalog.workshops.aws/general-immersionday/en-US/basic-modules/60-s3/s3

Note that in order to connect the EC2 instance to S3 in step 4 of the S3 lab ("Accessing objects stored in S3") you might have to spin up a new EC2 instance with a web server if you don't have one running from earlier - the instructions to do that are here: https://catalog.workshops.aws/general-immersionday/en-US/basic-modules/10-ec2/ec2-linux/2-ec2 - Note that's the only page you need to follow to spin up a new EC2 instance!

