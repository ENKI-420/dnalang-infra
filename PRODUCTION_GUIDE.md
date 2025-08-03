# 🧬 DNALang Production Deployment Guide

**Deploy DNALang tokenomics to live blockchain networks with real cryptocurrency integration**

## 🚀 Quick Production Deployment

### Prerequisites

1. **Private Key** - Ethereum wallet private key with funds for deployment
2. **Infura Account** - For blockchain connectivity (or other RPC provider)
3. **Server Access** - Ubuntu/Linux server with Node.js and Python 3
4. **Domain/SSL** - Optional but recommended for production

### 1. Setup Environment

```bash
# Clone and setup
git clone https://github.com/dnalang/ecosystem
cd ecosystem

# Set your private key and Infura ID
export DEPLOYER_PRIVATE_KEY="your_private_key_here"
export INFURA_PROJECT_ID="your_infura_project_id"
export ETHERSCAN_API_KEY="your_etherscan_api_key"  # Optional for verification
```

### 2. Choose Network

**Testnet (Recommended for testing)**
```bash
export NETWORK=sepolia
```

**Mainnet (Live deployment)**
```bash
export NETWORK=mainnet
```

### 3. Deploy to Production

**Full deployment (contracts + services)**
```bash
./deploy_production.sh
```

**Step-by-step deployment**
```bash
# 1. Create configuration only
./deploy_production.sh --config-only

# 2. Edit .env.production with your values
nano .env.production

# 3. Deploy smart contracts
./deploy_production.sh --deploy-only

# 4. Start production services
./deploy_production.sh --services-only
```

## 🏗️ Production Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Live Blockchain│    │  Production      │    │   Monitoring    │
│   (Sepolia/Main) │◄──►│  Network Service │◄──►│   Dashboard     │
└─────────────────┘    └──────────────────┘    └─────────────────┘
         │                        │                        │
         ▼                        ▼                        ▼
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Smart         │    │   WebSocket      │    │   HTTP API      │
│   Contracts     │    │   Real-time      │    │   REST          │
└─────────────────┘    └──────────────────┘    └─────────────────┘
```

## 💰 Live Tokenomics Features

### Smart Contracts Deployed

**DNALang Token (DNA)**
- **Network**: Ethereum Sepolia/Mainnet
- **Supply**: 100,000,000 DNA initial supply
- **Max Supply**: 1,000,000,000 DNA
- **Features**: Staking, evolution rewards, governance voting

**Staking Contract**
- **Base APY**: 5% annual rewards
- **Evolution Multipliers**: Up to 5x rewards for high-level organisms
- **Lock Bonuses**: 20% extra for locked staking
- **Real-time**: Live reward calculations on blockchain

**Network Registry**
- **Node Staking**: 10,000 DNA minimum to run network node
- **Reputation System**: On-chain evolution level tracking
- **Rewards**: Additional DNA for network participation

### Production Endpoints

**Blockchain Integration**
- **Sepolia Testnet**: `https://sepolia.infura.io/v3/YOUR_PROJECT_ID`
- **Ethereum Mainnet**: `https://mainnet.infura.io/v3/YOUR_PROJECT_ID`
- **Contract Verification**: Etherscan integration

**Network Services**
- **WebSocket API**: `ws://your-server:8765` - Real-time updates
- **REST API**: `http://your-server:8080` - Network status and metrics
- **Dashboard**: `http://your-server:3000` - Live monitoring interface

## ⚙️ Production Configuration

### Environment Variables

```bash
# Required for deployment
DEPLOYER_PRIVATE_KEY=your_ethereum_private_key
INFURA_PROJECT_ID=your_infura_project_id
NETWORK=sepolia  # or mainnet

# Optional but recommended
ETHERSCAN_API_KEY=your_etherscan_api_key
NODE_PRIVATE_KEY=separate_key_for_node_operations
```

### Server Requirements

**Minimum Specifications**
- **CPU**: 2 cores
- **RAM**: 4 GB
- **Storage**: 20 GB SSD
- **Network**: 100 Mbps bandwidth
- **OS**: Ubuntu 20.04+ / CentOS 8+

**Recommended Specifications**
- **CPU**: 4+ cores  
- **RAM**: 8+ GB
- **Storage**: 50+ GB SSD
- **Network**: 1 Gbps bandwidth
- **Backup**: Daily blockchain state snapshots

### Firewall Configuration

