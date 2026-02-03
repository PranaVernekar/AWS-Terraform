
# AWS EC2 Provisioning — Manual vs Automatic (Terraform)

## 📌 AWS

### What is AWS

AWS (Amazon Web Services) is a cloud computing platform provided by Amazon. It allows individuals and businesses to rent computing resources like servers, storage, and databases over the internet instead of buying physical hardware.

---

## 🌍 AWS Core Concepts

### AWS Region

A geographical location where AWS has data centers.
Example: `us-east-1`, `ap-south-1`.

### Availability Zone (AZ)

An isolated data center within a region.
Multiple AZs provide high availability and fault tolerance.

### EC2 (Elastic Compute Cloud)

A service that provides scalable virtual servers in the cloud.
Used to host applications and services.

### AMI (Amazon Machine Image)

A template containing OS and preinstalled software.
Used to launch EC2 instances.

### Instance Type

Defines CPU, RAM, and network capacity.
Example: `t2.micro` (free tier eligible).

### Key Pair

Used for secure SSH login into EC2.
User downloads and stores the private key.

### Security Group

Acts as a virtual firewall.
Controls inbound and outbound traffic rules.

### VPC (Virtual Private Cloud)

A logically isolated virtual network in AWS.
All EC2 instances run inside a VPC.

### IAM (Identity and Access Management)

Controls user access and permissions in AWS using policies.

---

# 🖥️ Manual Provisioning — EC2 Using AWS Console

## Steps Followed (Manual Method)

1. Login to **AWS Management Console**
2. Go to **EC2 Dashboard**
3. Click **Launch Instance**
4. Select **Amazon Linux / Ubuntu AMI**
5. Choose instance type → `t2.micro`
6. Create or select **Key Pair**
7. Configure **Security Group**

   * Allow SSH (Port 22)
   * Allow HTTP (Port 80) if needed
8. Click **Launch Instance**
9. Wait for status → **Running**
10. Connect using SSH

### SSH Command Example

```bash
ssh -i mykey.pem ec2-user@<public-ip>
```

---

## ✅ Manual Provisioning — Characteristics

* Click-based setup
* Slower for repeated environments
* Error-prone
* Hard to reproduce
* Good for beginners and learning

---

# ⚙️ Automatic Provisioning — Terraform (IaC)

## What is Terraform

Terraform is an **Infrastructure as Code (IaC)** tool used to create and manage cloud resources using configuration files instead of manual clicks.

You write code → Terraform builds infrastructure.

---

## 🧱 Terraform Key Components

### Provider

Plugin that connects Terraform to AWS.

### Resource

Defines what to create (EC2, S3, VPC, etc.)

### State

Tracks existing infrastructure.

### Plan

Preview of changes before creation.

### Apply

Executes the creation/update.

---

# 📁 Terraform Project Structure

```
terraform-ec2/
 ├── main.tf
 ├── variables.tf   (optional)
 ├── outputs.tf     (optional)
```

---

# 📝 Example Terraform — EC2 Provisioning

## main.tf

```hcl
provider "aws" {
  region = "ap-south-1"
}

resource "aws_instance" "example" {
  ami           = "ami-0f58b397bc5c1f2e8"
  instance_type = "t2.micro"

  tags = {
    Name = "Terraform-EC2"
  }
}
```

---

## 🔍 Code Explanation

```
resource → Terraform will manage this resource
aws_instance → EC2 instance type in AWS
example → Local Terraform name
ami → OS image ID
instance_type → Size of instance
tags → Name label in AWS console
```

---

# ▶️ Terraform Commands Used

## Initialize Terraform

```bash
terraform init
```

Downloads AWS provider plugins.

---

## Preview Changes

```bash
terraform plan
```

Shows what Terraform will create.

---

## Create Infrastructure

```bash
terraform apply
```

Creates EC2 automatically.

Type `yes` to confirm.

---

## Destroy Infrastructure

```bash
terraform destroy
```

Deletes all created resources.

---
