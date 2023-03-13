# Goals for today
Get secrets in Terraform to work.  Then, get EKS to work as part of a CI/CD pipeline.  Finally, create the Terraform file for EKS.


# Presentation guidelines

Please read here: https://github.com/neerajk555/CloudFoundation/wiki/Presentation-Guidelines


# Goals in order:

1. 1. Finish ECS - get containers running susccesfullly on cloud
1. 2. Get a terraform file for that - main.tf file
1. 3. Try to get the same containers working in EKS
1. 4. Once you do step 3 (manually), create a terraform file for the EKS flow
1. 5. Automate the terraform apply via the buildspec.yaml file


* In our capstone, we will bring together a lot of the concepts that we've explored thus far in the class.



* We will start with an existing React application that simply maintains a todo list - see here: https://github.com/neerajk555/react-new-todo.git

* todo-data.json can be found here - https://github.com/neerajk555/react-new-todo/blob/main/todo-data.json 


* Our goal will be to Dockerize/containerize the React application and then set it up for CI/CD utilizing AWS services. The challenge for you is to write the Docker File and Terraform steps. You may consider Capstone 1 for reference! 


* The flow will look like something like this:
<img width="773" alt="Screen Shot 2023-01-20 at 12 04 34 PM" src="https://user-images.githubusercontent.com/25653204/213760116-406c4617-8b29-429d-a6d7-65e8ec7df110.png">

* Get it deployed to ECS first, then we can try EKS later!

* We will load the initial todos that get displayed in the application by hitting an API which utilizes a Lambda that will then retrieve the initial todos from an S3 bucket (which you populate)
 
* The first thing you can do is create an API endpoint through API Gateway which calls an AWS lambda that will pull JSON data from an S3 bucket

* The second thing you will need to do is containerize the application by using a Dockerfile.

* Then, setup CI/CD with Codebuild + Codepipeline - upload the image to ECR, and set it up such that every time you update the github repository the Docker image is rebuilt and redeployed.

* Redeployed where though?  Good question -  you will need to deploy your container to an orchestrator - you will use Fargate + ECS.  Set that up as well!

* Finally you will utilize Terraform to manage our infrastructure.  

_For high availability and disaster recovery, you will deploy our application to 2 AZ or regions.  We will also want our S3 buckets to live in 2 different regions/AZ as well.  _



Notes:
* For the React application, you will just have to update the endpoint on line 10 here: https://github.com/neerajk555/react-new-todo/blob/main/src/components/PersonList.js  and replace that endpoint with whatever is generated via AWS API gateway. 
* You may run into some CORS issues but resolve by setting the appropriate headers.  Read below:


Cross-Origin Resource Sharing (CORS) is a security feature that restricts the ability of web pages to make requests to resources located on a different domain. If you are getting CORS errors when trying to access an API hosted on Amazon API Gateway, you can try the following steps to fix the issue:

Configure API Gateway to return the necessary CORS headers:
Open the Amazon API Gateway console.
Select the desired API.

Go to the "Actions" menu, and select "Enable CORS".
In the CORS configuration, add the necessary "Access-Control-Allow-Origin" header, which specifies the domain that is allowed to make CORS requests to the API. For example, you can set it to "*" to allow requests from any domain, or you can specify a specific domain name.
Save the changes.

Enable CORS for the specific resource and method:
In the Amazon API Gateway console, go to the "Resources" section of your API.
Select the desired resource and method.
Go to the "Actions" menu and select "Enable CORS".
Configure the CORS options as necessary.
Save the changes.

Deploy the API:
In the Amazon API Gateway console, go to the "Actions" menu and select "Deploy API".
Select a deployment stage, or create a new one.
Save the changes.

After completing these steps, the API should return the necessary CORS headers and allow CORS requests from the specified domain. Keep in mind that changes to the API may take a few minutes to propagate.
Note: Make sure that your client-side code is correctly sending the "Origin" header with each request, as this header is used by the API to determine whether to allow the request.


# A note on Terraform
Once you create your Terraform files, note that it is possible to automate Terraform being applied via your CI/CD pipeline.

