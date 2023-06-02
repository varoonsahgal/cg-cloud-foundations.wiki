1. Navigate to EKS in the AWS Console.
2. For cluster name, put in something unique - like your group's room number.
3. Go with the default K8s version
4. For cluster service role, you can create a role of your own -> navigate to IAM -> create a Role -> choose EKS Cluster (not "EKS" but "EKS - Cluster" ) -> the "AmazonEKSClusterPolicy" should be the default policy -> then give the Role a name like `yourgroup-eks-role` and leave all the defaults alone.
5. Refresh the option for Cluster service role and be sure to select the role that you created in step 4.
6. Then choose next and for VPC go with the default options for all other networking options.  Choose next
7.  Go with all defaults for all of the other options until you hit the Create button to create the cluster.
8. Creating the cluster will take 5-10 minutes.
9.  Under the Compute tab, you will see a section called Node Groups you want to click on "Add Node Group".  Give the group a name - like `group#-nodes`.

Aside: 
A node group is basically a group of ec2 instance(s) where your kubernetes pods will run.  If you were to choose Fargate, that would be serverless and we would not have actual ec2 instances that we can access since those are managed by AWS behind the scenes/inaccessible to us (hence "serverless")

10. For Node IAM role you will need to create a new role in IAM.  Because a node is basically an EC2 instance, we will create a role for EC2 (not EKS as you might think).

Navigate to IAM -> Roles -> Create role -> Choose EC2 (Under use cases) -> for policies, choose `AmazonEKSWorkerNodePolicy`, `AmazonEKS_CNI_Policy`, and `AmazonEC2ContainerRegistryReadOnly` as well (so that our pods can have permissions to pull images from ECR).

Give the role a name: `group#-eks-node-group-role`, and create the role.

11. Finally, select the Node IAM Role that you just created in the dropdown.  Then go with all the defaults on that page including labels/taints, etc.

12. On the next page under Node group scaling config, set the min max and desired size each to "1".  Then choose next.

13. For networking, go with all the defaults.  Then, hit create to create the node group.  That could take a few minutes to get it up and running.

14.  Next we want to setup your kubeconfig locally in your virtual machine - follow the steps here: https://docs.aws.amazon.com/eks/latest/userguide/create-kubeconfig.html

Run `aws sts get-caller-identity` 

You will then want to run `aws eks update-kubeconfig --region us-west-2 --name my-cluster` - replace my-cluster with the name of your cluster




