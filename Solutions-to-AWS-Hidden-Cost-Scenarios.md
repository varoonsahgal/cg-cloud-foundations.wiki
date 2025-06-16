# 🛠️ Solutions to AWS Hidden Cost Scenarios

---

### 🔹 Service: Amazon S3

**Scenario:**  
An app stores log files with thousands of PUTs per day and transitions them to Glacier, incurring high request and transition fees.

Note: an "S3 PUT" refers to the PUT Object operation, which is used to upload a new object or replace an existing one in an S3 bucket. Essentially, it's the fundamental method for adding data to your S3 storage

Also note: you would only transition objects to colder (cheaper) storage classes like S3 Glacier or S3 Glacier Deep Archive if they are rarely or never accessed, but still need to be retained for compliance, legal, or archival reasons.

**💡 Solution:**  
- **Batch uploads** into larger files to reduce PUT request volume.  The maximum size of a single PUT request is 5 GB...
- **Use S3 Intelligent-Tiering**, which automates storage class transitions without lifecycle transition fees.
- **Monitor and optimize object lifecycle rules** to avoid unnecessary transitions.

---

### 🔹 Service: Amazon EC2

**Scenario:**  
User forgets to delete EBS volumes and Elastic IPs after terminating EC2 instances.

**💡 Solution:**  
- **Use AWS Instance Termination Protection** with automation (e.g., Lambda or EventBridge) to delete associated volumes.
- **Set up EBS Snapshots + Lifecycle policies** to prune unused volumes.
- Use **AWS Trusted Advisor** or **Cost Explorer** to identify idle volumes and unused Elastic IPs.

Trusted Advisor: https://aws.amazon.com/premiumsupport/technology/trusted-advisor/

Also read here: https://github.com/varoonsahgal/cg-cloud-foundations/wiki/EC2-egress-charges

---

### 🔹 Service: Amazon RDS

**Scenario:**  
RDS incurs unexpected charges due to I/O and backup storage.

**💡 Solution:**  
- Choose **storage types with included IOPS** (e.g., gp3 with provisioned IOPS).
- **Monitor usage with Enhanced Monitoring** or Performance Insights.
- **Set shorter backup retention periods** and regularly delete old manual snapshots.

---

### 🔹 Service: AWS Lambda

**Scenario:**  
CloudWatch Logs from Lambda functions become more expensive than the function itself.

**💡 Solution:**  
- **Throttle logging** (e.g., only log errors or sample logs).
- **Use `LOG_LEVEL` environment variables** to control verbosity across environments.
- Set **log retention policies** to automatically delete older logs.

---

### 🔹 Service: Amazon CloudWatch

**Scenario:**  
Custom metrics and logs retained long-term create high costs.

**💡 Solution:**  
- Use **default metrics** where possible instead of custom ones.
- **Aggregate metrics** at the source before sending to CloudWatch.
- **Configure log retention policies** (e.g., 7 days instead of “never expire”).

---

### 🔹 Service: Amazon VPC (Networking)

**Scenario:**  
NAT Gateway incurs high costs due to heavy outbound traffic and inter-AZ transfers.

**💡 Solution:**  
- Use **VPC Endpoints** for S3 and DynamoDB to bypass NAT Gateway.
- For high-throughput needs, consider **NAT Instances** as a cheaper alternative (with trade-offs).
- Co-locate dependent services **within the same AZ** to avoid inter-AZ charges.

---

### 🔹 Service: AWS Glue

**Scenario:**  
Frequent crawlers and idle development endpoints cause cost creep.

**💡 Solution:**  
- Schedule crawlers to run **less frequently** or trigger them only on new data arrival (event-driven).
- Use **partition indexing** in S3 to reduce crawler scope.
- **Shut down development endpoints automatically** with scripts or tags + lifecycle policies.

---
