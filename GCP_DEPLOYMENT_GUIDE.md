# 🧬 DNALang Genesis: Google Cloud Deployment Guide

## Overview

This guide provides multiple deployment options for the DNALang Genesis Environment on Google Cloud Platform, from simple script-based deployment to enterprise-grade infrastructure as code.

## Prerequisites

1. **Google Cloud Account** with billing enabled
2. **Google Cloud CLI** installed and configured
3. **Docker** installed locally
4. **Terraform** (optional, for infrastructure as code)

## Quick Setup

### 1. Install Google Cloud CLI

```bash
# On Linux/macOS
curl https://sdk.cloud.google.com | bash
exec -l $SHELL

# Configure gcloud
gcloud init
gcloud auth login
```

### 2. Set Up Project

```bash
# Create a new project (or use existing)
gcloud projects create dna-lang-genesis --name="DNALang Genesis"

# Set the project
gcloud config set project dna-lang-genesis

# Enable billing (required for Cloud Run, Cloud SQL, etc.)
# This must be done through the console: https://console.cloud.google.com
```

## Deployment Options

### Option 1: One-Click Script Deployment (Recommended)

The fastest way to deploy your DNALang ecosystem:

```bash
# Make the script executable
chmod +x gcp-deploy.sh

# Run the deployment
./gcp-deploy.sh
```

**What this does:**
- Enables all required Google Cloud APIs
- Creates Artifact Registry repository
- Sets up Cloud SQL PostgreSQL database
- Creates Redis Memorystore instance
- Builds and pushes container images
- Deploys frontend and backend to Cloud Run
- Configures networking and permissions

**Estimated deployment time:** 10-15 minutes

### Option 2: Terraform Infrastructure as Code

For production environments and repeatable deployments:

```bash
# Initialize Terraform
cd terraform
terraform init

# Review the deployment plan
terraform plan -var="project_id=your-project-id"

# Deploy infrastructure
terraform apply -var="project_id=your-project-id"

# Build and deploy containers
cd ..
./gcp-deploy.sh
```

### Option 3: Cloud Build CI/CD Pipeline

For automated deployments from source control:

```bash
# Create a Cloud Build trigger
gcloud builds triggers create github \
    --repo-name=your-repo \
    --repo-owner=your-username \
    --branch-pattern="^main$" \
    --build-config=cloudbuild.yaml

# Manual build trigger
gcloud builds submit --config=cloudbuild.yaml .
```

## Architecture Overview

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Users/Web     │    │   Google Cloud   │    │   Data Layer    │
│                 │    │                  │    │                 │
│ 🌐 Internet     │◄──►│ 🔄 Cloud Run     │◄──►│ 🗄️ Cloud SQL    │
│                 │    │   - Frontend     │    │   PostgreSQL    │
│                 │    │   - Backend      │    │                 │
│                 │    │                  │    │ ⚡ Memorystore  │
│                 │    │ 📦 Artifact      │    │   Redis         │
│                 │    │   Registry       │    │                 │
└─────────────────┘    └──────────────────┘    └─────────────────┘
```

## Service Configuration

### Frontend (iCRISPR IDE)
- **Service:** Cloud Run
- **Image:** `icrispr-ide:latest`
- **Port:** 3000
- **Memory:** 2 GiB
- **CPU:** 1 vCPU
- **Scaling:** 0-10 instances

### Backend (Genesis Assistant)
- **Service:** Cloud Run  
- **Image:** `genesis-assistant:latest`
- **Port:** 7860
- **Memory:** 2 GiB
- **CPU:** 1 vCPU
- **Scaling:** 0-10 instances

### Database
- **Service:** Cloud SQL
- **Engine:** PostgreSQL 15
- **Tier:** db-f1-micro
- **Storage:** 10 GB SSD
- **Backup:** Daily at 3:00 AM UTC

### Cache
- **Service:** Memorystore Redis
- **Version:** Redis 7.0
- **Memory:** 1 GB
- **Tier:** Basic

## Environment Variables

### Frontend Environment
```bash
NEXT_PUBLIC_SUPABASE_URL=https://guqilvcrptbhwuqtliyq.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=[your-supabase-anon-key]
```

### Backend Environment
```bash
DNALANG_ACCESS_KEY=genesis-engine-v1-gcp-2025
DATABASE_URL=postgresql://postgres:[password]@[db-ip]:5432/dnalang
REDIS_URL=redis://[redis-ip]:6379
```

## Cost Estimation

### Monthly Costs (USD)

| Service | Configuration | Estimated Cost |
|---------|---------------|----------------|
| Cloud Run Frontend | 2 GiB, 1 vCPU | $15-30 |
| Cloud Run Backend | 2 GiB, 1 vCPU | $15-30 |
| Cloud SQL | db-f1-micro | $7-15 |
| Memorystore Redis | 1 GB Basic | $25-35 |
| Artifact Registry | Storage | $0-5 |
| **Total** | | **$62-115** |

*Costs vary based on usage patterns and traffic*

## Monitoring and Maintenance

### Check Deployment Status
```bash
# Run the status check script
./gcp-status.sh

