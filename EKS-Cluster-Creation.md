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

10. For Node IAM role you will need to create a new role in IAM.  Navigate to IAM -> Roles -> Create role -> Choose EC2 (Under use cases) -> 

