# 🌐 Setup proformaengine.com

## Step 1: Purchase Domain
1. Go to your domain registrar (Namecheap, GoDaddy, etc.)
2. Purchase `proformaengine.com`

## Step 2: Configure DNS
Point your domain to Digital Ocean load balancer:

```
Type: A
Name: @
Value: 146.190.187.16
TTL: 300

Type: A
Name: www
Value: 146.190.187.16
TTL: 300
```

## Step 3: Deploy Application
```bash
cd /home/enki/proformaengine.com
./deploy.sh
```

## Step 4: Setup SSL Certificate
```bash
# Update domain in SSL script
nano ssl-setup.sh
# Change DOMAIN="yourdomain.com" to DOMAIN="proformaengine.com"

# Run SSL setup
./ssl-setup.sh
```

## Step 5: Test Your Website
- http://proformaengine.com
- https://proformaengine.com (after SSL)

## Features Available:
✅ Stunning landing page
✅ Interactive demo
✅ User dashboard
✅ Template management
✅ Document generation API
✅ Real-time analytics
✅ Mobile responsive design
✅ Enterprise security

Your professional document generation website is ready! 🚀
