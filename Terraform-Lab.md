<html><head></head><body><p><</p><h1><span>Terraform Lab — Deploying AWS Infrastructure as Code</span></h1><h2><span>Lab Overview</span></h2><p><span>In this lab, you will use </span><strong><span>Terraform</span></strong><span> to create AWS resources using Infrastructure as Code (IaC).</span></p><p><span>Instead of manually creating an EC2 instance through the AWS Console, you will describe the infrastructure you want in a Terraform configuration file. Terraform will then communicate with AWS and create that infrastructure for you.</span></p><p><span>The basic workflow is:</span></p><div><pre dir="ltr"><code>Write Terraform configuration
          ↓
terraform init
          ↓
terraform validate
          ↓
terraform plan
          ↓
terraform apply
          ↓
AWS resources are created</code></pre></div><p><span>At the end of the lab, you will also use Terraform to destroy the resources it created.</span></p><hr><h1><span>Part 1 — Create an EC2 Instance with Terraform</span></h1><h2><span>Step 1 — Configure AWS Credentials</span></h2><p><span>Terraform needs permission to create resources in your AWS account.</span></p><p><span>In your VM, configure the AWS CLI:</span></p><div><pre dir="ltr"><code>aws configure</code></pre></div><p><span>Enter the credentials provided to you.</span></p><p><span>Use:</span></p><div><pre dir="ltr"><code>AWS Access Key ID:     &lt;your access key&gt;
AWS Secret Access Key: &lt;your secret key&gt;
Default region:        us-west-2
Default output format: json</code></pre></div><p><span>You can verify which AWS identity you are using with:</span></p><div><pre dir="ltr"><code>aws sts get-caller-identity</code></pre></div><p><span>This is a useful check before running Terraform because Terraform will use these AWS credentials when communicating with AWS.</span></p><hr><h1><span>Step 2 — Create a Terraform Working Directory</span></h1><p><span>Create a directory for the lab:</span></p><div><pre dir="ltr"><code>mkdir tf-lab
cd tf-lab</code></pre></div><p><span>Terraform treats the </span><code dir="ltr">.tf</code><span> files in this directory as one configuration.</span></p><hr><h1><span>Step 3 — Create </span><code dir="ltr">main.tf</code></h1><p><span>Open VS Code or another text editor and create a file named:</span></p><div><pre dir="ltr"><code>main.tf</code></pre></div><p><span>Add the following:</span></p><div><pre dir="ltr"><code>terraform {
  required_providers {
    aws = {
      source = "hashicorp/aws"
    }
  }
}

provider "aws" {
  region = "us-west-2"
}

