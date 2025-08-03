# DNAlang Admin Security Package - Deployment Guide

**Classification:** FOR AUTHORIZED USE ONLY  
**Contractor:** Agile Defense Systems (CAGE: 9HUP5)  
**Version:** 1.0.0  
**Date:** July 30, 2025

## Overview

This deployment guide provides comprehensive instructions for setting up and deploying the DNAlang Admin Security Package in a federal defense contractor environment. The package includes quantum-enhanced authentication, advanced encryption, zero-trust access control, and comprehensive audit capabilities.

## System Requirements

### Minimum Hardware Requirements
- **CPU:** 8 cores (x64 or ARM64), 3.0 GHz
- **RAM:** 32 GB minimum, 64 GB recommended
- **Storage:** 500 GB NVMe SSD (encrypted)
- **Network:** 1 Gbps dedicated connection
- **Security:** Hardware Security Module (HSM) support

### Software Requirements
- **OS:** Ubuntu 22.04 LTS (hardened) or RHEL 9
- **Node.js:** 18.0.0 or higher
- **Docker:** 24.0.0 or higher (optional)
- **Kubernetes:** 1.28+ (for cluster deployment)
- **PostgreSQL:** 15+ (for audit storage)
- **Redis:** 7.0+ (for session management)

### Security Requirements
- **TLS:** 1.3 minimum
- **Certificates:** Valid X.509 certificates
- **Firewall:** Network segmentation configured
- **Monitoring:** SIEM integration required
- **Backup:** Encrypted backup system

## Pre-Deployment Checklist

### Security Hardening
- [ ] Operating system hardened per STIG guidelines
- [ ] Network segmentation implemented
- [ ] Firewall rules configured (ports 8443, 443 only)
- [ ] SELinux/AppArmor enabled and configured
- [ ] Log forwarding to SIEM configured
- [ ] Backup and recovery procedures tested
- [ ] Intrusion detection system active
- [ ] Certificate management system in place

### Access Control
- [ ] Administrative accounts created with MFA
- [ ] Role-based access control configured
- [ ] Service accounts with minimal privileges
- [ ] SSH key-based authentication only
- [ ] Sudo access restricted and logged
- [ ] Regular access reviews scheduled

### Compliance
- [ ] NIST 800-53 controls implemented
- [ ] FISMA compliance verified
- [ ] FEDRAMP documentation complete
- [ ] SOC 2 audit preparation
- [ ] Data classification implemented
- [ ] Privacy impact assessment completed

## Installation Steps

### 1. System Preparation

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install required packages
sudo apt install -y nodejs npm postgresql-client redis-tools \
  openssl curl wget git build-essential

# Create application user
sudo useradd -m -s /bin/bash dnalang
sudo usermod -aG sudo dnalang

# Create directory structure
sudo mkdir -p /opt/dnalang-admin
sudo mkdir -p /var/log/dnalang
sudo mkdir -p /etc/ssl/dnalang
sudo chown -R dnalang:dnalang /opt/dnalang-admin
sudo chown -R dnalang:dnalang /var/log/dnalang
```

### 2. SSL Certificate Setup

```bash
# Generate private key (4096-bit RSA)
sudo openssl genrsa -out /etc/ssl/dnalang/dnalang-admin.key 4096

# Generate certificate signing request
sudo openssl req -new -key /etc/ssl/dnalang/dnalang-admin.key \
  -out /etc/ssl/dnalang/dnalang-admin.csr \
  -subj "/C=US/ST=State/L=City/O=Agile Defense Systems/OU=IT/CN=admin.dnalang.dev"

# Generate self-signed certificate (for development)
sudo openssl x509 -req -days 365 \
  -in /etc/ssl/dnalang/dnalang-admin.csr \
  -signkey /etc/ssl/dnalang/dnalang-admin.key \
  -out /etc/ssl/dnalang/dnalang-admin.crt

