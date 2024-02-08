# Capstone overview


* In our capstone, we will bring together a lot of the concepts that we've explored thus far in the class.

* If you want to use a different application, please feel free - you will have to create the Dockerfile for that...


* Please prep a short presentation for Friday as well.  Each member should speak about 3-4 minutes max.

* We will start with an existing React application that simply maintains a todo list - see here: https://github.com/neerajk555/react-new-todo.git

* todo-data.json can be found here - https://github.com/neerajk555/react-new-todo/blob/main/todo-data.json 


* Our goal will be to Dockerize/containerize the React application and then set it up for CI/CD utilizing AWS services. The challenge for you is to write the Docker File and Terraform steps. You may consider Capstone 1 for reference! 


* The flow will look like something like this:
<img width="773" alt="Screen Shot 2023-01-20 at 12 04 34 PM" src="https://user-images.githubusercontent.com/25653204/213760116-406c4617-8b29-429d-a6d7-65e8ec7df110.png">

* Get it deployed to ECS first, then get it deployed to EKS later!

* We will load the initial todos that get displayed in the application by hitting an API which utilizes a Lambda that will then retrieve the initial todos from an S3 bucket (which you populate)
 
* The first thing you can do is create an API endpoint through API Gateway which calls an AWS lambda that will pull JSON data from an S3 bucket

* The second thing you will need to do is containerize the application by using a Dockerfile.

* Then, setup CI/CD with Codebuild + Codepipeline - upload the image to ECR, and set it up such that every time you update the github repository the Docker image is rebuilt and redeployed.

* Redeployed where though?  Good question -  you will need to deploy your container to an orchestrator - you will use Fargate + ECS.  Set that up as well!

* Finally you will utilize Terraform to manage our infrastructure.  

* Once you finish building your ECS pipeline, you can start adding a deployment of the same image to EKS using the same pipeline. Note that typically we would never deploy the same application to 2 different orchestrators (ECS and EKS), but for our purposes it's fine
 


## Goals in order:

1. Get the serverless stack up and running - including your lambda, s3 bucket + API gateway.  Note that we have a guide to help you setup your API gateway + Lambda stack - in that guide there is a deliberate error that you will run into.  You should be able to troubleshoot and fix!
2. Create a Dockerfile for the sample application. Start setting up your CI/CD pipeline using Codebuild and Codepipeline.
3. Get ECS to work through the AWS console (manually). 
4. Get your containers to run successfully on the cloud. 
5. Document all your challenges as you go through this and please take screenshots. 

6. Setup a terraform file for everything - main.tf file. Use capstone 1 as a reference.
7. Get secrets in Terraform to work. Please do NOT put your access credentials in a Github repository.  For secrets management in Terraform, check out [this link](https://blog.gruntwork.io/a-comprehensive-guide-to-managing-secrets-in-your-terraform-code-1d586955ace1)

8. You also probably want to setup your Terraform state to live in an S3 buckets to team members can not overwrite it.

8.5 Challenge exercise: see if you can create your own Docker image for Codebuild with Terraform pre-installed.  This saves us the minute or 2  that it takes to install Terraform on the Codebuild server each time we do a deployment.

9. Now, Try to get the same containers working in EKS through the aws console.
10. Then create a terraform file for the EKS flow
11. Automate the terraform apply via the buildspec.yaml file as well for both ECS and EKS.


## Additional Notes
* For the React application, you will just have to update the endpoint on line 10 here: https://github.com/neerajk555/react-new-todo/blob/main/src/components/PersonList.js  and replace that endpoint with whatever is generated via AWS API gateway. 
* You may run into some CORS issues but you can resolve those by setting the appropriate headers.  Read below:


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



Please check out https://blog.gruntwork.io/a-comprehensive-guide-to-managing-secrets-in-your-terraform-code-1d586955ace1

# Deploying to EKS 

If and when you finish deploying to ECS, you can start to work on deploying to EKS as well using the same build pipeline.  You can refer to the guide on EKS that we put together here for help in setting up your CI/CD pipeline: https://github.com/varoonsahgal/cg-capstone-2-docs

To setup an EKS cluster - just have one person in your breakout room do this please - you can refer to the instructions here: https://github.com/varoonsahgal/cg-cloud-foundations/wiki/EKS-Cluster-setup



Note that in order to get an EKS up and running successfully you may have to grant your IAM user permissions for `iam:GetInstanceProfile` - so please go ahead and do that before following the guided instructions for EKS.

If you don't do that you may run into this issue:


<img width="1427" alt="Screen Shot 2023-03-12 at 1 25 47 PM" src="https://user-images.githubusercontent.com/25653204/224561640-3fd0d1e8-c2fa-4356-9944-7f7ad38106ca.png">

Go to IAM -> Your user -> Add permisssions -> Add inline policy -> Choose IAM service -> Under Access Level -> Read -> Choose GetInstanceProfile -> Review Policy


<img width="1258" alt="Screen Shot 2023-03-12 at 1 34 17 PM" src="https://user-images.githubusercontent.com/25653204/224562058-de8737d4-7211-40e0-851c-1bacebdef2b2.png">


Under Resources -> Select "All resources" -> Create the policy and then attach it to your user:

<img width="1339" alt="Screen Shot 2023-03-12 at 1 35 26 PM" src="https://user-images.githubusercontent.com/25653204/224562099-c85dfd38-16e5-4430-a32e-83cad8a13eff.png">


Then, go ahead and create the cluster and be sure to only create resources in `us-west-2`.


# Other notes on EKS

As you setup your application in EKS, you will also find these links helpful as well:

https://docs.aws.amazon.com/eks/latest/userguide/aws-load-balancer-controller.html

and 

https://docs.aws.amazon.com/eks/latest/userguide/aws-load-balancer-controller.html

With EKS, you will have to setup a load balancer service and in addition to that an ingress which may look something like this in your `ingress.yaml`:


```
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: g5-ingress
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
spec:
  rules:
    - http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: g5-todo-service
                port:
                  number: 80
```

And then of course apply it like so: 

```
kubectl apply -f ingress.yaml
```


# Presentation guidelines

Please read here: https://github.com/neerajk555/CloudFoundation/wiki/Presentation-Guidelines

# Overview Diagram

![Capstone2-Overview](https://github.com/varoonsahgal/cg-cloud-foundations/assets/25653204/e1425486-6456-40cc-8eab-cd05fd6d9569)