resource "aws_instance" "app_server" {
  ami           = "&lt;YOUR-AMI-ID&gt;"
  instance_type = "t3.micro"

  tags = {
    Name = "ExampleAppServerInstance"
  }
}</code></pre></div><p><span>Before continuing, replace:</span></p><div><pre dir="ltr"><code>&lt;YOUR-AMI-ID&gt;</code></pre></div><p><span>with an AMI that exists in </span><code dir="ltr">us-west-2</code><span>.</span></p><p><span>You can find an appropriate AMI from:</span></p><div><pre dir="ltr"><code>AWS Console → EC2 → AMIs</code></pre></div><p><span>The AMI must exist in the same AWS region in which you are launching the EC2 instance.</span></p><hr><h1><span>Understanding </span><code dir="ltr">main.tf</code></h1><p><span>There are three important sections in this file.</span></p><h2><span>1. The Terraform/Provider Requirement</span></h2><div><pre dir="ltr"><code>terraform {
  required_providers {
    aws = {
      source = "hashicorp/aws"
    }
  }
}</code></pre></div><p><span>Terraform itself does not inherently know how to create an EC2 instance, S3 bucket, Azure VM, Kubernetes resource, etc.</span></p><p><span>It uses </span><strong><span>providers</span></strong><span> to communicate with external systems.</span></p><p><span>Think of a provider as a plugin:</span></p><div><pre dir="ltr"><code>Terraform
    |
    | AWS Provider
    ↓
   AWS</code></pre></div><p><span>This configuration tells Terraform:</span></p><blockquote><p><span>This configuration needs the HashiCorp AWS provider.</span></p></blockquote><p><span>Terraform will download the provider when we run </span><code dir="ltr">terraform init</code><span>.</span></p><p><span>AWS is only one Terraform provider. Terraform also supports providers for Azure, Google Cloud, Kubernetes, GitHub, and many other platforms and services.</span></p><hr><h1><span>2. Configure the AWS Provider</span></h1><p><span>Next we tell the AWS provider which region we want to use:</span></p><div><pre dir="ltr"><code>provider "aws" {
  region = "us-west-2"
}</code></pre></div><p><span>This tells Terraform:</span></p><blockquote><p><span>When creating AWS resources, use the </span><code dir="ltr">us-west-2</code><span> region.</span></p></blockquote><p><span>Our AWS credentials do </span><strong><span>not</span></strong><span> need to be placed in </span><code dir="ltr">main.tf</code><span>.</span></p><p><span>Terraform can use the credentials configured earlier through:</span></p><div><pre dir="ltr"><code>aws configure</code></pre></div><p><span>This is much safer than hardcoding access keys in Terraform files.</span></p><hr><h1><span>3. Define the Resource</span></h1><p><span>Now we tell Terraform </span><strong><span>what we want AWS to create</span></strong><span>:</span></p><div><pre dir="ltr"><code>resource "aws_instance" "app_server" {
  ami           = "&lt;YOUR-AMI-ID&gt;"
  instance_type = "t3.micro"

  tags = {
    Name = "ExampleAppServerInstance"
  }
}</code></pre></div><p><span>Terraform resources generally follow this syntax:</span></p><div><pre dir="ltr"><code>resource "&lt;RESOURCE_TYPE&gt;" "&lt;LOCAL_NAME&gt;" {
  # configuration
}</code></pre></div><p><span>In our example:</span></p><div><pre dir="ltr"><code>resource "aws_instance" "app_server"</code></pre></div><p><span>means:</span></p><div><pre dir="ltr"><code>aws_instance
     ↓
Type of resource to create
(an AWS EC2 instance)

app_server
     ↓
