<html><head></head><body><h1><span>Terraform Lab — Deploying AWS Infrastructure as Code</span></h1><h2><span>Lab Overview</span></h2><p><span>In this lab, you will use </span><strong><span>Terraform</span></strong><span> to create AWS resources using Infrastructure as Code (IaC).</span></p><p><span>Instead of manually creating an EC2 instance through the AWS Console, you will describe the infrastructure you want in Terraform configuration files. Terraform will then communicate with AWS and create that infrastructure for you.</span></p><blockquote><p><strong><span>Important:</span></strong><span> This AWS account is shared by multiple participants. You will use a unique ID when naming your resources so that you can distinguish your infrastructure from resources created by others. Do not modify or delete resources belonging to someone else.</span></p></blockquote><p><span>The basic Terraform workflow is:</span></p><div><pre dir="ltr"><code>Write Terraform configuration
            ↓
     terraform init
            ↓
    terraform validate
            ↓
      terraform plan
            ↓
      terraform apply
            ↓
  AWS resources are created
            ↓
    terraform destroy</code></pre></div><hr><h1><span>Part 1 — Create an EC2 Instance with Terraform</span></h1><h2><span>Step 1 — Configure AWS Credentials</span></h2><p><span>Terraform needs permission to communicate with AWS and create resources.</span></p><p><span>From your VM, configure the AWS CLI:</span></p><div><pre dir="ltr"><code>aws configure</code></pre></div><p><span>Enter the AWS credentials provided to you.</span></p><p><span>Use:</span></p><div><pre dir="ltr"><code>AWS Access Key ID:     &lt;provided access key&gt;
AWS Secret Access Key: &lt;provided secret key&gt;
Default region:        us-west-2
Default output format: json</code></pre></div><p><span>Verify that the credentials work:</span></p><div><pre dir="ltr"><code>aws sts get-caller-identity</code></pre></div><p><span>You should receive information about the AWS account and identity you are using.</span></p><p><span>Terraform will use these credentials when communicating with AWS.</span></p><blockquote><p><strong><span>Do not place AWS access keys or secret keys inside Terraform files.</span></strong></p></blockquote><hr><h2><span>Step 2 — Choose Your Unique ID</span></h2><p><span>Because everyone is working in the same AWS account, each person needs a unique identifier.</span></p><p><span>Use the identifier assigned to you. For example:</span></p><div><pre dir="ltr"><code>user01
user02
user03
...</code></pre></div><p><span>You will use this value throughout the lab.</span></p><p><span>For example, if your assigned ID is:</span></p><div><pre dir="ltr"><code>user07</code></pre></div><p><span>your EC2 instance will be named:</span></p><div><pre dir="ltr"><code>user07-terraform-app-server</code></pre></div><p><span>This makes it easy to identify which AWS resources belong to you.</span></p><hr><h2><span>Step 3 — Create Your Terraform Working Directory</span></h2><p><span>Create a directory for your Terraform files:</span></p><div><pre dir="ltr"><code>mkdir tf-lab
cd tf-lab</code></pre></div><p><span>Confirm that you are in the correct directory:</span></p><div><pre dir="ltr"><code>pwd</code></pre></div><p><span>Terraform treats the </span><code dir="ltr">.tf</code><span> files in the current directory as a single Terraform configuration.</span></p><blockquote><p><strong><span>Important:</span></strong><span> Work only from your own </span><code dir="ltr">tf-lab</code><span> directory. Your Terraform state will be stored here and will track the AWS resources created by your configuration.</span></p></blockquote><hr><h1><span>Step 4 — Create </span><code dir="ltr">main.tf</code></h1><p><span>Create a file named:</span></p><div><pre dir="ltr"><code>main.tf</code></pre></div><p><span>You can use VS Code or another text editor.</span></p><p><span>Add the following configuration:</span></p><div><pre dir="ltr"><code>terraform {
  required_providers {
    aws = {
      source = "hashicorp/aws"
    }
  }
}

provider "aws" {
  region = "us-west-2"
}

