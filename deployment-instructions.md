# 🚀 Proforma Engine Production Deployment Instructions

## Prerequisites

### 1. SSH Access Setup
You need SSH access to your production servers. Follow these steps:

#### Option A: Add SSH Key via Digital Ocean Console
1. Go to your Digital Ocean droplet console
2. Click on "Access" tab
3. Use the web console to add your SSH key:
   ```bash
   echo "YOUR_PUBLIC_KEY_HERE" >> ~/.ssh/authorized_keys
   chmod 600 ~/.ssh/authorized_keys
   ```

#### Option B: Use Digital Ocean Control Panel
1. Go to Settings → Security → SSH Keys
2. Add your public key there
3. Rebuild droplets with the new key

### 2. Digital Ocean Spaces Setup
1. Go to: https://cloud.digitalocean.com/spaces/access_keys?i=00df5cd
2. Create new access key pair
3. Update `/home/enki/proforma-engine/config/.env.production` with:
   - `DO_SPACES_KEY=your_access_key`
   - `DO_SPACES_SECRET=your_secret_key`

## Deployment Commands

### 1. Test SSH Connection
```bash
ssh root@157.230.88.96 'echo "Connection successful"'
ssh root@137.184.193.160 'echo "Connection successful"'
```

### 2. Deploy to Production
```bash
cd /home/enki
./deploy-to-production.sh
```

### 3. Health Check
```bash
curl http://146.190.187.16/health
```

## Manual Deployment (if automated fails)

### Server Setup Commands
Run these on each server (157.230.88.96 and 137.184.193.160):

```bash
# Update system
apt-get update -y

# Install Node.js 18
curl -fsSL https://deb.nodesource.com/setup_18.x | bash -
apt-get install -y nodejs

# Install Docker
curl -fsSL https://get.docker.com | sh
systemctl start docker
systemctl enable docker

# Install Docker Compose
curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose

# Create project directory
mkdir -p /opt/proforma-engine
```

### Application Deployment
```bash
# Copy files (run from local machine)
rsync -avz /home/enki/proforma-engine/ root@SERVER_IP:/opt/proforma-engine/

# Start application (run on server)
cd /opt/proforma-engine
docker-compose up -d --build
```

## Production Endpoints

- **Load Balancer:** http://146.190.187.16
- **Health Check:** http://146.190.187.16/health
- **API Generate:** http://146.190.187.16/api/generate
- **Server 1:** http://157.230.88.96:3000
- **Server 2:** http://137.184.193.160:3000

## Monitoring Commands

```bash
# Check application status
curl http://146.190.187.16/health

# View logs
ssh root@157.230.88.96 'cd /opt/proforma-engine && docker-compose logs -f'

# Check container status
ssh root@157.230.88.96 'cd /opt/proforma-engine && docker-compose ps'

# Monitor resources
ssh root@157.230.88.96 'htop'
```

## Troubleshooting

### Connection Issues
- Verify SSH key is added to servers
- Check security group/firewall settings
- Ensure port 22 is open

### Application Issues
- Check Docker logs: `docker-compose logs`
- Verify environment variables in `.env.production`
- Test individual containers: `docker ps`

### Load Balancer Issues
- Verify droplet IDs in load balancer configuration
- Check health check endpoint responds on port 80
- Ensure both servers are running the application