Terraform's local name for this resource</code></pre></div><p><span>The name </span><code dir="ltr">app_server</code><span> does </span><strong><span>not</span></strong><span> become the EC2 instance's name in AWS.</span></p><p><span>The EC2 instance gets its visible name from this tag:</span></p><div><pre dir="ltr"><code>tags = {
  Name = "ExampleAppServerInstance"
}</code></pre></div><hr><h1><span>Understanding the EC2 Settings</span></h1><p><span>Two important values are being supplied to AWS:</span></p><div><pre dir="ltr"><code>ami           = "&lt;YOUR-AMI-ID&gt;"
instance_type = "t3.micro"</code></pre></div><h3><span>AMI</span></h3><p><span>AMI stands for </span><strong><span>Amazon Machine Image</span></strong><span>.</span></p><p><span>The AMI determines the starting image used for the EC2 instance, including things such as its operating system.</span></p><p><span>For example, an AMI could contain:</span></p><div><pre dir="ltr"><code>Amazon Linux
Ubuntu
Windows Server</code></pre></div><p><span>AMI IDs are </span><strong><span>region-specific</span></strong><span>, which is why you need an AMI that exists in </span><code dir="ltr">us-west-2</code><span>.</span></p><h3><span>Instance Type</span></h3><p><span>The instance type determines the compute characteristics of the EC2 instance.</span></p><p><span>For this lab we use:</span></p><div><pre dir="ltr"><code>instance_type = "t3.micro"</code></pre></div><hr><h1><span>Step 4 — Initialize Terraform</span></h1><p><span>Run:</span></p><div><pre dir="ltr"><code>terraform init</code></pre></div><p><code dir="ltr">terraform init</code><span> prepares the current directory for Terraform.</span></p><p><span>Among other things, Terraform sees:</span></p><div><pre dir="ltr"><code>required_providers {
  aws = {
    source = "hashicorp/aws"
  }
}</code></pre></div><p><span>and downloads the AWS provider.</span></p><p><span>You normally run </span><code dir="ltr">terraform init</code><span> when starting work with a Terraform configuration or after making certain provider/module changes.</span></p><p><span>You should see a message similar to:</span></p><div><pre dir="ltr"><code>Terraform has been successfully initialized!</code></pre></div><hr><h1><span>Step 5 — Validate the Configuration</span></h1><p><span>Run:</span></p><div><pre dir="ltr"><code>terraform validate</code></pre></div><p><span>This checks whether the Terraform configuration is syntactically valid and internally consistent.</span></p><p><span>A successful result should look similar to:</span></p><div><pre dir="ltr"><code>Success! The configuration is valid.</code></pre></div><p><span>Notice that this does </span><strong><span>not</span></strong><span> create anything in AWS.</span></p><hr><h1><span>Step 6 — Preview the Changes</span></h1><p><span>Before creating infrastructure, run:</span></p><div><pre dir="ltr"><code>terraform plan</code></pre></div><p><span>This is an important Terraform command.</span></p><p><span>Terraform examines your configuration and determines what changes it would need to make.</span></p><p><span>You should see something similar to:</span></p><div><pre dir="ltr"><code>Plan: 1 to add, 0 to change, 0 to destroy.</code></pre></div><p><span>Think of </span><code dir="ltr">terraform plan</code><span> as:</span></p><blockquote><p><span>"Terraform, show me what you're planning to do before you actually do it."</span></p></blockquote><p><span>Nothing should be created yet.</span></p><hr><h1><span>Step 7 — Create the EC2 Instance</span></h1><p><span>Run:</span></p><div><pre dir="ltr"><code>terraform apply</code></pre></div><p><span>Terraform will display its proposed changes and ask:</span></p><div><pre dir="ltr"><code>Do you want to perform these actions?