# Find the latest Amazon Linux 2023 AMI
data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-2023.*-x86_64"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}

# Find the default VPC
data "aws_vpc" "default" {
  default = true
}

# Find the subnets in the default VPC
data "aws_subnets" "default" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.default.id]
  }
}

# Create an EC2 instance
resource "aws_instance" "app_server" {
  ami           = data.aws_ami.amazon_linux.id
  instance_type = "t3.micro"
  subnet_id     = data.aws_subnets.default.ids[0]

  tags = {
    Name = "${var.user_id}-terraform-app-server"
  }
}</code></pre></div><p><span>Save the file.</span></p><hr><h1><span>Step 5 — Understand </span><code dir="ltr">main.tf</code></h1><p><span>Before running Terraform, let's look at what the configuration is doing.</span></p><h2><span>The AWS Provider</span></h2><p><span>Terraform relies on </span><strong><span>providers</span></strong><span> to communicate with external platforms and services.</span></p><p><span>This section tells Terraform that our configuration requires the AWS provider:</span></p><div><pre dir="ltr"><code>terraform {
  required_providers {
    aws = {
      source = "hashicorp/aws"
    }
  }
}</code></pre></div><p><span>Think of a provider as a plugin that allows Terraform to communicate with another system:</span></p><div><pre dir="ltr"><code>Terraform
    |
    | AWS Provider
    ↓
   AWS</code></pre></div><p><span>Terraform supports many providers, including AWS, Azure, Google Cloud, Kubernetes, GitHub, and many others.</span></p><hr><h2><span>Configure the AWS Provider</span></h2><p><span>The next section configures the AWS provider:</span></p><div><pre dir="ltr"><code>provider "aws" {
  region = "us-west-2"
}</code></pre></div><p><span>This tells Terraform:</span></p><div><pre dir="ltr"><code>Create and manage our AWS resources in us-west-2.</code></pre></div><p><span>The AWS credentials do not appear in </span><code dir="ltr">main.tf</code><span>.</span></p><p><span>Terraform can use the credentials that you configured earlier with:</span></p><div><pre dir="ltr"><code>aws configure</code></pre></div><hr><h1><span>Step 6 — Understand Data Sources</span></h1><p><span>The configuration contains several blocks beginning with:</span></p><div><pre dir="ltr"><code>data</code></pre></div><p><span>A Terraform </span><strong><span>data source</span></strong><span> looks up information that already exists.</span></p><p><span>A resource tells Terraform:</span></p><div><pre dir="ltr"><code>CREATE or MANAGE something.</code></pre></div><p><span>A data source tells Terraform:</span></p><div><pre dir="ltr"><code>LOOK UP something that already exists.</code></pre></div><p><span>This distinction is important.</span></p><hr><h2><span>Find an Amazon Linux AMI</span></h2><p><span>Our EC2 instance needs an Amazon Machine Image, or </span><strong><span>AMI</span></strong><span>.</span></p><p><span>Instead of everyone manually finding and copying an AMI ID into </span><code dir="ltr">main.tf</code><span>, Terraform will look one up.</span></p><div><pre dir="ltr"><code>data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-2023.*-x86_64"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}</code></pre></div><p><span>This tells Terraform to find a recent Amazon Linux 2023 AMI published by Amazon.</span></p><p><span>We can then reference the AMI later with:</span></p><div><pre dir="ltr"><code>data.aws_ami.amazon_linux.id</code></pre></div><p><span>This avoids hardcoding an AMI ID that may become outdated.</span></p><hr><h2><span>Find the Default VPC</span></h2><p><span>An EC2 instance needs to be placed into a VPC and subnet.</span></p><p><span>Instead of everyone manually finding and copying network IDs, Terraform can discover the existing default VPC:</span></p><div><pre dir="ltr"><code>data "aws_vpc" "default" {
  default = true
}</code></pre></div><p><span>Terraform is </span><strong><span>not creating this VPC</span></strong><span>.</span></p><p><span>It is simply looking up an existing VPC.</span></p><hr><h2><span>Find a Subnet</span></h2><p><span>Next, Terraform finds the subnets belonging to the default VPC:</span></p><div><pre dir="ltr"><code>data "aws_subnets" "default" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.default.id]
  }
}</code></pre></div><p><span>Notice this reference:</span></p><div><pre dir="ltr"><code>data.aws_vpc.default.id</code></pre></div><p><span>Terraform gets the ID of the VPC it discovered and uses that ID to find its subnets.</span></p><p><span>This demonstrates an important Terraform concept:</span></p><blockquote><p><span>One part of a Terraform configuration can use information discovered or created by another part.</span></p></blockquote><hr><h1><span>Step 7 — Understand the EC2 Resource</span></h1><p><span>Now look at the resource:</span></p><div><pre dir="ltr"><code>resource "aws_instance" "app_server" {
  ami           = data.aws_ami.amazon_linux.id
  instance_type = "t3.micro"
  subnet_id     = data.aws_subnets.default.ids[0]

  tags = {
    Name = "${var.user_id}-terraform-app-server"
  }
}</code></pre></div><p><span>A </span><strong><span>resource</span></strong><span> represents infrastructure that Terraform will manage.</span></p><p><span>The general syntax is:</span></p><div><pre dir="ltr"><code>resource "&lt;RESOURCE_TYPE&gt;" "&lt;LOCAL_NAME&gt;" {
  # configuration
}</code></pre></div><p><span>Therefore:</span></p><div><pre dir="ltr"><code>resource "aws_instance" "app_server"</code></pre></div><p><span>means:</span></p><div><pre dir="ltr"><code>aws_instance
     ↓
