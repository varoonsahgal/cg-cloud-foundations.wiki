Overview of the lab:

<img width="583" alt="Screen Shot 2023-01-09 at 2 36 15 AM" src="https://user-images.githubusercontent.com/25653204/211259615-7712e681-fa84-4198-90ff-a8a124c980a6.png">


Important parts of this lab are: 

* Creating the EKS cluster in the existing VPC. 
* Creation of Fargate Profiles.
* Creation of Service Account to interact with AWS services.
* Launching a pod in the correct Fargate profile. 
* Connecting to an AWS service from the pod. 

Here are the steps to take:

1. In this lab, you will create EKS Fargate Cluster & see a pod’s interaction with an AWS service (by using an IAM role). Later on you will deploy an application and expose it via Load Balancer as well.

2. Run this command to create a VPC in which we will deploy our EKS cluster - this will create a VPC with 2 public subnets and 2 private subnets.  Replace the stack name (`<your-group>`) with your group name:

```
aws cloudformation create-stack \
  --region us-west-2 \
  --stack-name <your-group>-eks-vpc-stack \
  --template-url https://s3.us-west-2.amazonaws.com/amazon-eks/cloudformation/2020-10-29/amazon-eks-vpc-private-subnets.yaml
```

This command uses a predefined template and it will take a couple of minutes to complete.

3. You should execute the following commands from an EC2 instance (Amazon Linux) launched in the public subnet of your VPC that you just created in the last step using CloudFormation.  

Go ahead and create an EC2 instance, and be sure to launch it in a public subnet in the same VPC that was just created in step 2. 

Once You can use the “EC2 Instance Connect” option to connect to your public EC2 instance.  The reason is that your EKS cluster should be completely private. Though you can create the cluster by executing the command from your Training VM, but you cannot interact with the cluster from your Training VM. Hence, we are using a Public EC2 instance in your VPC.

4. Connect to your Public Instance and execute “aws configure”
5. Run “aws sts get-caller-identity” and verify that you are using IAM user (use your AWS username for eg:participant-lab-01) 

```console
mkdir eks-lab

cd eks-lab/

wget https://usaa-aws-resources.s3.amazonaws.com/eks-lab/cluster-fargate-3.yaml

vi cluster-fargate-3.yaml
```

6. Using vi or nano, update the VPC id and Private Subnet IDs & their CIDRs (according to the VPC you have created in your account) in this file and then save it. Be careful about the AZs mentioned in the file. 

Also, update the cluster name to something unique to your group, and region to us-west-2

<!--
6. In a new tab, create a NAT Gateway in one of the Public Subnets. Assign Elastic IP to it as well. 
7. Update the Private Route Table to have a route for this NAT Gateway (for target 0.0.0.0/0). All the routes in the private Route Table should show as ACTIVE. You can update the older 0.0.0.0/0 route itself.
-->

Note step 7 has been removed...

8. Install kubectl  - [Installing kubectl - Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/install-kubectl.html)  (look for Linux tab)
9. Install eksctl - [The eksctl command line utility - Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/eksctl.html) (look for Linux tab)
10. Execute this command, keeping the cluster name :
```console
eksctl create cluster -f cluster-fargate-3.yaml
```
11. Open CloudFormation & EKS in new browser tabs to review the activities happening there.
12. Wait for the EKS cluster to be ready. Constantly review the progress in AWS Management Console. Check the Fargate profiles which get created as part of the EKS cluster.  2 Fargate Profiles should be created. (Refer: EKS Cluster > Configuration tab > Compute tab). It may take 20 to 30 minutes for the complete cluster creation. 
13. Once you get the success message for Create Cluster command, execute “kubectl run nginx --image=nginx” to create a pod. 
14. Check the running pods using “kubectl get pods --all-namespaces --output wide”
15. Wait for this newly created pod to come to Running state. Execute above command again to check the progress. Once done, check the available Nodes in the EKS Cluster (in EKS Dashboard). 
16. Execute “kubectl create namespace dev” to create a new namespace.
17. Execute “kubectl run nginx-dev --image=nginx --namespace dev” to create a new pod in the dev namespace 
18. Check the running pods using “kubectl get pods --all-namespaces --output wide”
19. Wait for this newly created pod to come to Running state. 
20. You can verify the running fargate nodes and their details by executing “kubectl describe nodes” 
21. A service account needs to be created in EKS so that it could help pods to interact with AWS services (via an IAM role). 
22. Execute: 
```console
eksctl utils associate-iam-oidc-provider --cluster fargate-cluster-3 --approve --region us-west-2

# make sure there are no additional spaces than what is mentioned here
eksctl create iamserviceaccount --namespace dev --name ddb-sa-2 --cluster fargate-cluster-3 --attach-policy-arn arn:aws:iam::aws:policy/AmazonDynamoDBFullAccess --approve --region us-west-2
```

23. Check the details of the service account. Execute: 
kubectl get sa ddb-sa-2 -o yaml --namespace dev
24. Execute following to create a new pod which uses the created service account: 
```console
wget https://usaa-aws-resources.s3.amazonaws.com/eks-lab/my-pod.yaml

#Open and review this yaml file. As this is part of dev namespace, it will be placed in fp-dev fargate profile.

kubectl apply -f my-pod.yaml 

kubectl get pods --all-namespaces --output wide
```

25. Verify the status of the pod using the above command. Once the pod is in running state, move ahead. 
26. Execute “kubectl exec -it my-pod --namespace dev -- bash” to login to a pod.
27. In a new browser tab, navigate to DynamoDB dashboard and create 2 tables (names & attributes don’t matter).

Following needs to be executed inside the pod.

Execute following: 
```console
apt-get update && apt-get install curl unzip less -y

curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"

unzip awscliv2.zip

./aws/install

aws sts get-caller-identity

# you should see the reference to the IAM role related to the created service account.

aws dynamodb list-tables --region us-east-1
```

You should see the names of DynamoDB tables (which you created in the previous steps). The pod is able to interact with AWS service using the IAM role. 

--------------------

You can now delete the EKS cluster. 
Execute “eksctl delete cluster --name fargate-cluster-3”


1. Delete the NAT Gateway.
1. Delete the RDS you had created.
1. Delete the ElastiCache cluster you had created.
1. Release all the Elastic IPs. (see VPC Dashboard > Elastic IP)

1. Delete the Public EC2 instance. Wait for 5 minutes. 

1. Delete the VPC which you had created at the start of training. 

1. Delete all the DynamoDB tables, S3 buckets, IAM roles, IAM users, IAM policies you have created. 

1. Delete any other resource you had created in the AWS account.