# 🌐 Domain Configuration Guide

## Step 1: DNS Configuration

Add these DNS records to your domain:

```
Type: A
Name: @ (or your domain)
Value: 146.190.187.16
TTL: 300 (5 minutes)

Type: A  
Name: www
Value: 146.190.187.16
TTL: 300 (5 minutes)
```

### Popular DNS Providers:

#### Cloudflare
1. Go to Cloudflare Dashboard
2. Select your domain
3. Go to DNS tab
4. Add A record: `@` → `146.190.187.16`
5. Add A record: `www` → `146.190.187.16`

#### GoDaddy
1. Go to GoDaddy DNS Management
2. Edit A record for `@` → `146.190.187.16`
3. Edit A record for `www` → `146.190.187.16`

#### Namecheap
1. Go to Domain List → Manage
2. Advanced DNS tab
3. Add A Record: Host `@`, Value `146.190.187.16`
4. Add A Record: Host `www`, Value `146.190.187.16`

## Step 2: Verify DNS Propagation

```bash
# Check if DNS is working
nslookup yourdomain.com
dig yourdomain.com

# Test your domain
curl http://yourdomain.com/health
```

DNS propagation usually takes 5-30 minutes.