AWS EC2 instance resource

app_server
     ↓
Terraform's local name for this resource</code></pre></div><p><code dir="ltr">app_server</code><span> is Terraform's internal name for the resource. It is not the name you will see in the AWS Console.</span></p><p><span>The AWS name comes from the tag:</span></p><div><pre dir="ltr"><code>tags = {
  Name = "${var.user_id}-terraform-app-server"
}</code></pre></div><hr><h1><span>Step 8 — Create </span><code dir="ltr">variables.tf</code></h1><p><span>Our </span><code dir="ltr">main.tf</code><span> references:</span></p><div><pre dir="ltr"><code>var.user_id</code></pre></div><p><span>We therefore need to declare that variable.</span></p><p><span>Create:</span></p><div><pre dir="ltr"><code>variables.tf</code></pre></div><p><span>Add:</span></p><div><pre dir="ltr"><code>variable "user_id" {
  description = "Unique ID used to identify resources created by this user"
  type        = string
}</code></pre></div><p><span>This declares an input variable named:</span></p><div><pre dir="ltr"><code>user_id</code></pre></div><p><span>Terraform now knows that the configuration expects someone to provide a string value for this variable.</span></p><hr><h1><span>Step 9 — Create </span><code dir="ltr">testing.tfvars</code></h1><p><span>Create:</span></p><div><pre dir="ltr"><code>testing.tfvars</code></pre></div><p><span>Add your assigned ID.</span></p><p><span>For example:</span></p><div><pre dir="ltr"><code>user_id = "user07"</code></pre></div><p><strong><span>Replace </span><code dir="ltr">user07</code><span> with your actual assigned ID.</span></strong></p><p><span>This distinction is important:</span></p><div><pre dir="ltr"><code>variables.tf
      ↓
Declares what inputs exist

testing.tfvars
      ↓
Provides values for those inputs

main.tf
      ↓
Uses those values to configure infrastructure</code></pre></div><p><span>For example:</span></p><div><pre dir="ltr"><code># variables.tf

variable "user_id" {
  type = string
}</code></pre></div><p><span>declares the variable.</span></p><p><span>While:</span></p><div><pre dir="ltr"><code># testing.tfvars

user_id = "user07"</code></pre></div><p><span>assigns a value to it.</span></p><p><span>Finally:</span></p><div><pre dir="ltr"><code># main.tf

