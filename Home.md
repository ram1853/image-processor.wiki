# Image Processor

Backend project that processes high-definition images into **medium** and **small** formats using an event-driven AWS architecture.

The system is deployed on **AWS EKS** and processes images asynchronously using **S3 → EventBridge → SQS → Worker Pods**.

---

# Architecture Overview

1. Client uploads image using script  
2. Script calls API endpoint  
3. API invokes Lambda (Python)  
4. Lambda generates S3 pre-signed upload URL  
5. Client uploads image to S3  
6. S3 sends event to EventBridge (default event bus)  
7. EventBridge forwards message to SQS  
8. EKS worker pods poll SQS  
9. Workers compress image into medium and small sizes  
10. Workers upload compressed images back to S3  

-- All resources are provisioned using Terraform except S3 Bucket (S3 Bucket is created manually with Event Bridge Notification turned on)

---

# S3 Pre-Signed URL Notes

## Permission Behavior

You **can generate a pre-signed URL even without `s3:PutObject` permission**, however:

- Upload will **fail with 403**
- Upload executes with **permissions of URL creator**
- Therefore **whoever generates the URL must have PutObject permission**
- In this project → Lambda generates URL

Concept:

> Pre-signed URL is just a signed request — permissions still come from the signer.

---

## Content-Type Requirement

`Content-Type` **must** be provided while uploading.

If missing, you may get misleading errors:

- Missing authentication token
- Signature mismatch
- 403 forbidden

Example:

```bash
curl -X PUT \
  -H "Content-Type: image/jpeg" \
  --upload-file image.jpg \
  "PRESIGNED_URL"
```

- The upload script takes care of all these.
---

# VPC CIDR Planning (Building Analogy)

This analogy helps understand CIDR and subnet allocation.

| AWS Concept | Analogy |
|------------|---------|
| VPC | Building |
| Subnet | Floor |
| IP Address | Room |

---

# Step 1 — Choose VPC CIDR

Example:

```
10.0.0.0/16
```

CIDR math:

```
2^(32-16) = 65,536 IPs
```

This means:

- First 2 octets fixed → `10.0`
- Last 2 octets can change

So building has **65,536 rooms total**.

---

# Step 2 — Subnet Allocation

We want **4 subnets**, leaving space for future expansion.

Choose `/24` subnet mask:

```
2^(32-24) = 256 IPs
```

AWS reserves 5 IPs per subnet:

```
256 - 5 = 251 usable IPs
```

251 IPs per subnet is a **good starting point** for scaling.

---

# Step 3 — Subnet Distribution

```
Subnet 1 → 10.0.0.0/24
Subnet 2 → 10.0.1.0/24
Subnet 3 → 10.0.2.0/24
Subnet 4 → 10.0.3.0/24
```

Each subnet = floor  
Each IP = room  

---

# Octet Change Confusion Explained

Many people get confused:

> Why is the **3rd octet changing** when subnet mask is `/24`?

Explanation:

Subnet mask `/24` means:

- First 3 octets fixed **within subnet**
- Last octet changes for IP allocation

Example:

```
10.0.2.0/24
```

Inside this subnet:

```
10.0.2.0
10.0.2.1
10.0.2.2
...
10.0.2.255
```

Only **last octet changes**

---

But when defining **multiple subnets**, we move to next block:

```
10.0.0.0/24
10.0.1.0/24
10.0.2.0/24
10.0.3.0/24
```

This is happening because:

- VPC mask is `/16`
- So **last 2 octets can change**
- We use 3rd octet to move between subnets
- We use 4th octet for IPs within subnet

So:

- Building = VPC (/16)
- Floor = subnet (/24)
- Room = IP (last octet)

Visualization:

```
Building (10.0.0.0/16)
 ├── Floor 0 → 10.0.0.0/24
 ├── Floor 1 → 10.0.1.0/24
 ├── Floor 2 → 10.0.2.0/24
 └── Floor 3 → 10.0.3.0/24
```

---

# Networking Strategy

- 1 Public Subnet
- 2 Private Subnets
- Internet Gateway
- NAT Gateway
- Worker nodes only in private subnets
- App not internet facing

---

# Why NAT Gateway is Required

Private subnet resources still need outbound internet access:

- Pull images from ECR
- Access S3
- Access SQS
- Access STS
- Access AWS APIs

Without NAT:

Nodes cannot start.

---

# Traffic Flow

```
EKS Worker Node (Private Subnet)
        │
        ▼
Route Table → NAT Gateway (Public Subnet)
        │
        ▼
Internet Gateway
        │
        ▼
AWS Services (ECR, S3, SQS, STS)
```

---

# Route Tables

Public subnet:

```
0.0.0.0/0 → Internet Gateway
```

Private subnet:

```
0.0.0.0/0 → NAT Gateway
```

---

# EKS Addons

Install during cluster creation:

- VPC CNI
- kube-proxy
- CoreDNS
- Pod Identity Agent

Choose:

- Latest version
- Override conflicts

---

# CoreDNS Degraded Issue

Observed behavior:

1. Create cluster
2. CoreDNS shows "Degraded"
3. No worker nodes yet

After creating node group:

- Nodes show `NotReady`
- CNI not initialized

Fix:

1. Delete existing CoreDNS addon
2. Recreate CoreDNS addon
3. CoreDNS becomes active
4. Nodes become Ready

- While using terraform scripts, the above fix is not needed - terraform automatically takes care of this. Above is just a heads up if done manually via the console.

---

# AWS Architecture Gotchas

## EC2 Architecture

`t3.medium` uses:

```
linux/amd64
```

Docker image should support:

- amd64
- arm64

Build multi-arch image.

---

# S3 EventBridge Notes

- S3 sends events only to **default event bus**
- Create EventBridge rule in default bus
- Attach resource policy on SQS

---

# ECS vs EKS IAM

ECS:

- Task Role

EKS:

- IRSA
- Pod Identity Agent

ServiceAccount acts as **bridge between IAM and Kubernetes**

---

# Pod Identity Agent (Recommended)

Simpler than IRSA.

Steps:

1. Create IAM role with trust:

```
pods.eks.amazonaws.com
```

2. Create Kubernetes ServiceAccount

3. Link ServiceAccount in deployment

4. Create association:

```
aws eks create-pod-identity-association \
  --cluster-name image-processor-cluster \
  --namespace default \
  --service-account image-processor-sa \
  --role-arn <ROLE ARN>
```

Pods now inherit IAM permissions.

- Instead of above command, we can use terraform resource as well.

---

# Multiple Permission Sets

For different pod permissions:

- Create new IAM role
- Create new ServiceAccount
- Create new association
- Use in deployment

---

# Pod Identity vs IRSA

Pod Identity:

- No OIDC required
- Simpler
- Recommended

IRSA:

- Requires OIDC
- More complex

---

<img width="4701" height="1120" alt="event_driven_image_processing" src="https://github.com/user-attachments/assets/b5fc308a-ca5e-4522-92e4-7d942b6d2616" />

- The above architecture diagram is created using Kiro-CLI (Reference - https://aws.amazon.com/blogs/machine-learning/build-aws-architecture-diagrams-using-amazon-q-cli-and-mcp/)

# TODO

- Explore KEDA autoscaling