```bash
# Allow required ports
sudo ufw allow 22/tcp    # SSH
sudo ufw allow 80/tcp    # HTTP
sudo ufw allow 443/tcp   # HTTPS
sudo ufw allow 3000/tcp  # Dashboard
sudo ufw allow 8080/tcp  # API
sudo ufw allow 8765/tcp  # WebSocket
sudo ufw enable
```

## 🔧 Production Management

### Service Management

**Using systemd (recommended)**
```bash
# Install services
sudo cp *.service /etc/systemd/system/
sudo systemctl daemon-reload

# Enable auto-start
sudo systemctl enable dnalang-network dnalang-dashboard

# Start services
sudo systemctl start dnalang-network dnalang-dashboard

# Check status
sudo systemctl status dnalang-network
sudo systemctl status dnalang-dashboard

# View logs
sudo journalctl -u dnalang-network -f
sudo journalctl -u dnalang-dashboard -f
```

**Manual Process Management**
```bash
# Check running processes
ps aux | grep dnalang

# Stop services
sudo pkill -f production-network.py
sudo pkill -f production-dashboard.py

# Restart services
./deploy_production.sh --services-only
```

### Monitoring & Alerts

**Health Check Endpoints**
```bash
# Network service health
curl http://localhost:8080/api/status

# Dashboard availability  
curl http://localhost:3000/_stcore/health

# WebSocket connectivity
wscat -c ws://localhost:8765
```

**Log Monitoring**
```bash
# Network service logs
tail -f /var/log/dnalang-network.log

# Dashboard logs
tail -f /var/log/dnalang-dashboard.log

# System resource usage
htop
iostat -x 1
```

## 🔐 Security Best Practices

### Private Key Security

**Never expose private keys in:**
- Environment variables on shared systems
- Log files or console output
- Version control repositories
- Unencrypted configuration files

**Recommended approaches:**
- Use hardware wallets for mainnet deployments
- Store keys in encrypted key management systems
- Use separate keys for deployment vs node operations
- Regular key rotation for node operations

### Network Security

**SSL/TLS Configuration**
```bash
# Install Nginx reverse proxy
sudo apt install nginx certbot python3-certbot-nginx

# Configure SSL
sudo certbot --nginx -d your-domain.com

# Nginx configuration example
server {
    listen 443 ssl;
    server_name your-domain.com;
    
    location /api/ {
        proxy_pass http://localhost:8080/;
    }
    
    location /ws/ {
        proxy_pass http://localhost:8765/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
    
    location / {
        proxy_pass http://localhost:3000/;
    }
}
```

### Rate Limiting

**API Protection**
```python
# Add to production-network.py
from aiohttp_session import setup
from aiohttp_session.cookie_storage import EncryptedCookieStorage
import aiohttp_session_flash

# Rate limiting middleware
async def rate_limit_middleware(request, handler):
    # Implement rate limiting logic
    return await handler(request)
```

## 📊 Production Monitoring

### Key Metrics to Track

**Blockchain Metrics**
- Contract transaction success rate
- Gas usage and costs
- Block confirmation times
- Network congestion levels

**Application Metrics**
- API response times and error rates
- WebSocket connection counts
- Dashboard load times
- Evolution update frequency

**Infrastructure Metrics**  
- Server CPU, memory, disk usage
- Network bandwidth utilization
- Service uptime and availability
- Database connection health

### Alerting Setup

**Critical Alerts**
- Service downtime (immediate)
- Smart contract failures (immediate)
- High error rates (within 5 minutes)
- Blockchain disconnection (within 1 minute)

**Warning Alerts**
- High resource usage (15-minute threshold)
- Slow response times (10-minute threshold)
- Low peer connectivity (30-minute threshold)

### Performance Optimization

**Caching Strategy**
```python
# Redis caching for frequently accessed data
import redis
import json

redis_client = redis.Redis(host='localhost', port=6379, db=0)

async def cached_token_metrics():
    cached = redis_client.get('token_metrics')
    if cached:
        return json.loads(cached)
    
    # Fetch fresh data
    metrics = await fetch_blockchain_metrics()
    redis_client.setex('token_metrics', 30, json.dumps(metrics))
    return metrics
```

**Database Optimization**
- Connection pooling for blockchain RPC calls
- Async/await for all I/O operations
- Proper indexing for evolution data queries
- Regular database maintenance and optimization

## 🚀 Scaling for Growth

### Horizontal Scaling