Name = "${var.user_id}-terraform-app-server"</code></pre></div><p><span>uses the value.</span></p><p><span>The result will be:</span></p><div><pre dir="ltr"><code>user07-terraform-app-server</code></pre></div><hr><h1><span>Step 10 — Initialize Terraform</span></h1><p><span>Run:</span></p><div><pre dir="ltr"><code>terraform init</code></pre></div><p><code dir="ltr">terraform init</code><span> prepares the directory for Terraform.</span></p><p><span>Terraform examines the configuration and sees that it needs the AWS provider:</span></p><div><pre dir="ltr"><code>required_providers {
  aws = {
    source = "hashicorp/aws"
  }
}</code></pre></div><p><span>Terraform then downloads and installs the required provider.</span></p><p><span>You should eventually see:</span></p><div><pre dir="ltr"><code>Terraform has been successfully initialized!</code></pre></div><p><span>You normally run </span><code dir="ltr">terraform init</code><span> when first starting work with a Terraform configuration.</span></p><hr><h1><span>Step 11 — Validate the Configuration</span></h1><p><span>Run:</span></p><div><pre dir="ltr"><code>terraform validate</code></pre></div><p><span>This checks whether the Terraform configuration is syntactically valid and internally consistent.</span></p><p><span>A successful result should look similar to:</span></p><div><pre dir="ltr"><code>Success! The configuration is valid.</code></pre></div><p><span>This does </span><strong><span>not</span></strong><span> create anything in AWS.</span></p><hr><h1><span>Step 12 — Preview the Changes</span></h1><p><span>Before creating infrastructure, run:</span></p><div><pre dir="ltr"><code>terraform plan -var-file="testing.tfvars"</code></pre></div><p><span>Terraform will examine your configuration and determine what it would need to do to make AWS match that configuration.</span></p><p><span>Look for:</span></p><div><pre dir="ltr"><code>Plan: 1 to add, 0 to change, 0 to destroy.</code></pre></div><p><span>Also look at the EC2 instance's </span><code dir="ltr">Name</code><span> tag.</span></p><p><span>It should contain </span><strong><span>your unique ID</span></strong><span>.</span></p><p><span>For example:</span></p><div><pre dir="ltr"><code>Name = "user07-terraform-app-server"</code></pre></div><blockquote><p><strong><span>STOP:</span></strong><span> If the name does not contain your assigned ID, fix your </span><code dir="ltr">testing.tfvars</code><span> file before continuing.</span></p></blockquote><p><code dir="ltr">terraform plan</code><span> does not create the EC2 instance.</span></p><p><span>It previews what Terraform intends to do.</span></p><hr><h1><span>Step 13 — Create the EC2 Instance</span></h1><p><span>Run:</span></p><div><pre dir="ltr"><code>terraform apply -var-file="testing.tfvars"</code></pre></div><p><span>Terraform will display the proposed changes and ask:</span></p><div><pre dir="ltr"><code>Do you want to perform these actions?

Enter a value:</code></pre></div><p><span>Review the plan before approving it.</span></p><p><span>Make sure you see your unique ID in the resource name.</span></p><p><span>Then enter:</span></p><div><pre dir="ltr"><code>yes</code></pre></div><p><span>Terraform will call the AWS APIs and create your EC2 instance.</span></p><p><span>When it finishes, you should see something similar to:</span></p><div><pre dir="ltr"><code>Apply complete! Resources: 1 added, 0 changed, 0 destroyed.</code></pre></div><hr><h1><span>Step 14 — Verify Your EC2 Instance</span></h1><p><span>Open the AWS Console and navigate to:</span></p><div><pre dir="ltr"><code>EC2 → Instances</code></pre></div><p><span>Find the EC2 instance containing </span><strong><span>your unique ID</span></strong><span>.</span></p><p><span>For example:</span></p><div><pre dir="ltr"><code>user07-terraform-app-server</code></pre></div><p><span>You will probably see EC2 instances belonging to other participants as well.</span></p><p><strong><span>Do not stop, terminate, reboot, rename, or otherwise modify another person's EC2 instance.</span></strong></p><p><span>You have now created AWS infrastructure using code:</span></p><div><pre dir="ltr"><code>main.tf
   |
   ↓
