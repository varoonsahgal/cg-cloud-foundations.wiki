create a new cluster - don't enable any secrets:


<img width="1087" alt="Screen Shot 2023-05-02 at 10 14 05 PM" src="https://user-images.githubusercontent.com/25653204/235836976-c99689c9-cb90-49fd-a7a1-b08118338000.png">

Step 2 - Specify Networking -  Go with the default VPC and leave all the default subnets selected:


<img width="1086" alt="Screen Shot 2023-05-02 at 10 16 21 PM" src="https://user-images.githubusercontent.com/25653204/235837194-ed263a9a-878e-420f-bbde-f2709ea3474a.png">

For cluster endpoint access - go with the default of "public" and then hit Next:

<img width="860" alt="Screen Shot 2023-05-02 at 10 20 09 PM" src="https://user-images.githubusercontent.com/25653204/235837606-f1007e20-6c08-4fe1-b368-d7150305ae86.png">


When you create a new cluster, Amazon EKS creates an endpoint for the managed Kubernetes API server that you use to communicate with your cluster (using Kubernetes management tools such as kubectl). 

By default, this API server endpoint is public to the internet, and access to the API server is secured using a combination of AWS Identity and Access Management (IAM) and native Kubernetes [Role Based Access Control](https://kubernetes.io/docs/admin/authorization/rbac/) (RBAC).

Step 3 - Logging: let's turn on logging for the first 3 options you see here:

<img width="1126" alt="Screen Shot 2023-05-02 at 10 24 49 PM" src="https://user-images.githubusercontent.com/25653204/235838103-f4a43684-c3dd-449f-b577-d34365b1f9ff.png">