Enter a value:</code></pre></div><p><span>Enter:</span></p><div><pre dir="ltr"><code>yes</code></pre></div><p><span>Terraform will then call the AWS APIs and create the EC2 instance.</span></p><p><span>Eventually you should see something similar to:</span></p><div><pre dir="ltr"><code>Apply complete! Resources: 1 added, 0 changed, 0 destroyed.</code></pre></div><hr><h1><span>Step 8 — Verify the Resource</span></h1><p><span>Open the AWS Console and navigate to:</span></p><div><pre dir="ltr"><code>EC2 → Instances</code></pre></div><p><span>Find:</span></p><div><pre dir="ltr"><code>ExampleAppServerInstance</code></pre></div><p><span>You have now created AWS infrastructure using code rather than manually creating it through the AWS Console.</span></p><p><span>That is the basic idea behind </span><strong><span>Infrastructure as Code</span></strong><span>.</span></p><div><pre dir="ltr"><code>main.tf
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
EC2 Instance</code></pre></div><hr><h1><span>Step 9 — Look at Terraform State</span></h1><p><span>Run:</span></p><div><pre dir="ltr"><code>ls -la</code></pre></div><p><span>You should now see a file named:</span></p><div><pre dir="ltr"><code>terraform.tfstate</code></pre></div><p><span>Terraform uses its </span><strong><span>state</span></strong><span> to keep track of the infrastructure it manages.</span></p><p><span>You can also ask Terraform which resources it currently manages:</span></p><div><pre dir="ltr"><code>terraform state list</code></pre></div><p><span>You should see:</span></p><div><pre dir="ltr"><code>aws_instance.app_server</code></pre></div><p><span>This corresponds to:</span></p><div><pre dir="ltr"><code>resource "aws_instance" "app_server"</code></pre></div><p><span>Terraform state is extremely important in real-world Terraform environments.</span></p><hr><h1><span>Step 10 — Destroy the Infrastructure</span></h1><p><span>One of the benefits of IaC is that Terraform can also cleanly remove infrastructure it manages.</span></p><p><span>Run:</span></p><div><pre dir="ltr"><code>terraform destroy</code></pre></div><p><span>Terraform will show what it intends to delete.</span></p><p><span>Enter:</span></p><div><pre dir="ltr"><code>yes</code></pre></div><p><span>You should eventually see:</span></p><div><pre dir="ltr"><code>Destroy complete! Resources: 1 destroyed.</code></pre></div><p><span>Verify in the AWS Console that the EC2 instance is being terminated.</span></p><p><span>Do </span><strong><span>not</span></strong><span> delete </span><code dir="ltr">main.tf</code><span> yet—we will modify the configuration in Part 2.</span></p><hr><h1><span>Part 2 — Using Terraform Variables</span></h1><p><span>Our first configuration contained:</span></p><div><pre dir="ltr"><code>tags = {
  Name = "ExampleAppServerInstance"
}</code></pre></div><p><span>The EC2 name is therefore </span><strong><span>hardcoded</span></strong><span>.</span></p><p><span>Hardcoding values makes configurations less reusable.</span></p><p><span>Imagine that we wanted to use the same Terraform configuration to create instances named:</span></p><div><pre dir="ltr"><code>development-server
testing-server
production-server</code></pre></div><p><span>We don't want to rewrite </span><code dir="ltr">main.tf</code><span> every time.</span></p><p><span>Instead, we can use </span><strong><span>Terraform input variables</span></strong><span>.</span></p><hr><h1><span>Step 1 — Create </span><code dir="ltr">variables.tf</code></h1><p><span>Create:</span></p><div><pre dir="ltr"><code>variables.tf</code></pre></div><p><span>Add:</span></p><div><pre dir="ltr"><code>variable "instance_name" {
  description = "Value of the Name tag for the EC2 instance"
  type        = string
  default     = "ExampleAppServerInstance"
}</code></pre></div><p><span>This declares an input variable named:</span></p><div><pre dir="ltr"><code>instance_name</code></pre></div><p><span>The variable expects a:</span></p><div><pre dir="ltr"><code>string</code></pre></div><p><span>and has a default value of:</span></p><div><pre dir="ltr"><code>ExampleAppServerInstance</code></pre></div><hr><h1><span>Step 2 — Update </span><code dir="ltr">main.tf</code></h1><p><span>Change the tags section from:</span></p><div><pre dir="ltr"><code>tags = {
  Name = "ExampleAppServerInstance"
}</code></pre></div><p><span>to:</span></p><div><pre dir="ltr"><code>tags = {
  Name = var.instance_name
}</code></pre></div><p><span>Your </span><code dir="ltr">main.tf</code><span> should now look like:</span></p><div><pre dir="ltr"><code>terraform {
  required_providers {
    aws = {
      source = "hashicorp/aws"
    }
  }
}

provider "aws" {
  region = "us-west-2"
}

resource "aws_instance" "app_server" {
  ami           = "&lt;YOUR-AMI-ID&gt;"
  instance_type = "t3.micro"

  tags = {
    Name = var.instance_name
  }
}</code></pre></div><p><span>Notice the difference:</span></p><div><pre dir="ltr"><code>BEFORE

Name = "ExampleAppServerInstance"

          ↓

AFTER

Name = var.instance_name</code></pre></div><p><code dir="ltr">main.tf</code><span> is now asking Terraform to get the value from the </span><code dir="ltr">instance_name</code><span> variable.</span></p><hr><h1><span>Step 3 — Create </span><code dir="ltr">testing.tfvars</code></h1><p><span>We've </span><strong><span>declared</span></strong><span> the variable, but we can also supply a different value.</span></p><p><span>Create:</span></p><div><pre dir="ltr"><code>testing.tfvars</code></pre></div><p><span>Add:</span></p><div><pre dir="ltr"><code>instance_name = "TestingAppServer"</code></pre></div><p><span>There is an important distinction here.</span></p><p><code dir="ltr">variables.tf</code><span> </span><strong><span>declares</span></strong><span> variables:</span></p><div><pre dir="ltr"><code>variable "instance_name" {
  type = string
}</code></pre></div><p><code dir="ltr">testing.tfvars</code><span> </span><strong><span>assigns values</span></strong><span> to those variables:</span></p><div><pre dir="ltr"><code>instance_name = "TestingAppServer"</code></pre></div><p><span>Think of it as:</span></p><div><pre dir="ltr"><code>variables.tf
"What inputs does this configuration accept?"

            ↓