**Load Balancer Setup**
```nginx
upstream dnalang_api {
    server 10.0.1.10:8080;
    server 10.0.1.11:8080;
    server 10.0.1.12:8080;
}

server {
    listen 80;
    location /api/ {
        proxy_pass http://dnalang_api;
    }
}
```

**Multi-Node Network**
- Deploy network nodes across multiple servers
- Implement mesh networking for redundancy
- Use container orchestration (Docker Swarm/Kubernetes)
- Database replication for evolution data

### Vertical Scaling

**Performance Upgrades**
- Increase server specifications as needed
- Optimize database queries and caching
- Use CDN for static dashboard assets
- Implement application-level caching

## 💸 Cost Management

### Blockchain Costs

**Gas Optimization**
- Batch multiple operations in single transactions
- Use optimal gas prices based on network conditions
- Implement gas price prediction algorithms
- Consider Layer 2 solutions for high-frequency operations

**Infura/RPC Costs**
- Monitor API usage and implement caching
- Use multiple RPC providers for redundancy
- Implement request queuing to manage rate limits
- Consider running your own Ethereum node for heavy usage

### Infrastructure Costs

**Cloud Optimization**
- Use spot instances for non-critical components
- Implement auto-scaling based on usage
- Regular review of resource utilization
- Use reserved instances for predictable workloads

## 🔄 Deployment Updates

### Rolling Updates

**Smart Contract Updates**
```bash
# Deploy new contract version
./deploy_production.sh --deploy-only

# Update service configuration
nano .env.production

# Restart services with zero downtime
sudo systemctl reload dnalang-network
```

**Service Updates**
```bash
# Pull latest code
git pull origin main

# Update dependencies
pip3 install -r requirements.txt --upgrade

# Restart services
sudo systemctl restart dnalang-network dnalang-dashboard
```

### Rollback Procedures

**Service Rollback**
```bash
# Rollback to previous git version
git reset --hard HEAD~1

# Restart services
sudo systemctl restart dnalang-network dnalang-dashboard
```

**Contract Rollback**
- Smart contracts are immutable once deployed
- Implement pausable functionality for emergency stops
- Use proxy patterns for upgradeable contracts
- Maintain emergency contact addresses for critical fixes

## 📈 Success Metrics

### Technical KPIs
- **Uptime**: >99.9% service availability
- **Response Time**: <200ms API response time
- **Error Rate**: <0.1% transaction failure rate
- **Scalability**: Handle 1000+ concurrent connections

### Business KPIs
- **Active Users**: Growing daily/monthly active users
- **Token Holders**: Increasing number of DNA token holders
- **Transaction Volume**: Growing on-chain transaction volume
- **Network Growth**: Increasing number of network nodes

## 🤝 Support & Maintenance

### Regular Maintenance Tasks

**Daily**
- Monitor service health and logs
- Check blockchain connection status
- Review error rates and performance metrics

**Weekly**
- Update system packages and security patches
- Review and optimize database performance
- Backup configuration and evolution data
- Test disaster recovery procedures

**Monthly**
- Review and update security configurations
- Analyze cost and usage trends
- Plan capacity upgrades based on growth
- Update documentation and runbooks

### Emergency Procedures

**Service Outage**
1. Check service status and logs
2. Restart affected services
3. Escalate to on-call engineer if needed
4. Communicate status to users via status page

**Security Incident**
1. Immediately assess scope and impact
2. Isolate affected systems if necessary
3. Implement emergency fixes or rollbacks
4. Document incident and lessons learned

---

## 🎯 Go Live Checklist

### Pre-deployment
- [ ] Private keys secured and backed up
- [ ] Infura/RPC provider configured and tested
- [ ] Server provisioned with proper specifications
- [ ] SSL certificates configured
- [ ] Firewall rules configured
- [ ] Monitoring and alerting setup

### Deployment
- [ ] Smart contracts deployed and verified
- [ ] Production services started and healthy
- [ ] Dashboard accessible and functional
- [ ] WebSocket connections working
- [ ] API endpoints responding correctly

### Post-deployment
- [ ] Full integration testing completed
- [ ] Performance benchmarks met
- [ ] Security scan passed
- [ ] Backup procedures verified
- [ ] Team trained on operations procedures
- [ ] Documentation updated

**🧬 Congratulations! DNALang is now running in production with real blockchain integration!**

For support, monitoring, or questions about your production deployment, contact the DNALang team or refer to the operational runbooks.