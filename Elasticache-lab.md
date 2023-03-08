Spin up an EC2 instance - you can use the default VPC (no need to create one) and also just name it <yourname>-redis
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
Create a new Security Group for Redis.
Choose the VPC as the default VPC that shows up
Give the name as Redissg<YourNameHere>
In the Inbound Rules, 
Specify Port as 6379 and source as the Security Group ID of your Public EC2 Instance. 
Redis Cluster
In the left-hand navigation menu of Elasticache Dashboard, click Redis.
Click on the Create button. 
For Name, provide myRedis<Yourname>
Under Location, UNCheck Enable Multi-AZ.
For Node type, choose cache.t2.micro, under Cluster Settings
Number of replicas is 1. 
Select the Subnet Group you created in the previous step.
Hit Next
Under advanced settings, For the Security Group, select the security group created in the previous step. Uncheck the Default security group if there is one
Scroll down and hit next, and on the following page press the Create button. It will take 10-15 mins for cluster creation. 

Test Connectivity
NOTE: Once the cluster is in Available state, pick the primary endpoint of your Redis Cluster and replace it in the highlighted part below.

From the EC2 instance, execute following: 

```
pip3 install redis
```

```
$ python3
```

Then, type each of these commands one line at a time (hit return after each line):

```
>>> import redis
>>> client = redis.Redis.from_url('redis://your_redis_endpoint:6379')
>>> client.ping()

**True**
```


The connection is successful if you see **True** message. 
Once you see “True”, let’s modify the security group of the Redis cluster - remove the inbound rule.  Then, see if you can connect from the EC2 instance - you should not be able to .

DELETE the ElastiCache Cluster after this. Also, delete the subnetgroup.  
