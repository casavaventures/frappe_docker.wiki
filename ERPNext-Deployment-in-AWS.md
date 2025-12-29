# ERPNext Ventures - Complete Deployment Guide

This guide provides step-by-step instructions for deploying ERPNext using Docker Compose on AWS EC2.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [AWS EC2 Setup](#aws-ec2-setup)
3. [IAM Role Setup for ECR Access](#iam-role-setup-for-ecr-access)
4. [Docker Installation](#docker-installation)
5. [Deploy ERPNext](#deploy-erpnext)
6. [Create AMI](#create-ami)
7. [Launch from AMI](#launch-from-ami)
8. [Monitoring & Maintenance](#monitoring--maintenance)
9. [Backup & Restore](#backup--restore)
10. [Troubleshooting](#troubleshooting)

---

## Prerequisites

### Required
- AWS Account with ECR access
- AWS Account ID: `587082268194`
- ECR Repository: `erp-ventures`
- ECR Image: `587082268194.dkr.ecr.ap-south-1.amazonaws.com/erp-ventures:latest`
- Region: `ap-south-1` (Mumbai)
- SSH Key Pair for EC2 access
- Docker Compose file: `docker-compose.yml`
- IAM Role: `ec2-ecr-pull-role` (for ECR access)

### Recommended Knowledge
- Basic Linux commands
- Docker basics
- AWS EC2 fundamentals

---

## AWS EC2 Setup

### Option 1: AWS Console

#### Step 1: Launch EC2 Instance

1. **Login to AWS Console**
   - Navigate to: https://ap-south-1.console.aws.amazon.com/ec2

2. **Launch Instance**
   - Click: **"Launch Instance"**

3. **Instance Configuration:**

| Setting | Value |
|---------|-------|
| **Name** | `erpnext-ventures-production` |
| **AMI** | Ubuntu Server 22.04 LTS (HVM), SSD Volume Type |
| **Architecture** | 64-bit (x86) |
| **Instance Type** | `t2.medium` (2 vCPU, 4 GB RAM) |
| **Key Pair** | Select existing or create new |
| **VPC** | Default or custom VPC |
| **Subnet** | Select subnet in ap-south-1a/1b/1c |
| **Auto-assign Public IP** | Enable |
| **Storage** | 30 GB gp3 (minimum) - 50 GB recommended |

4. **Advanced Details**
   - **IAM instance profile**: Select `ec2-ecr-pull-role` ← **IMPORTANT!**

5. **Security Group Configuration:**

| Type | Protocol | Port | Source | Description |
|------|----------|------|--------|-------------|
| SSH | TCP | 22 | Your IP or 0.0.0.0/0 | SSH access |
| Custom TCP | TCP | 8080 | 0.0.0.0/0 | ERPNext frontend |
| Custom TCP | TCP | 80 | 0.0.0.0/0 | HTTP (for Nginx) |
| Custom TCP | TCP | 443 | 0.0.0.0/0 | HTTPS (optional) |

6. **Launch Instance**

7. **Note the Public IP Address**

---

## IAM Role Setup for ECR Access

### Why Use IAM Role?

✅ **No credentials to manage** - No aws configure needed  
✅ **Automatic rotation** - Credentials auto-refresh every 12 hours  
✅ **More secure** - No long-term credentials stored on EC2  
✅ **Audit trail** - All actions logged in CloudTrail  
✅ **Easy scaling** - Works automatically on new instances from AMI  
✅ **No .env files** - No secrets in code repositories  

### Your IAM Role

- **Role Name**: `ec2-ecr-pull-role`
- **Console Link**: https://console.aws.amazon.com/iam/home#/roles/details/ec2-ecr-pull-role

### Step 1: Verify IAM Role Permissions

The role should have `AmazonEC2ContainerRegistryReadOnly` policy or custom policy with minimum permissions:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "ecr:GetAuthorizationToken",
                "ecr:BatchCheckLayerAvailability",
                "ecr:GetDownloadUrlForLayer",
                "ecr:BatchGetImage"
            ],
            "Resource": "*"
        }
    ]
}
```

**Verify via Console:**
1. Go to: IAM → Roles → `ec2-ecr-pull-role`
2. Click on **Permissions** tab
3. Confirm `AmazonEC2ContainerRegistryReadOnly` is attached

**Verify via CLI:**
```bash
aws iam list-attached-role-policies --role-name ec2-ecr-pull-role --region ap-south-1
```

### Step 2: Create Instance Profile (If Not Exists)

An instance profile is needed to attach IAM role to EC2.

**Check if exists:**
```bash
aws iam get-instance-profile --instance-profile-name ec2-ecr-pull-profile --region ap-south-1
```

**Create if doesn't exist:**
```bash
# Create instance profile
aws iam create-instance-profile \
  --instance-profile-name ec2-ecr-pull-profile \
  --region ap-south-1

# Add role to instance profile
aws iam add-role-to-instance-profile \
  --instance-profile-name ec2-ecr-pull-profile \
  --role-name ec2-ecr-pull-role \
  --region ap-south-1
```

### Step 3: Attach IAM Role to EC2 Instance

#### For Existing Instance (Already Running)

**Via AWS Console:**

1. Go to: EC2 → Instances
2. Select your EC2 instance
3. Click: **Actions** → **Security** → **Modify IAM role**
4. IAM role: Select `ec2-ecr-pull-role`
5. Click: **Update IAM role**
6. ✅ Verify: Instance details should show IAM role attached

**Via AWS CLI:**

```bash
# Get your instance ID
INSTANCE_ID="i-xxxxxxxxxxxxxxxxx"  # Replace with your instance ID

# Associate IAM role
aws ec2 associate-iam-instance-profile \
  --instance-id $INSTANCE_ID \
  --iam-instance-profile Name=ec2-ecr-pull-profile \
  --region ap-south-1

# Verify
aws ec2 describe-instances \
  --instance-ids $INSTANCE_ID \
  --query 'Reservations[0].Instances[0].IamInstanceProfile' \
  --region ap-south-1
```

#### For New Instance (When Launching)

**Via AWS Console:**

1. During EC2 launch
2. Scroll to **Advanced details** section
3. **IAM instance profile**: Select `ec2-ecr-pull-role`
4. Continue with launch

**Via AWS CLI:**

```bash
aws ec2 run-instances \
  --image-id ami-0ad21ae1d0696ad58 \
  --instance-type t2.medium \
  --key-name your-key-name \
  --security-group-ids sg-xxxxx \
  --iam-instance-profile Name=ec2-ecr-pull-profile \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=erpnext-production}]' \
  --region ap-south-1
```

### Step 4: Verify IAM Role on EC2

**SSH into EC2:**
```bash
ssh -i your-key.pem ubuntu@YOUR_EC2_IP
```

**Check IAM role is attached:**
```bash
# Check instance metadata
curl http://169.254.169.254/latest/meta-data/iam/security-credentials/

# Should return: ec2-ecr-pull-role
```

**Verify AWS CLI works WITHOUT aws configure:**
```bash
aws sts get-caller-identity

# Expected output (without running aws configure):
# {
#     "UserId": "AROAXXXXXXXXXXXXXXXXX:i-xxxxxxxxxxxxxxxxx",
#     "Account": "587082268194",
#     "Arn": "arn:aws:sts::587082268194:assumed-role/ec2-ecr-pull-role/i-xxxxxxxxxxxxxxxxx"
# }
```

**✅ If you see account ID 587082268194, IAM role is working correctly!**

**❌ If you get "Unable to locate credentials":**
- IAM role not attached to instance
- Instance profile not created
- Go back to Step 3 and attach the role

---

## Docker Installation

### Connect to EC2

```bash
# Set correct permissions for key
chmod 400 your-key.pem

# SSH into instance
ssh -i your-key.pem ubuntu@YOUR_EC2_PUBLIC_IP
```

### Automated Installation Script

Create and run this script on EC2:

```bash
nano install-docker.sh
```

Content:

```bash
#!/bin/bash

set -e

echo "=========================================="
echo "ERPNext Docker Setup Script"
echo "=========================================="

# Update system
echo "Step 1/7: Updating system packages..."
sudo apt-get update
sudo apt-get upgrade -y

# Install prerequisites (IMPORTANT: includes unzip for AWS CLI)
echo "Step 2/7: Installing prerequisites..."
sudo apt-get install -y \
    ca-certificates \
    curl \
    gnupg \
    lsb-release \
    unzip \
    jq

# Install Docker
echo "Step 3/7: Installing Docker..."
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Configure Docker - No sudo required
echo "Step 4/7: Configuring Docker permissions..."
sudo usermod -aG docker ubuntu
newgrp docker

# Install AWS CLI (unzip already installed above)
echo "Step 5/7: Installing AWS CLI..."
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
rm -rf awscliv2.zip aws

# Verify installations
echo "Step 6/7: Verifying installations..."
docker --version
docker compose version
aws --version

# Verify IAM role (NO aws configure needed!)
echo "Step 7/7: Verifying IAM role..."
echo ""
aws sts get-caller-identity && echo "✅ IAM role working!" || echo "❌ WARNING: IAM role not attached. Please attach ec2-ecr-pull-role to this instance."

# Test Docker without sudo
echo ""
echo "Testing Docker..."
docker ps

echo ""
echo "=========================================="
echo "Installation Complete!"
echo "=========================================="
echo ""
echo "IMPORTANT: Logout and login again for Docker permissions to take effect"
echo "Command: exit"
echo ""
echo "After re-login, continue with deployment steps."
```

Run:

```bash
chmod +x install-docker.sh
./install-docker.sh
```

**IMPORTANT:** Logout and login again:

```bash
exit
# SSH back in
ssh -i your-key.pem ubuntu@YOUR_EC2_PUBLIC_IP
```

---

## Deploy ERPNext

### Step 1: Create Project Directory

```bash
mkdir -p ~/erpnext
cd ~/erpnext
```

### Step 2: Transfer docker-compose.yml

#### Method A: SCP from Local Machine

```bash
# On your local machine
scp -i your-key.pem docker-compose.yml ubuntu@YOUR_EC2_PUBLIC_IP:~/erpnext/

# Verify
ssh -i your-key.pem ubuntu@YOUR_EC2_PUBLIC_IP "ls -la ~/erpnext/"
```

#### Method B: Create on EC2

```bash
# On EC2
cd ~/erpnext
nano docker-compose.yml
# Paste content, save with Ctrl+O, Enter, Ctrl+X
```

### Step 3: Authenticate to ECR (Using IAM Role)

**⚠️ IMPORTANT:** With IAM role attached, you DON'T need `aws configure`!

```bash
# Authenticate Docker to ECR (uses IAM role automatically)
aws ecr get-login-password --region ap-south-1 | \
  docker login --username AWS --password-stdin \
  587082268194.dkr.ecr.ap-south-1.amazonaws.com
```

Expected output:
```
Login Succeeded
```

**Troubleshooting:**
- If fails, check: `aws sts get-caller-identity`
- Should show account 587082268194
- If not, attach IAM role (see IAM Role Setup section)

### Step 4: Pull Images (Optional)

```bash
docker pull 587082268194.dkr.ecr.ap-south-1.amazonaws.com/erp-ventures:latest
```

### Step 5: Start Services

```bash
cd ~/erpnext

# Start all services
docker compose up -d

# View logs
docker compose logs -f
```

### Step 6: Monitor Site Creation (10-20 minutes)

```bash
# Watch create-site container
docker compose logs -f create-site

# You'll see:
# - Installing erpnext...
# - Installing payments...
# - Installing hrms...
# - Site erp.casavaventures.com created ✅
```

### Step 7: Verify Deployment

```bash
# Check all services
docker compose ps

# Test backend
curl http://localhost:8000/api/method/ping

# Test frontend
curl http://localhost:8080
```

### Step 8: Access ERPNext

**Browser:**
```
http://YOUR_EC2_PUBLIC_IP:8080
```

**Login:**
- Username: `Administrator`
- Password: `Casava@665544`

---

## Create AMI

### Before Creating AMI

**Stop containers:**
```bash
cd ~/erpnext
docker compose down

# Verify
docker ps

# Optional: Clean up
docker system prune -a -f
```

### Create AMI via Console

1. EC2 → Instances → Select instance
2. Actions → Image and templates → Create image
3. **Image name**: `erpnext-ventures-ami-v1.0.0`
4. **Description**: `ERPNext with Docker + IAM Role - v1.0.0`
5. **No reboot**: ✅ Enable
6. Create image
7. Wait 5-15 minutes for AMI to be ready

### Create AMI via CLI

```bash
INSTANCE_ID=$(curl -s http://169.254.169.254/latest/meta-data/instance-id)

aws ec2 create-image \
  --instance-id $INSTANCE_ID \
  --name "erpnext-ventures-ami-v1.0.0" \
  --description "ERPNext with IAM Role - v1.0.0" \
  --no-reboot \
  --region ap-south-1
```

---

## Launch from AMI

### Complete Workflow

#### Step 1: Launch Instance from AMI

**Via Console:**
1. EC2 → AMIs → Select your AMI → Launch
2. Instance type: t2.medium
3. Key pair: Your key
4. **IAM instance profile**: `ec2-ecr-pull-role` ← **CRITICAL!**
5. Security group: Same as before
6. Launch

**Via CLI:**
```bash
AMI_ID="ami-xxxxxxxxxxxxxxxxx"

aws ec2 run-instances \
  --image-id $AMI_ID \
  --instance-type t2.medium \
  --key-name your-key-name \
  --security-group-ids sg-xxxxx \
  --iam-instance-profile Name=ec2-ecr-pull-profile \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=erpnext-from-ami}]' \
  --region ap-south-1
```

#### Step 2: SSH and Verify

```bash
ssh -i your-key.pem ubuntu@NEW_INSTANCE_IP

# Verify IAM role
aws sts get-caller-identity
```

#### Step 3: Start Services

```bash
cd ~/erpnext

# Authenticate to ECR (uses IAM role)
aws ecr get-login-password --region ap-south-1 | \
  docker login --username AWS --password-stdin \
  587082268194.dkr.ecr.ap-south-1.amazonaws.com

# Start
docker compose up -d

# Monitor
docker compose logs -f
```

#### Step 4: Access

```
http://NEW_INSTANCE_IP:8080
```

### Automated Startup Script

```bash
nano ~/start-erpnext.sh
```

Content:

```bash
#!/bin/bash
set -e

echo "=== Starting ERPNext ==="

# Verify IAM role
aws sts get-caller-identity || {
    echo "ERROR: IAM role not working"
    exit 1
}

# Authenticate to ECR
aws ecr get-login-password --region ap-south-1 | \
  docker login --username AWS --password-stdin \
  587082268194.dkr.ecr.ap-south-1.amazonaws.com

# Start services
cd ~/erpnext
docker compose up -d

# Status
sleep 5
docker compose ps

echo "✅ Services started: http://$(curl -s ifconfig.me):8080"
```

Make executable:
```bash
chmod +x ~/start-erpnext.sh

# Run anytime
~/start-erpnext.sh
```

---

## Monitoring & Maintenance

### Service Status

```bash
# All services
docker compose ps

# Logs
docker compose logs -f

# Specific service
docker compose logs -f backend
```

### ECR Authentication Renewal

ECR tokens expire every **12 hours**. Re-authenticate:

```bash
aws ecr get-login-password --region ap-south-1 | \
  docker login --username AWS --password-stdin \
  587082268194.dkr.ecr.ap-south-1.amazonaws.com
```

### Resources

```bash
# Container stats
docker stats

# Disk usage
df -h
docker system df

# Memory
free -h
```

---

## Backup & Restore

### Manual Backup

```bash
# Create backup
docker compose exec backend bench --site erp.casavaventures.com backup --with-files

# Copy out
docker cp erpnext-backend:/home/frappe/frappe-bench/sites/erp.casavaventures.com/private/backups/. ./backups/
```

### Automated Backup Script

```bash
nano ~/backup-erpnext.sh
```

Content:

```bash
#!/bin/bash
cd ~/erpnext

# Backup
docker compose exec -T backend bench --site erp.casavaventures.com backup --with-files

# Copy to safe location
BACKUP_DIR="/home/ubuntu/backups/$(date +%Y%m%d-%H%M%S)"
mkdir -p $BACKUP_DIR

docker cp erpnext-backend:/home/frappe/frappe-bench/sites/erp.casavaventures.com/private/backups/. $BACKUP_DIR/

echo "✅ Backup: $BACKUP_DIR"

# Optional: Upload to S3 (uses IAM role automatically)
# aws s3 cp $BACKUP_DIR s3://your-bucket/backups/ --recursive
```

---

## Troubleshooting

### IAM Role Issues

**Problem:** Unable to locate credentials

**Check:**
```bash
# Should return role name
curl http://169.254.169.254/latest/meta-data/iam/security-credentials/

# Should show account 587082268194
aws sts get-caller-identity
```

**Fix:** Attach IAM role via console:
- EC2 → Instance → Actions → Security → Modify IAM role

### ECR Authentication Failed

**Problem:** no basic auth credentials

**Fix:**
```bash
aws ecr get-login-password --region ap-south-1 | \
  docker login --username AWS --password-stdin \
  587082268194.dkr.ecr.ap-south-1.amazonaws.com
```

### Token Expired (12 hours)

**Problem:** authorization token has expired

**Fix:** Re-authenticate (same command as above)

### Docker Permission Denied

**Problem:** permission denied

**Fix:**
```bash
sudo usermod -aG docker ubuntu
exit
# SSH back in
```

### Unzip Not Found

**Problem:** Command 'unzip' not found

**Fix:**
```bash
sudo apt-get update
sudo apt-get install -y unzip

# Then retry AWS CLI installation
```

---

## Quick Reference

### IAM Role Check
```bash
aws sts get-caller-identity
```

### ECR Login
```bash
aws ecr get-login-password --region ap-south-1 | \
  docker login --username AWS --password-stdin \
  587082268194.dkr.ecr.ap-south-1.amazonaws.com
```

### Docker Compose
```bash
docker compose up -d      # Start
docker compose down       # Stop
docker compose ps         # Status
docker compose logs -f    # Logs
```

---

## Key Benefits

✅ **IAM Role** - No credentials on EC2  
✅ **Auto-refresh** - Credentials rotate automatically  
✅ **Secure** - No access keys to leak  
✅ **AMI Ready** - IAM role works on all instances  
✅ **Simple** - No aws configure needed  

---

**Last Updated:** December 29, 2025  
**Version:** 2.0.0 (IAM Role Integration)
