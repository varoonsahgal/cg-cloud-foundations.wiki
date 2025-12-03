
---

# **CAPSTONE PRESENTATION GUIDELINES**

### **For 4–5 person teams • 8–10 minutes • Leadership audience**
Note that you do NOT have to follow these guidelines to the letter, rather let them serve as a framework.

Your goal is not to prove you typed Terraform correctly.
Your goal is to tell the story of **how you designed, built, automated, and deployed a cloud-native application**, and show that you understand **the architecture, the decisions, and the challenges.**

Think “architecture review,” not “tutorial.”

---

# **🔸 1. Slide 1 — Title + One-Sentence Outcome (0:00–0:45)**

Keep it brutally simple.

**Example:**
*“We built a serverless data API (API Gateway → Lambda → S3), containerized a React app, deployed it to ECS using Terraform, automated the deployment with CodePipeline/CodeBuild, and extended the pipeline to deploy the same container to EKS.”*

This sets the scene immediately.

**Include:**

* Team name
* Team members
* One-sentence “what we accomplished”

**Do NOT include:**

* Bulky instructions
* Dockerfile screenshots
* Terraform code walls

---

# **🔸 2. Slide 2 — Architecture Diagram (0:45–2:00)**

This is the anchor of the entire story.
Leadership should understand your design just by looking at this slide.

Use the overview diagram you were provided or redraw your own.

It must show:

1. **React App**
2. **Dockerfile → Docker Image → ECR**
3. **API Gateway → Lambda → S3** (for initial todos)
4. **CodePipeline / CodeBuild** (CI/CD)
5. **ECS Fargate Service**
6. **ALB in front of ECS**
7. **EKS Cluster** (optional: mark as Phase 2 / stretch goal)
8. **Terraform as the Glue**

**Narration recommendation:**

> “This is our end-to-end architecture. We built every component except the React app itself.”

That immediately frames breadth.

---

# **🔸 3. Slide 3 — Roles & Ownership (2:00–3:00)**

Leadership wants to see collaboration.

Each team member briefly says:

* *“I owned API Gateway + Lambda.”*
* *“I owned the Dockerfile + ECR image pipeline.”*
* *“I owned ECS + ALB + service config.”*
* *“I owned EKS deployment + ingress.”*
* *“I owned Terraform IaC + remote state + secrets management.”*

Everyone gets a moment.
Keep it crisp.

---

# **🔸 4. Slide 4 — Serverless Stack (3:00–4:00)**

Explain *conceptually* how you built the serverless API.

Include:

* Why API Gateway
* Why Lambda
* Why S3 is the source of truth
* The debugging moment (the deliberate error in the guide)

Leadership loves “learning moments.”

**Example to say:**

> “API Gateway was our external endpoint, Lambda handled logic, S3 stored the initial todo data.
> We hit the intentional error in the guide and fixed it by correcting the IAM permissions / handler path / timeout / payload format (whatever you hit).”

**Show:**
A small diagram: Browser → API Gateway → Lambda → S3

---

# **🔸 5. Slide 5 — Containerization & Dockerfile (4:00–5:00)**

Focus on *decisions*, not step-by-step commands.

Talk about:

* Why Node Alpine as a base image
* How you handled local vs production mode
* How you ensured the app listens correctly
* Any pull-rate workarounds (public ECR node images)
* Image size considerations
* CORS handling after the integration with API Gateway

**Do NOT show:**
20 lines of Dockerfile.

**Do show:**
A tiny Dockerfile snippet (3–4 lines max) with the key idea.

---

# **🔸 6. Slide 6 — CI/CD Pipeline (5:00–6:00)**

Focus on the automation story.

Explain:

* GitHub commit triggers CodePipeline
* CodeBuild builds the Docker image
* Image pushed to ECR
* CodeBuild optionally runs Terraform
* Deployment flows into ECS and EKS

**Leadership-friendly narrative:**

> “After our first manual deployment, everything else became fully automated.”

**Optionally show:**
Diagram of CI/CD flow: GitHub → CodePipeline → CodeBuild → ECR + Terraform → ECS/EKS

---

# **🔸 7. Slide 7 — ECS Deployment (6:00–6:45)**

What leadership cares about:

* Why Fargate (no EC2 mgmt)
* Service vs Task Definition
* ALB integration
* Health checks fixing
* Security groups (ALB → ECS only)
* How Terraform tied everything together

**Say something like:**

> “The hardest part was getting tasks healthy behind the ALB. Once SG configurations and container port mappings were correct, ECS ran smoothly.”

---

# **🔸 8. Slide 8 — EKS Deployment (6:45–7:30)**

If your team finished EKS:

Cover:

* Why Kubernetes is different
* Why you needed Ingress + ALB controller
* IAM permission issue (GetInstanceProfile)
* Applying manifests
* Same container image used

If you didn't finish EKS:

> “We completed X% of the setup and can describe what remains.”

---

# **🔸 9. Slide 9 — Terraform Infrastructure (7:30–8:30)**

Focus on the **IaC value**, not file size.

Talk about:

* Remote state (S3 + DynamoDB recommended)
* Secret management
* Reusable modules
* How Terraform controls all AWS resources end-to-end
* How you prevented team members from overwriting state

Leadership loves:

> “We avoided committing credentials by using TF variables and secret managers.”

---

# **🔸 10. Slide 10 — Demo (Optional, 30–60 seconds)**

A quick, clean demo:

* Load the ECS URL (ALB URL)
* App loads todos from Lambda/API Gateway
* Commit to GitHub → CodePipeline starts (even just show the console)

Keep it tight.
No scrolling logs.

---

# **🔸 11. Slide 11 — Key Challenges & How We Solved Them (8:30–9:30)**

Pick 2–3.
Leadership cares about your problem-solving ability.

Examples:

* Terraform dependency ordering
* CORS failures
* Lambda handler path issues
* ECS unhealthy tasks
* IAM permission for EKS creation
* CodeBuild buildspec bugs
* Docker layer caching inefficiencies
* Pipeline failing due to missing policies
* Secret mgmt with Terraform

**Frame them like:**

> “We hit this issue → we diagnosed it → we fixed it.”

---

# **🔸 12. Slide 12 — What We’d Improve With More Time (9:30–10:00)**

Leadership wants to see vision.

Examples:

* Add Observability: CloudWatch dashboards
* Introduce Git branching strategy
* Add automated linting/testing
* Use Terraform modules
* Use private subnets + NAT
* Migrate to IaC-first pipeline fully (apply all infra from CodeBuild)
* Better secrets mgmt with AWS Secrets Manager
* Setup autoscaling for ECS or EKS
* Build our own CodeBuild image for Terraform + Node + kubectl (challenge)

End cleanly:

> “This is how we would evolve this into a production-ready architecture.”

---

# **🎤 Delivery Tips**

* Each member speaks once (no “ghost members”)
* No slide should contain more than **12 words**
* Diagrams > text
* Timekeeper is essential
* Treat leadership like executives:

  * talk architecture
  * talk decisions
  * talk challenges
  * talk value

If it sounds like reading a tutorial → wrong direction.
If it sounds like explaining an engineering design → right direction.