Terraform
   |
   ↓
AWS Provider
   |
   ↓
AWS API
   |
   ↓
Your EC2 Instance</code></pre></div><hr><h1><span>Step 15 — Examine Terraform State</span></h1><p><span>Run:</span></p><div><pre dir="ltr"><code>ls -la</code></pre></div><p><span>You should see a file named:</span></p><div><pre dir="ltr"><code>terraform.tfstate</code></pre></div><p><span>Terraform uses </span><strong><span>state</span></strong><span> to keep track of the infrastructure it manages.</span></p><p><span>Run:</span></p><div><pre dir="ltr"><code>terraform state list</code></pre></div><p><span>You should see:</span></p><div><pre dir="ltr"><code>aws_instance.app_server</code></pre></div><p><span>This corresponds to the resource in </span><code dir="ltr">main.tf</code><span>:</span></p><div><pre dir="ltr"><code>resource "aws_instance" "app_server"</code></pre></div><p><span>Your local Terraform state tracks </span><strong><span>your EC2 instance</span></strong><span>.</span></p><p><span>Another participant working from a different Terraform directory has a different state file tracking their EC2 instance.</span></p><p><span>Conceptually:</span></p><div><pre dir="ltr"><code>User 01
tf-lab/terraform.tfstate
        ↓
user01-terraform-app-server


User 02
tf-lab/terraform.tfstate
        ↓
user02-terraform-app-server


User 03
tf-lab/terraform.tfstate
        ↓
user03-terraform-app-server</code></pre></div><p><span>This is why you should always work from your own Terraform directory.</span></p><hr><h1><span>Step 16 — Destroy Your EC2 Instance</span></h1><p><span>Terraform can remove infrastructure that it manages.</span></p><p><span>From </span><strong><span>your own </span><code dir="ltr">tf-lab</code><span> directory</span></strong><span>, run:</span></p><div><pre dir="ltr"><code>terraform destroy -var-file="testing.tfvars"</code></pre></div><p><span>Review the plan carefully.</span></p><p><span>You should see your resource name, such as:</span></p><div><pre dir="ltr"><code>user07-terraform-app-server</code></pre></div><p><span>Terraform should report something similar to:</span></p><div><pre dir="ltr"><code>Plan: 0 to add, 0 to change, 1 to destroy.</code></pre></div><p><span>Only after confirming that Terraform intends to destroy </span><strong><span>your resource</span></strong><span>, enter:</span></p><div><pre dir="ltr"><code>yes</code></pre></div><p><span>Eventually you should see:</span></p><div><pre dir="ltr"><code>Destroy complete! Resources: 1 destroyed.</code></pre></div><p><span>Verify in the AWS Console that your EC2 instance is being terminated.</span></p><blockquote><p><strong><span>Never manually terminate another participant's EC2 instance.</span></strong></p></blockquote><hr><h1><span>Part 2 — Working with Terraform Variables</span></h1><p><span>You already used a variable:</span></p><div><pre dir="ltr"><code>var.user_id</code></pre></div><p><span>Now let's examine why variables are useful.</span></p><p><span>Suppose we wrote:</span></p><div><pre dir="ltr"><code>tags = {
  Name = "user07-terraform-app-server"
}</code></pre></div><p><span>This would work, but the value would be hardcoded.</span></p><p><span>Someone else would need to edit </span><code dir="ltr">main.tf</code><span>:</span></p><div><pre dir="ltr"><code>Name = "user08-terraform-app-server"</code></pre></div><p><span>Another person would need:</span></p><div><pre dir="ltr"><code>Name = "user09-terraform-app-server"</code></pre></div><p><span>That makes the Terraform configuration less reusable.</span></p><p><span>Instead, our configuration uses:</span></p><div><pre dir="ltr"><code>Name = "${var.user_id}-terraform-app-server"</code></pre></div><p><span>Now everyone can use the </span><strong><span>same </span><code dir="ltr">main.tf</code></strong><span>.</span></p><p><span>Only the input value changes.</span></p><hr><h2><span>Change Your Variable Value</span></h2><p><span>Open:</span></p><div><pre dir="ltr"><code>testing.tfvars</code></pre></div><p><span>Change your value by adding </span><code dir="ltr">-test</code><span> to your assigned ID.</span></p><p><span>For example:</span></p><div><pre dir="ltr"><code>user_id = "user07-test"</code></pre></div><p><span>Run:</span></p><div><pre dir="ltr"><code>terraform plan -var-file="testing.tfvars"</code></pre></div><p><span>You should now see that Terraform intends to create an instance named:</span></p><div><pre dir="ltr"><code>user07-test-terraform-app-server</code></pre></div><p><span>Apply it:</span></p><div><pre dir="ltr"><code>terraform apply -var-file="testing.tfvars"</code></pre></div><p><span>Enter:</span></p><div><pre dir="ltr"><code>yes</code></pre></div><p><span>Verify your EC2 instance in AWS.</span></p><hr><h1><span>Part 3 — Terraform Outputs</span></h1><p><span>Input variables allow information to go </span><strong><span>into</span></strong><span> Terraform.</span></p><p><span>Outputs allow useful information to come </span><strong><span>out</span></strong><span> of Terraform.</span></p><p><span>Conceptually:</span></p><div><pre dir="ltr"><code>               Terraform Configuration

