## IAM permissions

Navigate to the IAM service and grant your user these permissions:


<img width="1086" alt="Screen Shot 2023-03-08 at 9 46 12 AM" src="https://user-images.githubusercontent.com/25653204/223754524-80fa7b31-8d5d-4c05-ada7-5b6d71b28d3d.png">



## EC2 Instance
Now launch an EC2 instance - you can use the default VPC (no need to create one) and also just name it <yourname>-redis-ec2

We will use this EC2 instance to connect to Redis.


## Subnet Group
1. Under Search for services, type in and then click ElastiCache.
1. In the left-hand menu, click Subnet Groups.
1. Click on the Create Subnet Group button. 
1. Give the name myRedisSubnetGroup<Your Name>. 
1. Give a description.
1. For VPC, choose the default VPC that ends in "b75" - you can leave all the subnets that show up
<img width="835" alt="Screen Shot 2023-03-08 at 10 27 58 AM" src="https://user-images.githubusercontent.com/25653204/223755326-9eba6351-1699-4243-b8c8-ac5c7786f452.png">

7. Click on the Create button. 


## Security Group
1. Navigate to EC2 Dashboard > Security Groups. 
1. Create a new Security Group for Redis.
1. Choose the VPC as the default VPC that shows up
1. Give the name as Redissg-YourNameHere
1. In the Inbound Rules, Specify Port as 6379 and source as the Security Group ID of your Public EC2 Instance. 

## Create a Redis Cluster
1. In the left-hand navigation menu of Elasticache Dashboard, click Redis.
1. Click on the Create button. 
1. For Name, provide myRedis-Yourname
1. Under Location, UNCheck Enable Multi-AZ.
1. For Node type, choose cache.t2.micro, under Cluster Settings
1. Number of replicas is 1. 
1. Select the Subnet Group you created in the previous step.
1. Hit Next
1. Under advanced settings, For the Security Group, select the security group created in the previous step. Uncheck the Default security group if there is one
1. Scroll down and hit next, and on the following page press the Create button. It will take 10-15 mins for cluster creation. 

## Test Connectivity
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
