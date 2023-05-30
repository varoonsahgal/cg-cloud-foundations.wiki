In this lab, we will see how Terraform import works.

First, create a new directory called "tfimport".  Then, create a main.tf file inside that directory - it should look like this

Be sure to change the tag name of the EC2 instance to something unique for yourself

```js
terraform {
  required_version = ">= 1.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = ">= 2.0.0"
    }
  }
}

provider "aws" {
  region  = "us-west-2"
}

resource "aws_instance" "vs-terraform-instance" {
  ami="ami-05271c3476a27e1a6"
  instance_type="t2.micro"

   tags = {
    Name = "VarooninstanceTF"
  }

}
```

Run `terraform plan` and then `terraform apply --autocomplete` if everything in plan looks good!


Then, create an EC2 instance directly in the console.  Go forward with the defaults and proceed without an SSH key.  You can name it `<Your initials-EC2Console>`