Inputs  ───────────►  main.tf  ───────────► Outputs

variables.tf                               outputs.tf
testing.tfvars</code></pre></div><p><span>Create:</span></p><div><pre dir="ltr"><code>outputs.tf</code></pre></div><p><span>Add:</span></p><div><pre dir="ltr"><code>output "instance_id" {
  description = "ID of the EC2 instance"
  value       = aws_instance.app_server.id
}

output "private_ip" {
  description = "Private IP address of the EC2 instance"
  value       = aws_instance.app_server.private_ip
}</code></pre></div><p><span>Run:</span></p><div><pre dir="ltr"><code>terraform apply -var-file="testing.tfvars"</code></pre></div><p><span>Terraform should report that there are no infrastructure changes required if your EC2 instance already exists, but it will now display the outputs.</span></p><p><span>You can also retrieve them with:</span></p><div><pre dir="ltr"><code>terraform output</code></pre></div><p><span>You should see information such as:</span></p><div><pre dir="ltr"><code>instance_id = "i-..."
private_ip  = "..."</code></pre></div><p><span>Notice this expression:</span></p><div><pre dir="ltr"><code>aws_instance.app_server.id</code></pre></div><p><span>It follows the pattern:</span></p><div><pre dir="ltr"><code>RESOURCE TYPE . RESOURCE NAME . ATTRIBUTE

aws_instance  . app_server    . id</code></pre></div><p><span>Terraform can retrieve attributes from resources it manages and use those values elsewhere.</span></p><hr><h1><span>Part 4 — Make a Change</span></h1><p><span>Infrastructure as Code is not only about creating resources.</span></p><p><span>Terraform can also compare your desired configuration with existing infrastructure and determine what needs to change.</span></p><p><span>Open:</span></p><div><pre dir="ltr"><code>testing.tfvars</code></pre></div><p><span>Change:</span></p><div><pre dir="ltr"><code>user_id = "user07-test"</code></pre></div><p><span>to another variation that still includes your assigned ID:</span></p><div><pre dir="ltr"><code>user_id = "user07-updated"</code></pre></div><p><span>Run:</span></p><div><pre dir="ltr"><code>terraform plan -var-file="testing.tfvars"</code></pre></div><p><span>Look carefully at the plan.</span></p><p><span>Terraform compares:</span></p><div><pre dir="ltr"><code>What your Terraform configuration says SHOULD exist
                         ↓
                      versus
                         ↓
