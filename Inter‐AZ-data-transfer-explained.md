**Inter-AZ data transfer** (\$0.01/GB) refers to **data sent between AWS Availability Zones (AZs)** within the same **AWS region**. Even though AZs are in the same region, **AWS treats them as physically isolated data centers**, and **data transferred across them is billable**.

---

### 💡 What Is an Availability Zone (AZ)?

* A region (e.g., `us-east-1`) has **multiple AZs** (e.g., `us-east-1a`, `us-east-1b`, etc.)
* Each AZ is an isolated data center with its own power and networking

---

### 📦 EC2 Inter-AZ Data Transfer Example

#### Scenario:

You're running a web application that uses:

* EC2 **web server** in **us-east-1a**
* EC2 **database server** in **us-east-1b**

The web server in `us-east-1a` sends 100 GB/month of query data to the database in `us-east-1b`.

#### Cost Breakdown:

* **Traffic from EC2 in one AZ to another AZ is billed** at **\$0.01/GB**
* 100 GB × \$0.01/GB = **\$1.00/month**

> ⚠️ This charge **only applies to the sending side** — the receiving side does not pay for the transfer.

---

### ✅ Ways Inter-AZ Transfer Happens

* EC2 in AZ-A sends data to EC2 in AZ-B
* An ALB (Application Load Balancer) in front of instances in multiple AZs
* EBS replication across AZs (e.g., for disaster recovery)
* RDS Multi-AZ failover replication

---

### 🔁 What’s **not** Inter-AZ?

* **Within same AZ**: EC2 to EC2 in `us-east-1a` → **Free**
* **Across regions**: EC2 in `us-east-1` to `us-west-1` → **More expensive**, not \$0.01/GB
* **To the Internet**: EC2 to public IPs → **Charged differently** (e.g., \$0.09/GB+)

---

### 💡 Optimization Tip

If your architecture does **a lot of cross-AZ communication**, consider co-locating dependent resources in the same AZ when high availability is not essential — or prepare for the cost.

---