# Or manually check services
gcloud run services list
gcloud sql instances list
gcloud redis instances list
```

### View Logs
```bash
# Frontend logs
gcloud run logs tail icrispr-ide --region=us-central1

# Backend logs  
gcloud run logs tail genesis-assistant --region=us-central1

# Database logs
gcloud sql operations list --instance=dnalang-db
```

### Update Deployments
```bash
# Rebuild and redeploy
./gcp-deploy.sh

# Or use Cloud Build
gcloud builds submit --config=cloudbuild.yaml .
```

## Security Considerations

### Network Security
- Cloud Run services use HTTPS by default
- Database uses SSL connections
- Redis is accessible only within VPC

### Access Control
- Services are publicly accessible (can be restricted)
- Database has password authentication
- Environment variables stored in Cloud Run securely

### Recommended Security Enhancements
```bash
# Restrict Cloud Run access to specific users
gcloud run services remove-iam-policy-binding icrispr-ide \
    --member="allUsers" \
    --role="roles/run.invoker" \
    --region=us-central1

# Add specific users/groups
gcloud run services add-iam-policy-binding icrispr-ide \
    --member="user:your-email@domain.com" \
    --role="roles/run.invoker" \
    --region=us-central1
```

## Troubleshooting

### Common Issues

1. **Build Failures**
   ```bash
   # Check build logs
   gcloud builds log [BUILD-ID]
   
   # Retry build
   gcloud builds submit --config=cloudbuild.yaml .
   ```

2. **Database Connection Issues**
   ```bash
   # Check database status
   gcloud sql instances describe dnalang-db
   
   # Test connection
   gcloud sql connect dnalang-db --user=postgres
   ```

3. **Service Not Responding**
   ```bash
   # Check service status
   gcloud run services describe genesis-assistant --region=us-central1
   
   # View recent logs
   gcloud run logs tail genesis-assistant --region=us-central1
   ```

### Support Resources

- **Google Cloud Documentation:** https://cloud.google.com/docs
- **Cloud Run Troubleshooting:** https://cloud.google.com/run/docs/troubleshooting
- **Cloud SQL Troubleshooting:** https://cloud.google.com/sql/docs/troubleshooting

## Cleanup

### Remove All Resources
```bash
# Using Terraform
cd terraform
terraform destroy -var="project_id=your-project-id"

# Or manually
gcloud run services delete icrispr-ide --region=us-central1
gcloud run services delete genesis-assistant --region=us-central1
gcloud sql instances delete dnalang-db
gcloud redis instances delete dnalang-kv --region=us-central1
gcloud artifacts repositories delete dnalang-repo --location=us-central1
```

## Next Steps

1. **Custom Domain:** Configure a custom domain for your services
2. **SSL Certificates:** Set up managed SSL certificates
3. **Monitoring:** Implement comprehensive monitoring with Cloud Operations
4. **CI/CD:** Set up automated deployments from your repository
5. **Scaling:** Configure advanced scaling policies
6. **Security:** Implement identity and access management

---

🧬 **Your DNALang Genesis Environment is now ready for global evolution!**