# Set proper permissions
sudo chmod 600 /etc/ssl/dnalang/dnalang-admin.key
sudo chmod 644 /etc/ssl/dnalang/dnalang-admin.crt
sudo chown root:root /etc/ssl/dnalang/*
```

### 3. Application Deployment

```bash
# Switch to application user
sudo su - dnalang

# Clone or copy application files
cd /opt/dnalang-admin
cp /home/enki/dnalang-admin-security-package.dna .
cp /home/enki/dnalang-admin-api-server.js .
cp /home/enki/dnalang-admin-client-library.js .
cp /home/enki/dnalang-admin-package.json package.json

# Install dependencies
npm install

# Install security scanning tools
npm install -g snyk audit-ci
```

### 4. Environment Configuration

Create `/opt/dnalang-admin/.env`:

```env
# Server Configuration
NODE_ENV=production
PORT=8443
LOG_LEVEL=info
MAX_CONNECTIONS=1000

# Security Configuration
JWT_SECRET=<GENERATE_64_BYTE_RANDOM_STRING>
SESSION_TIMEOUT=1800000
MAX_FAILED_ATTEMPTS=3
LOCKOUT_DURATION=900000

# Quantum Configuration
QUANTUM_ENABLED=true
QUANTUM_BACKEND=simulator
QUANTUM_MAX_QUBITS=50

# Database Configuration
DB_HOST=localhost
DB_PORT=5432
DB_NAME=dnalang_admin
DB_USER=dnalang_admin
DB_PASSWORD=<SECURE_PASSWORD>
DB_SSL=true

# Redis Configuration
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=<SECURE_PASSWORD>
REDIS_TLS=true

# SSL Configuration
SSL_KEY_PATH=/etc/ssl/dnalang/dnalang-admin.key
SSL_CERT_PATH=/etc/ssl/dnalang/dnalang-admin.crt
SSL_CA_PATH=/etc/ssl/dnalang/ca-chain.crt

# Compliance Configuration
CLASSIFICATION=SECRET
CAGE_CODE=9HUP5
CONTRACTOR=Agile Defense Systems
AUDIT_ENABLED=true
COMPLIANCE_MODE=true

# Monitoring Configuration
SIEM_ENDPOINT=https://siem.company.com/api/logs
METRICS_ENDPOINT=https://metrics.company.com/api/metrics
HEALTH_CHECK_INTERVAL=30000

# Rate Limiting
AUTH_RATE_LIMIT=5
API_RATE_LIMIT=100
CRYPTO_RATE_LIMIT=10

# Allowed Origins (comma-separated)
ALLOWED_ORIGINS=https://admin.dnalang.dev,https://console.agile-defense.com
```

### 5. Database Setup

```bash
# Connect to PostgreSQL as superuser
sudo -u postgres psql

-- Create database and user
CREATE DATABASE dnalang_admin;
CREATE USER dnalang_admin WITH ENCRYPTED PASSWORD '<SECURE_PASSWORD>';
GRANT ALL PRIVILEGES ON DATABASE dnalang_admin TO dnalang_admin;

-- Enable required extensions
\c dnalang_admin
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

-- Create audit table
CREATE TABLE security_audit (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    event_type VARCHAR(100) NOT NULL,
    user_id VARCHAR(100),
    classification VARCHAR(20) NOT NULL,
    event_data JSONB NOT NULL,
    timestamp TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    request_id VARCHAR(100),
    ip_address INET,
    user_agent TEXT,
    quantum_hash VARCHAR(128),
    blockchain_proof TEXT
);

-- Create indexes
CREATE INDEX idx_security_audit_timestamp ON security_audit(timestamp);
CREATE INDEX idx_security_audit_user_id ON security_audit(user_id);
CREATE INDEX idx_security_audit_event_type ON security_audit(event_type);
CREATE INDEX idx_security_audit_classification ON security_audit(classification);

-- Create users table
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    username VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    roles TEXT[] NOT NULL DEFAULT '{}',
    clearance_level VARCHAR(20) NOT NULL DEFAULT 'CONFIDENTIAL',
    biometric_templates JSONB DEFAULT '{}',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    last_login TIMESTAMP WITH TIME ZONE,
    failed_attempts INTEGER DEFAULT 0,
    locked_until TIMESTAMP WITH TIME ZONE,
    active BOOLEAN DEFAULT true
);

-- Create sessions table
CREATE TABLE sessions (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID REFERENCES users(id),
    session_token VARCHAR(512) NOT NULL,
    quantum_token VARCHAR(512) NOT NULL,
    trust_score DECIMAL(3,2) NOT NULL DEFAULT 1.0,
    ip_address INET,
    user_agent TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    expires_at TIMESTAMP WITH TIME ZONE NOT NULL,
    last_activity TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    active BOOLEAN DEFAULT true
);

-- Set permissions
GRANT ALL ON ALL TABLES IN SCHEMA public TO dnalang_admin;
GRANT ALL ON ALL SEQUENCES IN SCHEMA public TO dnalang_admin;
```

### 6. Systemd Service Configuration

Create `/etc/systemd/system/dnalang-admin.service`:

```ini
[Unit]
Description=DNAlang Admin Security Server
Documentation=https://docs.agile-defense.com/dnalang-admin
After=network.target postgresql.service redis.service
Wants=postgresql.service redis.service

[Service]
Type=simple
User=dnalang
Group=dnalang
WorkingDirectory=/opt/dnalang-admin
Environment=NODE_ENV=production
EnvironmentFile=/opt/dnalang-admin/.env
ExecStart=/usr/bin/node dnalang-admin-api-server.js
ExecReload=/bin/kill -USR1 $MAINPID
Restart=always
RestartSec=10
StandardOutput=journal
StandardError=journal
SyslogIdentifier=dnalang-admin

# Security settings
NoNewPrivileges=true
PrivateTmp=true
PrivateDevices=true
ProtectHome=true
ProtectSystem=strict
ReadWritePaths=/opt/dnalang-admin /var/log/dnalang
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
AmbientCapabilities=CAP_NET_BIND_SERVICE

# Resource limits
LimitNOFILE=65536
LimitNPROC=4096
MemoryLimit=2G
CPUQuota=200%

[Install]
WantedBy=multi-user.target
```

### 7. Log Rotation Configuration

Create `/etc/logrotate.d/dnalang-admin`:

```
/var/log/dnalang/*.log {
    daily
    rotate 90
    compress
    delaycompress
    missingok
    notifempty
    create 644 dnalang dnalang
    postrotate
        systemctl reload dnalang-admin
    endscript
}
```

### 8. Firewall Configuration

```bash
# UFW configuration
sudo ufw --force reset
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Allow SSH (change port if needed)
sudo ufw allow 22/tcp

# Allow HTTPS for admin interface
sudo ufw allow 8443/tcp comment 'DNAlang Admin HTTPS'

# Allow from specific management networks only
sudo ufw allow from 10.0.0.0/8 to any port 8443 comment 'Internal management network'
sudo ufw allow from 192.168.0.0/16 to any port 8443 comment 'Private networks'

# Enable firewall
sudo ufw --force enable

# Verify rules
sudo ufw status verbose
```

## Testing and Validation

### 1. Security Tests

```bash
# Run security audit
npm run security:scan

# Test SSL configuration
openssl s_client -connect localhost:8443 -tls1_3

# Verify certificate
openssl x509 -in /etc/ssl/dnalang/dnalang-admin.crt -text -noout

# Test authentication endpoints
curl -k -X POST https://localhost:8443/api/v1/auth/quantum-login \
  -H "Content-Type: application/json" \
  -d '{"username":"test","password":"test"}'
```

### 2. Performance Tests

```bash
# Load testing with Apache Bench
ab -n 1000 -c 10 -k https://localhost:8443/health

# Memory and CPU monitoring
top -p $(pgrep -f dnalang-admin)
vmstat 1 10
```

### 3. Compliance Verification

```bash
# Verify log permissions
ls -la /var/log/dnalang/

# Check service security settings
systemctl show dnalang-admin | grep -E "(NoNewPrivileges|PrivateTmp|ProtectSystem)"

# Verify database encryption
sudo -u postgres psql -d dnalang_admin -c "SELECT * FROM pg_stat_ssl;"
```

## Monitoring and Maintenance

### Health Monitoring

```bash
# Check service status
systemctl status dnalang-admin

# View real-time logs
journalctl -u dnalang-admin -f

# Check application health
curl -k https://localhost:8443/health
```

### Security Monitoring

```bash
# Monitor failed authentication attempts
grep "AUTHENTICATION_FAILURE" /var/log/dnalang/admin-security-combined.log

# Check for security events
grep "SECURITY_ALERT" /var/log/dnalang/admin-security-combined.log

# Monitor resource usage
htop -p $(pgrep -f dnalang-admin)
```

### Backup Procedures

```bash
# Database backup
pg_dump -h localhost -U dnalang_admin dnalang_admin > \
  /backup/dnalang-admin-$(date +%Y%m%d).sql

# Certificate backup
tar -czf /backup/dnalang-certs-$(date +%Y%m%d).tar.gz /etc/ssl/dnalang/

# Configuration backup
tar -czf /backup/dnalang-config-$(date +%Y%m%d).tar.gz /opt/dnalang-admin/.env
```

## Production Deployment

### High Availability Setup

For production environments, deploy multiple instances behind a load balancer:

```bash
# Install HAProxy or NGINX for load balancing
sudo apt install haproxy

# Configure SSL termination at load balancer
# Deploy multiple instances on different servers
# Set up database clustering (PostgreSQL with streaming replication)
# Configure Redis clustering for session storage
```

### Container Deployment

```dockerfile
FROM node:18-alpine

# Security hardening
RUN addgroup -g 1001 -S nodejs && adduser -S nodejs -u 1001

WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production && npm cache clean --force

COPY . .
USER nodejs

EXPOSE 8443
CMD ["node", "dnalang-admin-api-server.js"]
```

### Kubernetes Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: dnalang-admin
  labels:
    app: dnalang-admin
    classification: secret
spec:
  replicas: 3
  selector:
    matchLabels:
      app: dnalang-admin
  template:
    metadata:
      labels:
        app: dnalang-admin
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1001
        fsGroup: 1001
      containers:
      - name: dnalang-admin
        image: dnalang-admin:1.0.0
        ports:
        - containerPort: 8443
          name: https
        env:
        - name: NODE_ENV
          value: "production"
        resources:
          requests:
            memory: "1Gi"
            cpu: "500m"
          limits:
            memory: "2Gi"
            cpu: "1000m"
        securityContext:
          allowPrivilegeEscalation: false
          capabilities:
            drop:
            - ALL
          readOnlyRootFilesystem: true
        livenessProbe:
          httpGet:
            path: /health
            port: 8443
            scheme: HTTPS
          initialDelaySeconds: 30
          periodSeconds: 30
        readinessProbe:
          httpGet:
            path: /health
            port: 8443
            scheme: HTTPS
          initialDelaySeconds: 5
          periodSeconds: 5
```

## Troubleshooting

### Common Issues

1. **Certificate errors:**
   - Verify certificate paths in .env file
   - Check certificate validity: `openssl x509 -in cert.crt -text -noout`
   - Ensure proper permissions on certificate files

2. **Database connection issues:**
   - Verify PostgreSQL is running: `systemctl status postgresql`
   - Check database credentials in .env file
   - Test connection: `psql -h localhost -U dnalang_admin -d dnalang_admin`

3. **Authentication failures:**
   - Check JWT secret configuration
   - Verify user exists in database
   - Review failed attempt lockout settings

4. **Performance issues:**
   - Monitor resource usage: `htop`, `iotop`
   - Check database query performance
   - Review rate limiting configuration

### Log Analysis

```bash
# Authentication logs
grep "AUTHENTICATION" /var/log/dnalang/admin-security-combined.log | tail -50

# Error logs
grep "ERROR" /var/log/dnalang/admin-security-error.log | tail -20

# Performance logs
grep "PERFORMANCE" /var/log/dnalang/admin-security-combined.log | tail -30
```

## Security Considerations

### Network Security
- Deploy behind WAF (Web Application Firewall)
- Use network segmentation and VLANs
- Implement DDoS protection
- Monitor network traffic for anomalies

### Data Protection
- Encrypt all data at rest and in transit
- Implement proper key management
- Regular security assessments
- Data retention and disposal policies

### Access Control
- Implement principle of least privilege
- Regular access reviews and audits
- Multi-factor authentication mandatory
- Biometric authentication for high-security operations

### Compliance
- Regular compliance audits
- Continuous monitoring and alerting
- Incident response procedures
- Documentation and evidence collection

## Support and Maintenance

### Vendor Support
- **Primary Contact:** Agile Defense Systems
- **Email:** support@agile-defense.com
- **Phone:** [CLASSIFIED]
- **CAGE Code:** 9HUP5

### Maintenance Schedule
- **Security updates:** Within 24 hours of release
- **System maintenance:** Monthly during approved windows
- **Certificate renewal:** 30 days before expiration
- **Backup verification:** Weekly
- **Security audits:** Quarterly

### Documentation
- [System Architecture](./docs/architecture.md)
- [API Documentation](./docs/api.md)
- [Security Procedures](./docs/security.md)
- [Incident Response](./docs/incident-response.md)

---

**Classification:** FOR AUTHORIZED USE ONLY  
**Document Version:** 1.0.0  
**Last Updated:** July 30, 2025  
**Next Review:** October 30, 2025