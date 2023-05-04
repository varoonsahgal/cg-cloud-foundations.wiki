# Creating a cluster in EKS
Here are steps on creating a cluster in EKS.

Step 1 - create a new cluster - don't enable any secrets:


<img width="1087" alt="Screen Shot 2023-05-02 at 10 14 05 PM" src="https://user-images.githubusercontent.com/25653204/235836976-c99689c9-cb90-49fd-a7a1-b08118338000.png">

Step 2 - Specify Networking -  Go with the default VPC and just select 3 of the subnets shown (you can disable any others):


<img width="1086" alt="Screen Shot 2023-05-02 at 10 16 21 PM" src="https://user-images.githubusercontent.com/25653204/235837194-ed263a9a-878e-420f-bbde-f2709ea3474a.png">

You can proceed with no security groups, because Amazon EKS creates a security group that enables communication between your cluster and your VPC. Amazon EKS associates this security group, and any that you choose, to the network interfaces that it creates. For more information about the cluster security group that Amazon EKS creates, see [Amazon EKS security group requirements and considerations](https://docs.aws.amazon.com/eks/latest/userguide/sec-group-reqs.html). You can modify the rules in the cluster security group that Amazon EKS creates. If you choose to add your own security groups, you can't change the ones that you choose after cluster creation.

<img width="1093" alt="Screen Shot 2023-05-02 at 10 58 21 PM" src="https://user-images.githubusercontent.com/25653204/235841792-1e6d371f-c827-42c8-9c6e-4af1d3c4f829.png">

For cluster endpoint access - go with the default of "public" and then hit Next:

<img width="860" alt="Screen Shot 2023-05-02 at 10 20 09 PM" src="https://user-images.githubusercontent.com/25653204/235837606-f1007e20-6c08-4fe1-b368-d7150305ae86.png">


When you create a new cluster, Amazon EKS creates an endpoint for the managed Kubernetes API server that you use to communicate with your cluster (using Kubernetes management tools such as kubectl). 

By default, this API server endpoint is public to the internet, and access to the API server is secured using a combination of AWS Identity and Access Management (IAM) and native Kubernetes [Role Based Access Control](https://kubernetes.io/docs/admin/authorization/rbac/) (RBAC).

Step 3 - Logging: let's turn on logging for the first 3 options you see here:

<img width="1126" alt="Screen Shot 2023-05-02 at 10 24 49 PM" src="https://user-images.githubusercontent.com/25653204/235838103-f4a43684-c3dd-449f-b577-d34365b1f9ff.png">

Step 4 - select Add ons - go with the defaults here and hit next (we do not need Amazon GuardDuty EKS Runtime Monitoring):

<img width="1134" alt="Screen Shot 2023-05-02 at 10 56 54 PM" src="https://user-images.githubusercontent.com/25653204/235841610-f57ec5e8-8b55-4345-9d9c-4caeb492dddc.png">

Step 5 - go with the defaults here as well:


<img width="1139" alt="Screen Shot 2023-05-02 at 10 59 59 PM" src="https://user-images.githubusercontent.com/25653204/235841984-86a94de2-92ff-4027-8812-83f490bfc99f.png">

Step 6 - inside you virtual machine run this command to enable kubectl to communicate with your cluster by adding a new context to the kubectl config file:

```
aws eks update-kubeconfig --region us-west-2 --name <your-cluster-name>
```

Step 7- Confirm communication with your cluster by running the following command:

```aws
kubectl get svc
```

The example output is as follows:

<img width="904" alt="Screen Shot 2023-05-02 at 11 13 30 PM" src="https://user-images.githubusercontent.com/25653204/235843547-30c3657c-1ce6-48b7-97b3-c34c6e21f77a.png">