testing.tfvars
"What values should we use for those inputs?"

            ↓

main.tf
"Use those values to configure our infrastructure."</code></pre></div><hr><h1><span>Step 4 — Apply the Variable File</span></h1><p><span>Run:</span></p><div><pre dir="ltr"><code>terraform plan -var-file="testing.tfvars"</code></pre></div><p><span>Review the plan.</span></p><p><span>Then run:</span></p><div><pre dir="ltr"><code>terraform apply -var-file="testing.tfvars"</code></pre></div><p><span>Enter:</span></p><div><pre dir="ltr"><code>yes</code></pre></div><p><span>Terraform will use:</span></p><div><pre dir="ltr"><code>instance_name = "TestingAppServer"</code></pre></div><p><span>instead of the default value.</span></p><p><span>Verify the instance in the AWS Console.</span></p><p><span>Its name should now be:</span></p><div><pre dir="ltr"><code>TestingAppServer</code></pre></div><hr><h1><span>Part 3 — Terraform Outputs</span></h1><p><span>Variables allow information to go </span><strong><span>into</span></strong><span> a Terraform configuration.</span></p><p><span>Outputs allow useful information to come </span><strong><span>out</span></strong><span>.</span></p><p><span>Think of it similarly to a function:</span></p><div><pre dir="ltr"><code>              Terraform Configuration

Inputs  ──────────────►  main.tf  ──────────────► Outputs

variables.tf                                      outputs.tf</code></pre></div><p><span>Create:</span></p><div><pre dir="ltr"><code>outputs.tf</code></pre></div><p><span>Add:</span></p><div><pre dir="ltr"><code>output "instance_id" {
  description = "ID of the EC2 instance"
  value       = aws_instance.app_server.id
}

output "public_ip" {
  description = "Public IP address of the EC2 instance"
  value       = aws_instance.app_server.public_ip
}</code></pre></div><p><span>Run:</span></p><div><pre dir="ltr"><code>terraform apply -var-file="testing.tfvars"</code></pre></div><p><span>After the apply completes, Terraform should display the output values.</span></p><p><span>You can also display them at any time with:</span></p><div><pre dir="ltr"><code>terraform output</code></pre></div><p><span>Notice the resource reference:</span></p><div><pre dir="ltr"><code>aws_instance.app_server.id</code></pre></div><p><span>This follows the pattern:</span></p><div><pre dir="ltr"><code>RESOURCE TYPE . RESOURCE NAME . ATTRIBUTE

aws_instance  . app_server    . id</code></pre></div><p><span>This is how Terraform resources can reference information from other resources.</span></p><hr><h1><span>Part 4 — Make a Change</span></h1><p><span>Infrastructure as Code isn't just about creating resources.</span></p><p><span>Terraform can also determine how existing infrastructure needs to change.</span></p><p><span>Change:</span></p><div><pre dir="ltr"><code>instance_name = "TestingAppServer"</code></pre></div><p><span>in </span><code dir="ltr">testing.tfvars</code><span> to:</span></p><div><pre dir="ltr"><code>instance_name = "MyUpdatedServer"</code></pre></div><p><span>Run:</span></p><div><pre dir="ltr"><code>terraform plan -var-file="testing.tfvars"</code></pre></div><p><span>Look carefully at the output.</span></p><p><span>Terraform compares:</span></p><div><pre dir="ltr"><code>Desired configuration
        ↓
       vs.
        ↓
