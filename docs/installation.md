# Installation Guide

## Prerequisites

- Ubuntu/Debian Linux system
- Asterisk 18+ with PJSIP support
- Node.js 18+ with ES modules support
- Redis server
- AWS CLI configured with appropriate permissions
- inotify-tools for file monitoring

## Step 1: Asterisk Configuration

```bash
# Copy configuration files
sudo cp asterisk-server/asterisk/* /etc/asterisk/

# Restart Asterisk
sudo systemctl restart asterisk
```

## Step 2: Node.js Services

Install dependencies for all services:

```bash
# ARI Application
cd asterisk-server/ari_app && npm install

# Audio Socket Server
cd ../audioSocket-fonoster && npm install

# Campaign Manager
cd ../campaignManager && npm install

# Socket Data Collector
cd ../socketDataCollector && npm install
```

## Step 3: Redis Setup

```bash
# Install and start Redis
sudo apt install redis-server
sudo systemctl start redis-server
sudo systemctl enable redis-server

# Verify Redis is running
redis-cli ping
```

## Step 4: AWS Configuration

```bash
# Configure AWS CLI
aws configure

# Verify S3 access
aws s3 ls s3://legitsigma-recordings/
```

## Step 5: S3 Upload Service

```bash
# Copy script to system path
sudo cp scripts/upload_to_s3.sh /usr/local/bin/
sudo chmod +x /usr/local/bin/upload_to_s3.sh

# Install systemd service
sudo cp scripts/asterisk-upload-s3.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable asterisk-upload-s3.service
sudo systemctl start asterisk-upload-s3.service
```

## Step 6: Verify Installation

```bash
# Check Asterisk status
sudo asterisk -rx "core show version"

# Check Redis connection
redis-cli ping

# Check S3 upload service
sudo systemctl status asterisk-upload-s3.service

# Verify Node.js services can start
cd asterisk-server/ari_app && npm start &
cd ../socketDataCollector && npm start &
```

## Post-Installation

1. Configure environment variables (see [Configuration](configuration.md))
2. Test SIP extensions registration
3. Verify audio streaming functionality
4. Test campaign manager with SQS

## Common Installation Issues

### Asterisk Module Loading
```bash
# If modules fail to load
sudo asterisk -rx "module reload"
```

### Permission Issues
```bash
# Fix recording directory permissions
sudo chown -R asterisk:asterisk /var/spool/asterisk/monitor
sudo chmod 755 /var/spool/asterisk/monitor
```

### Node.js Version Issues
```bash
# Install Node.js 18+
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs
```