Here is a sample buildspec.yaml file (for Codebuild that would install and run Terraform on the build machine:

```
version: 0.2

phases:
  install:
    runtime-versions:
      terraform: 1.1.0
    commands:
      - echo "Installing Terraform"
      - curl -o terraform.zip https://releases.hashicorp.com/terraform/1.1.0/terraform_1.1.0_linux_amd64.zip
      - unzip terraform.zip
      - chmod +x terraform
      - mv terraform /usr/local/bin/
  build:
    commands:
      - echo "Building infrastructure with Terraform"
      - cd terraform/
      - terraform init
      - terraform apply --auto-approve
  post_build:
    commands:
      - echo "Build complete"

```

In this example, the install phase installs Terraform on the build server by downloading the latest version from the HashiCorp website, extracting it, and moving it to the /usr/local/bin/ directory. The build phase then uses Terraform to initialize the project and apply the infrastructure changes. Finally, the post_build phase is run after the build completes.

To customize this example for your own use case, you will need to modify the Terraform commands in the build phase to match your own Terraform project directory structure and commands.

## Full Terraform file

```
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 4.16"
    }
  }
  required_version = ">= 1.2.0"
}

provider "aws" {
  region     = "us-west-2"
  access_key = "*****"
  secret_key = "*****"
}

/* ------- S3 Bucket ------ */
resource "aws_s3_bucket" "arev-tf-cp2-bucket-create" {
  bucket = "arev-tf-cp2-bucket"
}

resource "aws_s3_bucket_versioning" "arev-tf-cp2-bucket-verison" {
  bucket = aws_s3_bucket.arev-tf-cp2-bucket-create.id
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_object" "arev-tf-cp2-bucket-add" {
  for_each = fileset("./jsondata/", "**")
  bucket   = aws_s3_bucket.arev-tf-cp2-bucket-create.id
  key      = each.key
  source   = "./jsondata/${each.value}"
  etag     = filemd5("./jsondata/${each.value}")
}


/* ------- AWS Lambda ------ */
# data "aws_iam_role" "arev-tf-cp2-lambda-role" {
#   name = "room3-capstone2-gettodos-lambda-role"
# }

# data "archive_file" "arev-lambda-zip" {
#   type        = "zip"
#   source_file = "./resources/lambda.py"
#   output_path = "./resources/lambda_function.zip"
# }

# resource "aws_lambda_function" "arev-tf-cp2-lambda-create" {
#   function_name    = "arev-tf-cp2-lambda"
#   filename         = data.archive_file.arev-lambda-zip.output_path
#   source_code_hash = data.archive_file.arev-lambda-zip.output_base64sha256
#   role             = data.aws_iam_role.arev-tf-cp2-lambda-role.arn
#   handler          = "arev-tf-cp2-lambda.lambda_handler"
#   runtime          = "python3.9"
# }


# /* ------- API Gateway ------ */
# resource "aws_api_gateway_rest_api" "arev-tf-cp2-api-create" {

# }


/* ------- ECR Repo ------ */
resource "aws_ecr_repository" "arev-tf-cp2-ecr-repo" {
  name = "arev-tf-cp2-ecr-repo"
}



/* ------- CodeBuild Project ------ */
resource "aws_iam_role" "codebuild-ecr-role" {
  name               = "arev-tf-cp2-cb-role"
  assume_role_policy = data.aws_iam_policy_document.assume-codebuild-policy.json
}

data "aws_iam_policy_document" "assume-codebuild-policy" {
  statement {
    actions = ["sts:AssumeRole"]

    principals {
      type        = "Service"
      identifiers = ["codebuild.amazonaws.com"]
    }
  }
}

resource "aws_iam_role_policy" "codebuild-policy" {
  role = aws_iam_role.codebuild-ecr-role.id

  policy = <<POLICY
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Resource": [
        "*"
      ],
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:*"
      ],
      "Resource": [
        "${aws_s3_bucket.codepipeline_bucket.arn}",
        "${aws_s3_bucket.codepipeline_bucket.arn}/*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "ecs:UpdateService"
      ],
      "Resource": [
        "*"
      ]
    }
  ]
}
POLICY
}

resource "aws_iam_role_policy_attachment" "codebuild-ecr-policy" {
  role       = aws_iam_role.codebuild-ecr-role.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryPowerUser"
}


resource "aws_codebuild_project" "arev-tf-cp2-cb-create" {
  name         = "arev-tf-cp2-codebuild"
  description  = "arev-tf-codebuild-project"
  service_role = aws_iam_role.codebuild-ecr-role.arn

  artifacts {
    type = "NO_ARTIFACTS"
  }

  environment {
    compute_type                = "BUILD_GENERAL1_SMALL"
    image                       = "aws/codebuild/standard:3.0"
    type                        = "LINUX_CONTAINER"
    image_pull_credentials_type = "CODEBUILD"

    privileged_mode = true

    environment_variable {
      name  = "AWS_ACCOUNT_ID"
      value = "962804699607"
    }
    environment_variable {
      name  = "AWS_DEFAULT_REGION"
      value = "us-west-2"
    }
    environment_variable {
      name  = "IMAGE_REPO_NAME"
      value = aws_ecr_repository.arev-tf-cp2-ecr-repo.id
    }
    environment_variable {
      name  = "IMAGE_TAG"
      value = "latest"
    }
    environment_variable {
      name  = "CLUSTER_NAME"
      value = aws_ecs_cluster.arev-tf-cp2-cluster.id
    }
    environment_variable {
      name  = "SERVICE_NAME"
      value = aws_ecs_service.arev-tf-cp2_service.id
    }
  }

  source {
    type            = "GITHUB"
    location        = "https://github.com/stevenng/room3capstone2.git"
    git_clone_depth = 1
  }
}



/* ------- CodePipeline ------ */
resource "aws_codepipeline" "arev-tf-cp2-cp-create" {
  name     = "arev-tf-cp2-codepipeline"
  role_arn = aws_iam_role.codepipeline-service-role.arn

  artifact_store {
    location = aws_s3_bucket.codepipeline_bucket.bucket
    type     = "S3"
  }

  stage {
    name = "Source"

    action {
      name             = "Source"
      category         = "Source"
      owner            = "AWS"
      provider         = "CodeStarSourceConnection"
      version          = "1"
      run_order        = 1
      output_artifacts = ["source_output"]

      configuration = {
        "ConnectionArn"    = aws_codestarconnections_connection.arev-tf-cp2-connection.arn
        "FullRepositoryId" = "tewqs-a/room3capstone2"
        "BranchName"       = "master"
      }
    }
  }

  stage {
    name = "Build"

    action {
      name            = "Build"
      category        = "Build"
      owner           = "AWS"
      provider        = "CodeBuild"
      input_artifacts = ["source_output"]
      version         = "1"
  
      configuration = {
        "ProjectName" = aws_codebuild_project.arev-tf-cp2-cb-create.id
      }
    }
  }
}

resource "aws_s3_bucket" "codepipeline_bucket" {
  bucket = "arev-cp-artifact-bucket"
}

resource "aws_s3_bucket_acl" "codepipeline_bucket_acl" {
  bucket = aws_s3_bucket.codepipeline_bucket.id
  acl    = "private"
}

resource "aws_iam_role" "codepipeline-service-role" {
  name               = "arev-tf-cp2-cp-role"
  assume_role_policy = data.aws_iam_policy_document.assume-codepipeline-policy.json
}

data "aws_iam_policy_document" "assume-codepipeline-policy" {
  statement {
    actions = ["sts:AssumeRole"]

    principals {
      type        = "Service"
      identifiers = ["codepipeline.amazonaws.com"]
    }
  }
}

resource "aws_iam_role_policy" "codepipeline_policy" {
  name = "codepipeline_policy"
  role = aws_iam_role.codepipeline-service-role.id

  policy = <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect":"Allow",
      "Action": [
        "s3:GetObject",
        "s3:GetObjectVersion",
        "s3:GetBucketVersioning",
        "s3:PutObjectAcl",
        "s3:PutObject"
      ],
      "Resource": [
        "${aws_s3_bucket.codepipeline_bucket.arn}",
        "${aws_s3_bucket.codepipeline_bucket.arn}/*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "codestar-connections:UseConnection"
      ],
      "Resource": "${aws_codestarconnections_connection.arev-tf-cp2-connection.id}"
    },
    {
      "Effect": "Allow",
      "Action": [
        "codebuild:BatchGetBuilds",
        "codebuild:StartBuild"
      ],
      "Resource": "*"
    }
  ]
}
EOF
}


/* ------ CodeStar Connection ------ */
resource "aws_codestarconnections_connection" "arev-tf-cp2-connection" {
  name          = "arev-tf-cp2-cs-connection"
  provider_type = "GitHub"
}


# Providing a reference to our default VPC
resource "aws_default_vpc" "default_vpc" {
}

# Providing a reference to our default subnets
resource "aws_default_subnet" "default_subnet_a" {
  availability_zone = "us-west-2a"
}

resource "aws_default_subnet" "default_subnet_b" {
  availability_zone = "us-west-2b"
}

resource "aws_default_subnet" "default_subnet_c" {
  availability_zone = "us-west-2c"
}


resource "aws_ecs_cluster" "arev-tf-cp2-cluster" {
  name = "arev-tf-cp2-cluster" # Naming the cluster
}

resource "aws_ecs_task_definition" "arev-tf-cp2-task" {
  family                   = "arev-tf-cp2-task" # Naming our first task
  container_definitions    = <<DEFINITION
  [
    {
      "name": "arev-tf-cp2-task",
      "image": "${aws_ecr_repository.arev-tf-cp2-ecr-repo.repository_url}",
      "essential": true,
      "portMappings": [
        {
          "containerPort": 3000,
          "hostPort": 3000
        }
      ],
      "memory": 512,
      "cpu": 256
    }
  ]
  DEFINITION
  requires_compatibilities = ["FARGATE"] # Stating that we are using ECS Fargate
  network_mode             = "awsvpc"    # Using awsvpc as our network mode as this is required for Fargate
  memory                   = 512         # Specifying the memory our container requires
  cpu                      = 256         # Specifying the CPU our container requires
  execution_role_arn       = aws_iam_role.ecsTaskExecutionRole.arn
}

# data "aws_iam_role" "ecsTaskExecutionRole" {
#   name = "ecsTaskExecutionRole"
# }

resource "aws_iam_role" "ecsTaskExecutionRole" {
  name               = "arevTaskExecutionRole"
  assume_role_policy = data.aws_iam_policy_document.assume_role_policy.json
}

data "aws_iam_policy_document" "assume_role_policy" {
  statement {
    actions = ["sts:AssumeRole"]

    principals {
      type        = "Service"
      identifiers = ["ecs-tasks.amazonaws.com"]
    }
  }
}

resource "aws_iam_role_policy_attachment" "ecsTaskExecutionRole_policy" {
  role       = aws_iam_role.ecsTaskExecutionRole.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy"
}

resource "aws_alb" "application_load_balancer" {
  name               = "arev-tf-cp2-alb" # Naming our load balancer
  load_balancer_type = "application"
  subnets = [ # Referencing the default subnets
    "${aws_default_subnet.default_subnet_a.id}",
    "${aws_default_subnet.default_subnet_b.id}",
    "${aws_default_subnet.default_subnet_c.id}"
  ]
  # Referencing the security group
  security_groups = ["${aws_security_group.load_balancer_security_group.id}"]
}

# Creating a security group for the load balancer:
resource "aws_security_group" "load_balancer_security_group" {
  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"] # Allowing traffic in from all sources
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_lb_target_group" "target_group" {
  name        = "arev-tf-cp2-tg"
  port        = 80
  protocol    = "HTTP"
  target_type = "ip"
  vpc_id      = aws_default_vpc.default_vpc.id # Referencing the default VPC
}

resource "aws_lb_listener" "listener" {
  load_balancer_arn = aws_alb.application_load_balancer.arn # Referencing our load balancer
  port              = "80"
  protocol          = "HTTP"
  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.target_group.arn # Referencing our target group
  }
}

resource "aws_ecs_service" "arev-tf-cp2_service" {
  name            = "arev-tf-cp2-service"                        # Naming our first service
  cluster         = aws_ecs_cluster.arev-tf-cp2-cluster.id       # Referencing our created Cluster
  task_definition = aws_ecs_task_definition.arev-tf-cp2-task.arn # Referencing the task our service will spin up
  launch_type     = "FARGATE"
  desired_count   = 3 # Setting the number of containers to 3

  load_balancer {
    target_group_arn = aws_lb_target_group.target_group.arn # Referencing our target group
    container_name   = aws_ecs_task_definition.arev-tf-cp2-task.family
    container_port   = 3000 # Specifying the container port
  }

  network_configuration {
    subnets          = ["${aws_default_subnet.default_subnet_a.id}", "${aws_default_subnet.default_subnet_b.id}", "${aws_default_subnet.default_subnet_c.id}"]
    assign_public_ip = true                                                # Providing our containers with public IPs
    security_groups  = ["${aws_security_group.service_security_group.id}"] # Setting the security group
  }
}


resource "aws_security_group" "service_security_group" {
  ingress {
    from_port = 0
    to_port   = 0
    protocol  = "-1"
    # Only allowing traffic in from the load balancer security group
    security_groups = ["${aws_security_group.load_balancer_security_group.id}"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

Please check out https://blog.gruntwork.io/a-comprehensive-guide-to-managing-secrets-in-your-terraform-code-1d586955ace1

# EKS lab
Note that in order to get an EKS up and running successfully you will likely have to grant your IAM user permissions for `iam:GetInstanceProfile` - so please go ahead and do that before following the guided instructions for EKS.

If you don't do that you may run into this issue:


<img width="1427" alt="Screen Shot 2023-03-12 at 1 25 47 PM" src="https://user-images.githubusercontent.com/25653204/224561640-3fd0d1e8-c2fa-4356-9944-7f7ad38106ca.png">

Go to IAM -> Your user -> Add permisssions -> Add inline policy -> Choose IAM service -> Under Access Level -> Read -> Choose GetInstanceProfile -> Review Policy


<img width="1258" alt="Screen Shot 2023-03-12 at 1 34 17 PM" src="https://user-images.githubusercontent.com/25653204/224562058-de8737d4-7211-40e0-851c-1bacebdef2b2.png">


Under Resources -> Select "All resources" -> Create the policy and then attach it to your user:

<img width="1339" alt="Screen Shot 2023-03-12 at 1 35 26 PM" src="https://user-images.githubusercontent.com/25653204/224562099-c85dfd38-16e5-4430-a32e-83cad8a13eff.png">

Then, go ahead and run the `eksctl create cluster -f cluster.yaml` command.  Be sure to modify the cluster name to make it unique, and be sure to only create resources in `us-west-2`.