Current infrastructure/state</code></pre></div><p><span>and determines what needs to change.</span></p><p><span>Then apply it:</span></p><div><pre dir="ltr"><code>terraform apply -var-file="testing.tfvars"</code></pre></div><p><span>Verify the updated tag in AWS.</span></p><hr><h1><span>Clean Up</span></h1><p><span>Destroy everything created by this configuration:</span></p><div><pre dir="ltr"><code>terraform destroy -var-file="testing.tfvars"</code></pre></div><p><span>Enter:</span></p><div><pre dir="ltr"><code>yes</code></pre></div><p><span>Verify that the EC2 instance has been terminated.</span></p><hr><h1><span>Bonus Milestone — Parameterize a VPC</span></h1><p><span>For the bonus exercise, work with a Terraform configuration that creates a VPC and subnets.</span></p><p><span>First, examine the existing configuration and identify any hardcoded CIDR blocks such as:</span></p><div><pre dir="ltr"><code>cidr_block = "10.0.0.0/16"</code></pre></div><p><span>or:</span></p><div><pre dir="ltr"><code>cidr_block = "10.0.1.0/24"</code></pre></div><p><span>Your goal is to replace these hardcoded values with Terraform variables.</span></p><p><span>For example, instead of:</span></p><div><pre dir="ltr"><code>resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}</code></pre></div><p><span>you might use:</span></p><div><pre dir="ltr"><code>resource "aws_vpc" "main" {
  cidr_block = var.vpc_cidr
}</code></pre></div><p><span>Then declare the variable in </span><code dir="ltr">variables.tf</code><span>:</span></p><div><pre dir="ltr"><code>variable "vpc_cidr" {
  description = "CIDR block for the VPC"
  type        = string
}</code></pre></div><p><span>And assign its value in </span><code dir="ltr">test.tfvars</code><span>:</span></p><div><pre dir="ltr"><code>vpc_cidr = "10.0.0.0/16"</code></pre></div><p><span>Do the same thing for the subnet CIDR blocks.</span></p><p><span>Your final configuration should separate:</span></p><div><pre dir="ltr"><code>variables.tf
    ↓
Declares the inputs

test.tfvars
    ↓
Provides environment-specific values

main.tf
    ↓
Defines the infrastructure using those inputs</code></pre></div><p><span>Run:</span></p><div><pre dir="ltr"><code>terraform init
terraform validate
terraform plan -var-file="test.tfvars"
terraform apply -var-file="test.tfvars"</code></pre></div><p><span>Verify the VPC and subnets in AWS.</span></p><p><span>When finished:</span></p><div><pre dir="ltr"><code>terraform destroy -var-file="test.tfvars"</code></pre></div><hr><h1><span>Key Takeaways</span></h1><p><span>By the end of this lab, you have worked through the core Terraform workflow:</span></p><div><pre dir="ltr"><code>WRITE
  main.tf
     ↓
INITIALIZE
  terraform init
     ↓
VALIDATE
  terraform validate
     ↓
PREVIEW
  terraform plan
     ↓
CREATE / UPDATE
  terraform apply
     ↓
TRACK
  terraform.tfstate
     ↓
REMOVE
  terraform destroy</code></pre></div><p><span>The most important concepts are:</span></p><div><div><div>
Concept | Purpose
-- | --
Provider | Lets Terraform communicate with a platform such as AWS
Resource | Describes infrastructure Terraform should manage
main.tf | Commonly contains the main infrastructure definitions
Variable | Makes configuration reusable by accepting input values
.tfvars | Supplies values for variables
Output | Exposes useful information about created infrastructure
State | Tracks infrastructure Terraform manages
terraform init | Initializes the working directory and downloads providers
terraform validate | Checks the configuration
terraform plan | Previews proposed infrastructure changes
terraform apply | Makes the proposed changes
terraform destroy | Removes infrastructure managed by the configuration

</div></div></div><p><span>The central idea to remember is:</span></p><blockquote><p><strong><span>Terraform lets us describe the infrastructure we want. Terraform then determines what actions are necessary to make the real infrastructure match that desired configuration.</span></strong></p></blockquote></body></html>