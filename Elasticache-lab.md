Subnet Group
Under Search for services, type in and then click ElastiCache.
In the left-hand menu, click Subnet Groups.
Delete the Subnet Groups (if there are any). 
Click on the Create Subnet Group button. 
Give the name myRedisSubnetGroup. 
Give a description.
For VPC, choose MyProdVPC.
Select both the Private Subnets of your VPC in the section below. 
Click on the Create button. 
Security Group
Navigate to EC2 Dashboard > Security Groups. 
Create a new Security Group for your RDS.
Choose the VPC as your myProdVPC. 
Give the name as Redissg.
In the Inbound Rules, 
Specify Port as 6379 and source as the Security Group ID of your Public EC2 Instance. 
Redis Cluster
In the left-hand navigation menu of Elasticache Dashboard, click Redis.
Click on the Create button. 
For Name, provide myRedis.
For Node type, choose cache.t2.micro. 
Number of replicas is 1. 
Check Multi-AZ.
Select the Subnet Group you created in the previous step.
For the Security Group, select the security group created in the previous step. Uncheck the Default security group.
Scroll down and press the Create button. It will take 10-15 mins for cluster creation. 

Test Connectivity
NOTE: Once the cluster is in Available state, pick the primary endpoint of your Redis Cluster and replace it in the highlighted part below.

From the EC2 instance, execute following: 

pip3 install redis

$ python3

>>> import redis
>>> client = redis.Redis.from_url('redis://your_redis_endpoint:6379')
>>> client.ping()

**True**

The connection is successful if you see **True** message. 

DELETE the ElastiCache Cluster after this. Also, delete the subnetgroup.  