What Terraform currently knows exists</code></pre></div><p><span>Terraform then calculates the necessary changes.</span></p><p><span>Apply them:</span></p><div><pre dir="ltr"><code>terraform apply -var-file="testing.tfvars"</code></pre></div><p><span>Verify the updated EC2 </span><code dir="ltr">Name</code><span> tag in the AWS Console.</span></p><hr><h1><span>Final Cleanup</span></h1><p><span>Before finishing the EC2 portion of the lab, destroy your infrastructure.</span></p><p><span>From your own </span><code dir="ltr">tf-lab</code><span> directory:</span></p><div><pre dir="ltr"><code>terraform destroy -var-file="testing.tfvars"</code></pre></div><p><span>Before entering </span><code dir="ltr">yes</code><span>, verify:</span></p><ol start="1"><li><span>Terraform intends to destroy only the resources in your state.</span></li><li><span>The EC2 instance contains your unique ID.</span></li><li><span>You are running Terraform from your own </span><code dir="ltr">tf-lab</code><span> directory.</span></li></ol><p><span>Then enter:</span></p><div><pre dir="ltr"><code>yes</code></pre></div><p><span>Verify that your EC2 instance is terminated.</span></p><hr><h1><span>Bonus Milestone — Build a VPC with Variables</span></h1><p><span>In this exercise, you will use Terraform to create your own VPC and subnets.</span></p><p><span>Because the AWS account is shared, </span><strong><span>all resources must include your unique ID in their </span><code dir="ltr">Name</code><span> tags.</span></strong></p><p><span>For example:</span></p><div><pre dir="ltr"><code>resource "aws_vpc" "main" {
  cidr_block = var.vpc_cidr

  tags = {
    Name = "${var.user_id}-terraform-vpc"
  }
}</code></pre></div><p><span>A subnet could use:</span></p><div><pre dir="ltr"><code>resource "aws_subnet" "public_subnet" {
  vpc_id     = aws_vpc.main.id
  cidr_block = var.public_subnet_cidr

  tags = {
    Name = "${var.user_id}-terraform-public-subnet"
  }
}</code></pre></div><p><span>Notice:</span></p><div><pre dir="ltr"><code>vpc_id = aws_vpc.main.id</code></pre></div><p><span>Terraform creates the VPC and then passes the resulting VPC ID to the subnet resource.</span></p><p><span>The dependency looks like:</span></p><div><pre dir="ltr"><code>aws_vpc.main
     |
     | VPC ID
     ↓
aws_subnet.public_subnet</code></pre></div><p><span>Terraform can determine from this reference that the VPC needs to exist before the subnet can be created.</span></p><hr><h2><span>Create the Variables</span></h2><p><span>Your </span><code dir="ltr">variables.tf</code><span> could contain:</span></p><div><pre dir="ltr"><code>variable "user_id" {
  description = "Unique ID used to identify resources"
  type        = string
}

variable "vpc_cidr" {
  description = "CIDR block for the VPC"
  type        = string
}

variable "public_subnet_cidr" {
  description = "CIDR block for the public subnet"
  type        = string
}

variable "private_subnet_cidr" {
  description = "CIDR block for the private subnet"
  type        = string
}</code></pre></div><hr><h2><span>Supply the Values</span></h2><p><span>Create:</span></p><div><pre dir="ltr"><code>test.tfvars</code></pre></div><p><span>For example:</span></p><div><pre dir="ltr"><code>user_id = "user07"

