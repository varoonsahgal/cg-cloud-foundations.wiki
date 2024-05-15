- Have one person in your group setup a new Cloud9 environment from scratch and share their screen
- Then that person can share the cloud9 environment with other people in the group by going to the share option in the top right - you can just add people with their IAM usernames which in our case is just "student-lab-<YOURID>"
- Name it something unique
- Select m5.large for the instance type - we will need the larger instance type because cloud9 can run out of memory very quickly.  Note that you can also increase the size of the EBS volume attached to the Cloud9 instance as well and that should give you more space.  You can restart the Cloud9 instance to pick up the new increased size and use the command `df -k` to view the available space on the Cloud9 instance to validate that the new volume was picked up.
- Select 1 hour for timeout
- For network settings select SSH instead of SSM
- NOTE: You may not have to do this anymore: To disable managed credentials in the cloud9 instance - go to the gear icon and then to AWS Settings -> Credentials
- you can use one person in your groups creds to run "aws configure" and configure the cloud9 instance with those creds
- you will also need to delete the aws creds that are already preconfigure in the "~/.aws" directory and re-run aws configure with someone's creds
- You may want to share the tfstate file in an s3 bucket so that you don't overwrite it when working with each other - to do that you can follow the instructions here: https://github.com/varoonsahgal/tf-fundamentals/tree/main/exercises/04a
- For name of ECR repo, put in your group # - ie “my-first-ecr-repo-group1”
- Please be consistent with names, and ensure they are unique
- You will probably need to install terraform, to do so run these commands:

```
aws sts get-caller-identity

sudo yum install -y yum-utils

sudo yum-config-manager --add-repo https://rpm.releases.hashicorp.com/AmazonLinux/hashicorp.repo

sudo yum -y install terraform

terraform -help

terraform -install-autocomplete

source ~/.bashrc
```