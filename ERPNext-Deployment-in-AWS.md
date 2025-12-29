# ERPNext Ventures - Complete Deployment Guide

This guide provides step-by-step instructions for deploying ERPNext using Docker Compose on AWS EC2.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [AWS EC2 Setup](#aws-ec2-setup)
3. [Docker Installation](#docker-installation)
4. [AWS CLI & IAM Setup](#aws-cli--iam-setup)
5. [Deploy ERPNext](#deploy-erpnext)
6. [Create AMI](#create-ami)
7. [Monitoring & Maintenance](#monitoring--maintenance)
8. [Backup & Restore](#backup--restore)
9. [Troubleshooting](#troubleshooting)

---

## Prerequisites

### Required
- AWS Account with ECR access
- AWS Account ID: `587082268194`
- ECR Repository: `erp-ventures`
- Region: `ap-south-1` (Mumbai)
- SSH Key Pair for EC2 access
- Docker Compose file: `docker-compose.yml`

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

4. **Security Group Configuration:**

| Type | Protocol | Port | Source | Description |
|------|----------|------|--------|-------------|
| SSH | TCP | 22 | Your IP or 0.0.0.0/0 | SSH access |
| Custom TCP | TCP | 8080 | 0.0.0.0/0 | ERPNext frontend |
| Custom TCP | TCP | 443 | 0.0.0.0/0 | HTTPS (optional) |

5. **Launch Instance**

6. **Note the Public IP Address**

#### Step 2: Create IAM Role for ECR Access

1. **Navigate to IAM**
   - Go to: IAM → Roles → Create Role

2. **Select Trusted Entity**
   - AWS Service
   - Use case: EC2

3. **Add Permissions**
   - Search and select: `AmazonEC2ContainerRegistryReadOnly`
   - Or create custom policy (see below)

4. **Role Configuration**
   - Role name: `EC2-ECR-Access-Role`
   - Description: `Allows EC2 to pull images from ECR`
   - Create role

5. **Attach Role to EC2**
   - Select your EC2 instance
   - Actions → Security → Modify IAM role
   - Select: `EC2-ECR-Access-Role`
   - Update IAM role

### Option 2: AWS CLI

```bash
# Variables
KEY_NAME="your-key-name"
REGION="ap-south-1"
AMI_ID="ami-0ad21ae1d0696ad58"  # Ubuntu 22.04 LTS
INSTANCE_TYPE="t2.medium"

# Create Security Group
SG_ID=$(aws ec2 create-security-group \
  --group-name erpnext-sg \
  --description "Security group for ERPNext" \
  --region $REGION \
  --query 'GroupId' \
  --output text)

echo "Security Group ID: $SG_ID"

# Add SSH rule
aws ec2 authorize-security-group-ingress \
  --group-id $SG_ID \
  --protocol tcp \
  --port 22 \
  --cidr 0.0.0.0/0 \
  --region $REGION

# Add ERPNext port
aws ec2 authorize-security-group-ingress \
  --group-id $SG_ID \
  --protocol tcp \
  --port 8080 \
  --cidr 0.0.0.0/0 \
  --region $REGION

# Create IAM role and instance profile
aws iam create-role \
  --role-name EC2-ECR-Access-Role \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": {"Service": "ec2.amazonaws.com"},
      "Action": "sts:AssumeRole"
    }]
  }'

# Attach ECR policy
aws iam attach-role-policy \
  --role-name EC2-ECR-Access-Role \
  --policy-arn arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly

# Create instance profile
aws iam create-instance-profile \
  --instance-profile-name EC2-ECR-Access-Profile

# Add role to instance profile
aws iam add-role-to-instance-profile \
  --instance-profile-name EC2-ECR-Access-Profile \
  --role-name EC2-ECR-Access-Role

# Wait for instance profile to be ready
sleep 10

# Launch instance
INSTANCE_ID=$(aws ec2 run-instances \
  --image-id $AMI_ID \
  --instance-type $INSTANCE_TYPE \
  --key-name $KEY_NAME \
  --security-group-ids $SG_ID \
  --iam-instance-profile Name=EC2-ECR-Access-Profile \
  --block-device-mappings '[{"DeviceName":"/dev/sda1","Ebs":{"VolumeSize":30,"VolumeType":"gp3"}}]' \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=erpnext-ventures-production}]' \
  --region $REGION \
  --query 'Instances[0].InstanceId' \
  --output text)

echo "Instance ID: $INSTANCE_ID"

# Get public IP
sleep 30
PUBLIC_IP=$(aws ec2 describe-instances \
  --instance-ids $INSTANCE_ID \
  --query 'Reservations[0].Instances[0].PublicIpAddress' \
  --output text \
  --region $REGION)

echo "Public IP: $PUBLIC_IP"
```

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
#!/bin/bash

set -e

echo "=========================================="
echo "ERPNext Docker Setup Script"
echo "=========================================="

# Update system
echo "Step 1/6: Updating system packages..."
sudo apt-get update
sudo apt-get upgrade -y

# Install prerequisites
echo "Step 2/6: Installing prerequisites..."
sudo apt-get install -y \
    ca-certificates \
    curl \
    gnupg \
    lsb-release \
    unzip \
    jq

# Install Docker
echo "Step 3/6: Installing Docker..."
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Configure Docker - No sudo required
echo "Step 4/6: Configuring Docker permissions..."
sudo usermod -aG docker ubuntu
newgrp docker

# Install AWS CLI
echo "Step 5/6: Installing AWS CLI..."
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
rm -rf awscliv2.zip aws

# Verify installations
echo "Step 6/6: Verifying installations..."
docker --version
docker compose version
aws --version

echo "=========================================="
echo "Installation Complete!"
echo "=========================================="
echo ""
echo "IMPORTANT: Logout and login again for Docker permissions to take effect"
echo "Command: exit"
echo ""
echo "After re-login, continue with deployment steps."
```

Save as `install-docker.sh`, then:

```bash
chmod +x install-docker.sh
./install-docker.sh
```

### Manual Installation Steps

```bash
# 1. Update system
sudo apt-get update
sudo apt-get upgrade -y

# 2. Install prerequisites
sudo apt-get install -y ca-certificates curl gnupg lsb-release unzip jq

# 3. Add Docker GPG key
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

# 4. Add Docker repository
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 5. Install Docker
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# 6. Add user to docker group (NO SUDO for docker commands)
sudo usermod -aG docker ubuntu

# 7. Apply group changes
newgrp docker

# 8. Install AWS CLI
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
rm -rf awscliv2.zip aws

# 9. Verify installations
docker --version
docker compose version
aws --version

# 10. Test Docker without sudo
docker ps
```

**IMPORTANT:** Logout and login again:

```bash
exit
# SSH back in
ssh -i your-key.pem ubuntu@YOUR_EC2_PUBLIC_IP
# Now test
docker ps
```

---

## AWS CLI & IAM Setup

### Verify IAM Role (Recommended Method)

If you attached IAM role to EC2:

```bash
# Check if IAM role is attached
aws sts get-caller-identity

# Should output your account ID without needing aws configure
```

### Alternative: Configure AWS Credentials

If NOT using IAM role:

```bash
aws configure
```

Enter:
```
AWS Access Key ID: YOUR_ACCESS_KEY_ID
AWS Secret Access Key: YOUR_SECRET_ACCESS_KEY
Default region name: ap-south-1
Default output format: json
```

### Test ECR Access

```bash
# This should work with either IAM role or configured credentials
aws ecr describe-repositories --region ap-south-1
```

---

## Deploy ERPNext

### Step 1: Create Project Directory

```bash
# Create directory
mkdir -p ~/erpnext
cd ~/erpnext
```

### Step 2: Transfer docker-compose.yml

#### Method A: SCP from Local Machine

**On your local machine:**

```bash
# SCP the file
scp -i your-key.pem docker-compose.yml ubuntu@YOUR_EC2_PUBLIC_IP:~/erpnext/

# Verify transfer
ssh -i your-key.pem ubuntu@YOUR_EC2_PUBLIC_IP "ls -la ~/erpnext/"
```

#### Method B: Create File on EC2

**On EC2:**

```bash
cd ~/erpnext
nano docker-compose.yml
```

Paste the entire content, then save:
- Press `Ctrl + O` (save)
- Press `Enter` (confirm)
- Press `Ctrl + X` (exit)

#### Method C: Download from GitHub/URL

```bash
cd ~/erpnext
curl -O https://your-github-repo/docker-compose.yml
```

### Step 3: Verify docker-compose.yml

```bash
cd ~/erpnext
cat docker-compose.yml
```

### Step 4: Authenticate to ECR

```bash
# Authenticate Docker to ECR
aws ecr get-login-password --region ap-south-1 | \
  docker login --username AWS --password-stdin \
  587082268194.dkr.ecr.ap-south-1.amazonaws.com
```

Expected output:
```
Login Succeeded
```

### Step 5: Pull Images (Optional but Recommended)

```bash
# Pull the image first to verify access
docker pull 587082268194.dkr.ecr.ap-south-1.amazonaws.com/erp-ventures:latest
```

### Step 6: Start Services

```bash
cd ~/erpnext

# Start in detached mode
docker compose up -d

# View logs (Ctrl+C to exit)
docker compose logs -f
```

### Step 7: Monitor Deployment

```bash
# Check all services status
docker compose ps

# Watch create-site logs (this takes 10-20 minutes)
docker compose logs -f create-site

# Check specific service
docker compose logs -f backend
docker compose logs -f db
docker compose logs -f frontend
```

### Step 8: Wait for Site Creation

Site creation takes **10-20 minutes**. You'll see:

```
erpnext-create-site | Waiting for sites/common_site_config.json to be created
erpnext-create-site | sites/common_site_config.json found
erpnext-create-site | Installing erpnext...
erpnext-create-site | Installing payments...
erpnext-create-site | Installing hrms...
erpnext-create-site | Installing india_compliance...
erpnext-create-site | Installing webshop...
erpnext-create-site | Installing shopbridge...
erpnext-create-site | Site erp.casavaventures.com created
```

### Step 9: Verify Deployment

```bash
# Check all containers are running
docker compose ps

# Should show:
# - erpnext-backend (healthy)
# - erpnext-frontend (healthy)
# - erpnext-mariadb (healthy)
# - erpnext-redis-cache
# - erpnext-redis-queue
# - erpnext-queue-long
# - erpnext-queue-short
# - erpnext-scheduler
# - erpnext-websocket

# Test backend
curl http://localhost:8000/api/method/ping

# Test frontend
curl http://localhost:8080
```

### Step 10: Access ERPNext

**From your browser:**

```
http://YOUR_EC2_PUBLIC_IP:8080
```

**Login Credentials:**
- **URL**: `http://YOUR_EC2_PUBLIC_IP:8080`
- **Username**: `Administrator`
- **Password**: `Casava@665544`

---

## Create AMI

### Before Creating AMI

**IMPORTANT:** Stop containers to avoid data inconsistency:

```bash
cd ~/erpnext

# Stop all services gracefully
docker compose down

# Verify all stopped
docker ps

# Optional: Clean system (reduces AMI size)
docker system prune -a -f
```

### Method 1: AWS Console

1. **Navigate to EC2 Console**
   - Go to: EC2 → Instances

2. **Select Instance**
   - Select: `erpnext-ventures-production`

3. **Create Image**
   - Right-click → Image and templates → Create image
   - Or: Actions → Image and templates → Create image

4. **Configure AMI**

| Setting | Value |
|---------|-------|
| **Image name** | `erpnext-ventures-ami-v1.0.0` |
| **Image description** | `ERPNext Ventures Production - Docker Compose - Version 1.0.0` |
| **No reboot** | ✅ Enabled (keeps instance running) |
| **Instance volumes** | Keep default |

5. **Add Tags**

| Key | Value |
|-----|-------|
| Name | erpnext-ventures-ami |
| Version | 1.0.0 |
| Date | 2025-12-29 |
| Environment | Production |
| Application | ERPNext |

6. **Create Image**

7. **Monitor AMI Creation**
   - Go to: EC2 → Images → AMIs
   - Wait for status: `pending` → `available` (5-15 minutes)

8. **Copy AMI ID**
   - Example: `ami-0123456789abcdef0`

### Method 2: AWS CLI

```bash
# Get instance ID
INSTANCE_ID=$(aws ec2 describe-instances \
  --filters "Name=tag:Name,Values=erpnext-ventures-production" \
  --query 'Reservations[0].Instances[0].InstanceId' \
  --output text \
  --region ap-south-1)

echo "Instance ID: $INSTANCE_ID"

# Create AMI
AMI_ID=$(aws ec2 create-image \
  --instance-id $INSTANCE_ID \
  --name "erpnext-ventures-ami-v1.0.0" \
  --description "ERPNext Ventures Production - Docker Compose - Version 1.0.0" \
  --no-reboot \
  --tag-specifications 'ResourceType=image,Tags=[
    {Key=Name,Value=erpnext-ventures-ami},
    {Key=Version,Value=1.0.0},
    {Key=Date,Value=2025-12-29},
    {Key=Environment,Value=Production}
  ]' \
  --region ap-south-1 \
  --query 'ImageId' \
  --output text)

echo "AMI ID: $AMI_ID"

# Check AMI status
aws ec2 describe-images \
  --image-ids $AMI_ID \
  --query 'Images[0].[ImageId,Name,State,CreationDate]' \
  --output table \
  --region ap-south-1

# Wait for AMI to be available
aws ec2 wait image-available --image-ids $AMI_ID --region ap-south-1
echo "AMI is now available!"
```

### Restart Services After AMI Creation

```bash
cd ~/erpnext

# Authenticate to ECR again
aws ecr get-login-password --region ap-south-1 | \
  docker login --username AWS --password-stdin \
  587082268194.dkr.ecr.ap-south-1.amazonaws.com

# Start services
docker compose up -d

# Monitor
docker compose logs -f
```

---

## Launch Instance from AMI

### AWS Console

1. **Navigate to AMIs**
   - EC2 → Images → AMIs

2. **Select AMI**
   - Find: `erpnext-ventures-ami-v1.0.0`

3. **Launch Instance from AMI**
   - Click: Actions → Launch instance from AMI

4. **Configure**
   - Instance type: t2.medium or larger
   - Key pair: Select your key
   - Security group: Same as before (ports 22, 8080)
   - IAM role: EC2-ECR-Access-Role

5. **Launch**

### AWS CLI

```bash
AMI_ID="ami-0123456789abcdef0"  # Replace with your AMI ID

aws ec2 run-instances \
  --image-id $AMI_ID \
  --instance-type t2.medium \
  --key-name your-key-name \
  --security-group-ids sg-xxxxx \
  --iam-instance-profile Name=EC2-ECR-Access-Profile \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=erpnext-from-ami}]' \
  --region ap-south-1
```

### Start Services on New Instance

```bash
# SSH into new instance
ssh -i your-key.pem ubuntu@NEW_INSTANCE_IP

# Navigate to directory
cd ~/erpnext

# Authenticate to ECR
aws ecr get-login-password --region ap-south-1 | \
  docker login --username AWS --password-stdin \
  587082268194.dkr.ecr.ap-south-1.amazonaws.com

# Start services
docker compose up -d

# Monitor
docker compose logs -f
```

---

## Monitoring & Maintenance

### Check Service Status

```bash
# All services
docker compose ps

# Detailed status
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"

# Health status
docker inspect erpnext-backend | jq '.[0].State.Health'
```

### View Logs

```bash
# All logs
docker compose logs

# Follow logs
docker compose logs -f

# Specific service
docker compose logs -f backend

# Last 100 lines
docker compose logs --tail=100 backend

# Logs with timestamps
docker compose logs -f --timestamps
```

### Resource Monitoring

```bash
# Container resource usage
docker stats

# Disk usage
df -h
docker system df

# Memory usage
free -h

# Volumes
docker volume ls
docker volume inspect erpnext_sites
```

### Service Management

```bash
# Restart single service
docker compose restart backend

# Restart all services
docker compose restart

# Stop all services
docker compose stop

# Start all services
docker compose start

# Rebuild and restart
docker compose up -d --force-recreate

# Update to new image version
docker compose pull
docker compose up -d
```

---

## Backup & Restore

### Database Backup

```bash
# Backup database
docker compose exec backend bench --site erp.casavaventures.com backup --with-files

# Backups are stored in sites/erp.casavaventures.com/private/backups/

# Download backup to local machine
docker cp erpnext-backend:/home/frappe/frappe-bench/sites/erp.casavaventures.com/private/backups/. ./backups/

# Or SCP from local machine
scp -i your-key.pem -r ubuntu@YOUR_EC2_IP:~/erpnext/sites/erp.casavaventures.com/private/backups/ ./local-backups/
```

### Automated Backup Script

Create `backup.sh`:

```bash
#!/bin/bash

cd ~/erpnext

# Create backup
docker compose exec -T backend bench --site erp.casavaventures.com backup --with-files

# Copy to safe location
BACKUP_DIR="/home/ubuntu/backups/$(date +%Y%m%d)"
mkdir -p $BACKUP_DIR

docker cp erpnext-backend:/home/frappe/frappe-bench/sites/erp.casavaventures.com/private/backups/. $BACKUP_DIR/

echo "Backup completed: $BACKUP_DIR"

# Optional: Upload to S3
# aws s3 cp $BACKUP_DIR s3://your-bucket/erpnext-backups/ --recursive
```

Schedule with cron:

```bash
# Edit crontab
crontab -e

# Add daily backup at 2 AM
0 2 * * * /home/ubuntu/backup.sh >> /home/ubuntu/backup.log 2>&1
```

### Restore Backup

```bash
# Copy backup to container
docker cp ./backup-file.sql.gz erpnext-backend:/tmp/

# Restore
docker compose exec backend bench --site erp.casavaventures.com restore /tmp/backup-file.sql.gz
```

---

## Troubleshooting

### Docker Permission Denied

**Symptom:**
```
permission denied while trying to connect to the Docker daemon socket
```

**Solution:**
```bash
# Add user to docker group
sudo usermod -aG docker $USER

# Logout and login
exit
ssh -i your-key.pem ubuntu@YOUR_EC2_IP

# Verify
docker ps
```

### ECR Authentication Failed

**Symptom:**
```
no basic auth credentials
```

**Solution:**
```bash
# Re-authenticate
aws ecr get-login-password --region ap-south-1 | \
  docker login --username AWS --password-stdin \
  587082268194.dkr.ecr.ap-south-1.amazonaws.com

# If fails, check IAM role
aws sts get-caller-identity
```

### Container Unhealthy

**Symptom:**
```
erpnext-backend (unhealthy)
```

**Solution:**
```bash
# Check logs
docker compose logs backend

# Check health
docker inspect erpnext-backend | jq '.[0].State.Health'

# Restart service
docker compose restart backend
```

### Site Creation Failed

**Symptom:**
```
could not find sites/common_site_config.json with required keys
```

**Solution:**
```bash
# Check configurator logs
docker compose logs configurator

# Check database health
docker compose logs db

# Restart from scratch
docker compose down -v
docker compose up -d
```

### Database Connection Error

**Symptom:**
```
Can't connect to MySQL server on 'db'
```

**Solution:**
```bash
# Check database is running
docker compose ps db

# Check database logs
docker compose logs db

# Restart database
docker compose restart db

# Wait for healthy status
docker compose ps
```

### Out of Disk Space

**Symptom:**
```
no space left on device
```

**Solution:**
```bash
# Check disk usage
df -h

# Clean Docker
docker system prune -a -f

# Clean old logs
docker compose exec backend bench --site erp.casavaventures.com clear-cache
docker compose exec backend bench --site erp.casavaventures.com clear-website-cache

# Check volumes
docker system df
```

### Port Already in Use

**Symptom:**
```
Bind for 0.0.0.0:8080 failed: port is already allocated
```

**Solution:**
```bash
# Find process using port
sudo lsof -i :8080
sudo netstat -tulpn | grep 8080

# Kill process
sudo kill -9 PID

# Or change port in docker-compose.yml
# ports:
#   - "8081:8080"
```

---

## Useful Commands Reference

### Docker Compose

```bash
# Start services
docker compose up -d

# Stop services
docker compose down

# View logs
docker compose logs -f

# Check status
docker compose ps

# Restart service
docker compose restart SERVICE_NAME

# Execute command
docker compose exec backend bash

# Update images
docker compose pull
docker compose up -d
```

### Docker

```bash
# List containers
docker ps
docker ps -a

# View logs
docker logs CONTAINER_NAME
docker logs -f CONTAINER_NAME

# Execute command
docker exec -it CONTAINER_NAME bash

# Inspect container
docker inspect CONTAINER_NAME

# Resource usage
docker stats

# System info
docker info
docker system df
```

### AWS CLI

```bash
# Check identity
aws sts get-caller-identity

# ECR authentication
aws ecr get-login-password --region ap-south-1 | \
  docker login --username AWS --password-stdin \
  587082268194.dkr.ecr.ap-south-1.amazonaws.com

# List images in ECR
aws ecr describe-images --repository-name erp-ventures --region ap-south-1

# Create AMI
aws ec2 create-image --instance-id i-xxxxx --name "ami-name" --no-reboot
```

### System

```bash
# Disk usage
df -h
du -sh /var/lib/docker

# Memory usage
free -h

# Process list
ps aux | grep docker

# Network
netstat -tulpn
ss -tulpn
```

---

## Production Checklist

### Security
- [ ] Use strong passwords in .env file
- [ ] Don't expose database port 3306
- [ ] Use HTTPS with SSL certificate
- [ ] Configure firewall rules
- [ ] Enable AWS CloudWatch logs
- [ ] Regular security updates

### Performance
- [ ] Set up resource limits in docker-compose.yml
- [ ] Configure log rotation
- [ ] Monitor container resources
- [ ] Optimize MariaDB configuration
- [ ] Use Redis appropriately

### Reliability
- [ ] Set up automated backups
- [ ] Test backup restoration
- [ ] Configure health checks
- [ ] Set up monitoring/alerting
- [ ] Document recovery procedures

### Maintenance
- [ ] Schedule regular updates
- [ ] Monitor disk space
- [ ] Clean old Docker images
- [ ] Review logs regularly
- [ ] Keep AMIs updated

---

## Architecture Overview

### Services

| Service | Container Name | Purpose | Ports |
|---------|---------------|---------|-------|
| backend | erpnext-backend | Frappe/ERPNext backend | 8000 |
| frontend | erpnext-frontend | Nginx reverse proxy | 8080 |
| db | erpnext-mariadb | MariaDB database | 3306 |
| redis-cache | erpnext-redis-cache | Redis cache | 6379 |
| redis-queue | erpnext-redis-queue | Redis queue | 6379 |
| websocket | erpnext-websocket | Socket.io server | 9000 |
| scheduler | erpnext-scheduler | Background scheduler | - |
| queue-long | erpnext-queue-long | Long running jobs | - |
| queue-short | erpnext-queue-short | Short running jobs | - |

### Volumes

| Volume | Purpose |
|--------|---------|
| db-data | MariaDB data persistence |
| redis-queue-data | Redis queue persistence |
| sites | ERPNext sites data |
| logs | Application logs |

### Network

- **Bridge Network**: `frappe_network` (172.20.0.0/16)
- All services communicate via service names

---

## Support & Resources

### Documentation
- ERPNext Docs: https://docs.erpnext.com
- Frappe Docker: https://github.com/frappe/frappe_docker
- Docker Compose: https://docs.docker.com/compose/

### Community
- Frappe Forum: https://discuss.frappe.io
- GitHub Issues: https://github.com/frappe/erpnext/issues

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2025-12-29 | Initial production release |

---

**Last Updated:** December 29, 2025