vpc_cidr            = "10.0.0.0/16"
public_subnet_cidr  = "10.0.1.0/24"
private_subnet_cidr = "10.0.2.0/24"</code></pre></div><p><span>Replace:</span></p><div><pre dir="ltr"><code>user07</code></pre></div><p><span>with your assigned ID.</span></p><p><span>For this isolated exercise, multiple VPCs in the account can use the same private CIDR ranges. Do not attempt to peer or otherwise connect these lab VPCs to each other.</span></p><hr><h1><span>Run the VPC Configuration</span></h1><p><span>Initialize the configuration:</span></p><div><pre dir="ltr"><code>terraform init</code></pre></div><p><span>Validate it:</span></p><div><pre dir="ltr"><code>terraform validate</code></pre></div><p><span>Preview the changes:</span></p><div><pre dir="ltr"><code>terraform plan -var-file="test.tfvars"</code></pre></div><p><span>Before applying, verify that all named resources contain </span><strong><span>your unique ID</span></strong><span>.</span></p><p><span>Then run:</span></p><div><pre dir="ltr"><code>terraform apply -var-file="test.tfvars"</code></pre></div><p><span>Enter:</span></p><div><pre dir="ltr"><code>yes</code></pre></div><p><span>Verify your resources in the AWS Console:</span></p><div><pre dir="ltr"><code>VPC → Your VPCs
VPC → Subnets</code></pre></div><p><span>Make sure you identify resources using your unique ID.</span></p><p><span>Do not modify resources belonging to another participant.</span></p><hr><h1><span>Clean Up the VPC Exercise</span></h1><p><span>From the directory containing </span><strong><span>your Terraform state</span></strong><span>, run:</span></p><div><pre dir="ltr"><code>terraform destroy -var-file="test.tfvars"</code></pre></div><p><span>Review the destruction plan.</span></p><p><span>Make sure the resources being destroyed contain your unique ID.</span></p><p><span>Then enter:</span></p><div><pre dir="ltr"><code>yes</code></pre></div><p><span>Verify that your VPC resources have been removed.</span></p><hr><h1><span>Shared AWS Account Rules</span></h1><p><span>Because multiple people are using the same AWS account simultaneously:</span></p><ol start="1"><li><strong><span>Always use your assigned unique ID in resource names.</span></strong></li><li><strong><span>Only work from your own Terraform directory.</span></strong></li><li><strong><span>Never share or copy another person's </span><code dir="ltr">terraform.tfstate</code><span> file.</span></strong></li><li><strong><span>Always review </span><code dir="ltr">terraform plan</code><span> before running </span><code dir="ltr">terraform apply</code><span>.</span></strong></li><li><strong><span>Always review the destruction plan before approving </span><code dir="ltr">terraform destroy</code><span>.</span></strong></li><li><strong><span>Do not manually modify or delete another person's AWS resources.</span></strong></li><li><strong><span>Do not modify the shared default VPC or its existing subnets.</span></strong></li><li><strong><span>Do not place AWS credentials inside </span><code dir="ltr">.tf</code><span> or </span><code dir="ltr">.tfvars</code><span> files.</span></strong></li><li><strong><span>Destroy your lab resources when you finish.</span></strong></li><li><span>When viewing AWS resources, use the </span><code dir="ltr">Name</code><span> tag to identify the resources containing your unique ID.</span></li></ol><hr><h1><span>Key Takeaways</span></h1><div><div><div>
Concept | Purpose
-- | --
Infrastructure as Code | Defines infrastructure using configuration files instead of manually creating it
Provider | Allows Terraform to communicate with a platform such as AWS
Resource | Infrastructure Terraform creates or manages
Data Source | Looks up information that already exists
main.tf | Commonly contains the main infrastructure definitions
variables.tf | Declares input variables
.tfvars | Supplies values for variables
Output | Exposes useful information from Terraform
State | Records the infrastructure Terraform manages
terraform init | Initializes the directory and installs providers
terraform validate | Checks the Terraform configuration
terraform plan | Previews proposed changes
terraform apply | Makes the proposed changes
terraform destroy | Removes infrastructure managed by the configuration

</div></div></div><p><span>The complete workflow is:</span></p><div><pre dir="ltr"><code>           WRITE
     Terraform .tf files
              ↓
          INITIALIZE
        terraform init
              ↓
           VALIDATE
      terraform validate
              ↓
            PLAN
terraform plan -var-file="testing.tfvars"
              ↓
            REVIEW
  Check your unique resource names
              ↓
            APPLY
terraform apply -var-file="testing.tfvars"
              ↓
            VERIFY
      Check resources in AWS
              ↓
            STATE
     Terraform tracks them
              ↓
           DESTROY
terraform destroy -var-file="testing.tfvars"</code></pre></div><p><strong><span>Terraform describes the infrastructure you want. Terraform then compares that desired configuration with the infrastructure it manages and determines what needs to be created, changed, or destroyed.</span></strong></p></body></html>