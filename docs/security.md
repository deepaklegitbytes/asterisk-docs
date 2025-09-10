# Security Guide

## Authentication & Access Control

### SIP Extension Security

**Change Default Passwords:**
```ini
# In pjsip.conf
[200]
type=auth
auth_type=userpass
password=STRONG_PASSWORD_HERE  # Change from default
username=200
```

**Strong Password Requirements:**
- Minimum 12 characters
- Mix of uppercase, lowercase, numbers, symbols
- Avoid dictionary words
- Unique per extension

### ARI & AMI Credentials

**ARI Configuration (`/etc/asterisk/ari.conf`):**
```ini
[ari_user]
type = user
read_only = no
password = COMPLEX_PASSWORD_123!  # Change from default
```

**AMI Configuration (`/etc/asterisk/manager.conf`):**
```ini
[monitorapp]
secret = SECURE_AMI_PASSWORD_456!  # Change from default
read = all
write = all
```

## Network Security

### Firewall Configuration

**Required Ports:**
```bash
# SIP signaling
sudo ufw allow 5060/tcp
sudo ufw allow 5060/udp

# RTP media (adjust range as needed)
sudo ufw allow 10000:20000/udp

# Application services (restrict to specific IPs)
sudo ufw allow from 172.31.0.0/16 to any port 8088  # ARI
sudo ufw allow from 172.31.0.0/16 to any port 5038  # AMI
sudo ufw allow from 172.31.0.0/16 to any port 9092  # AudioSocket
sudo ufw allow from 172.31.0.0/16 to any port 3000  # API

# Redis (local only)
sudo ufw deny 6379
```

**Block Unnecessary Services:**
```bash
# Disable unused Asterisk modules
sudo asterisk -rx "module unload chan_iax2.so"
sudo asterisk -rx "module unload chan_dahdi.so"
```

### TLS/SSL Configuration

**Enable PJSIP TLS:**
```ini
[transport-tls]
type=transport
protocol=tls
bind=0.0.0.0:5061
cert_file=/etc/asterisk/keys/asterisk.crt
priv_key_file=/etc/asterisk/keys/asterisk.key
```

**WebSocket Security:**
- Use `wss://` instead of `ws://` for all WebSocket connections
- Verify SSL certificates in production
- Implement certificate pinning where possible

## AWS Security

### IAM Best Practices

**Principle of Least Privilege:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage"
      ],
      "Resource": "arn:aws:sqs:us-east-1:ACCOUNT:CampaignJobQueue"
    },
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:UpdateItem"
      ],
      "Resource": "arn:aws:dynamodb:us-east-1:ACCOUNT:table/Campaign_Jobs",
      "Condition": {
        "ForAllValues:StringEquals": {
          "dynamodb:Attributes": ["completed"]
        }
      }
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::legitsigma-recordings/recordings/*"
    }
  ]
}
```

**S3 Bucket Security:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::legitsigma-recordings",
        "arn:aws:s3:::legitsigma-recordings/*"
      ],
      "Condition": {
        "Bool": {
          "aws:SecureTransport": "false"
        }
      }
    }
  ]
}
```

### Credential Management

**Environment Variables:**
```bash
# Use AWS IAM roles instead of access keys when possible
# If using access keys, store in secure environment files

# Restrict file permissions
chmod 600 /path/to/.env
chown root:root /path/to/.env
```

**Secrets Rotation:**
- Rotate AWS access keys every 90 days
- Rotate SIP passwords every 180 days
- Rotate database passwords every 90 days

## Data Protection

### Call Recording Security

**Encryption at Rest:**
```bash
# Enable S3 server-side encryption
aws s3api put-bucket-encryption \
  --bucket legitsigma-recordings \
  --server-side-encryption-configuration '{
    "Rules": [{
      "ApplyServerSideEncryptionByDefault": {
        "SSEAlgorithm": "AES256"
      }
    }]
  }'
```

**Local File Protection:**
```bash
# Secure recording directory
sudo chmod 750 /var/spool/asterisk/monitor
sudo chown asterisk:asterisk /var/spool/asterisk/monitor

# Set umask for new files
echo "umask 027" >> /etc/asterisk/asterisk.conf
```

### Redis Security

**Authentication:**
```bash
# Enable Redis authentication
echo "requirepass STRONG_REDIS_PASSWORD" >> /etc/redis/redis.conf

# Restart Redis
sudo systemctl restart redis-server
```

**Network Binding:**
```bash
# Bind to localhost only
echo "bind 127.0.0.1" >> /etc/redis/redis.conf
```

**Disable Dangerous Commands:**
```bash
# Add to redis.conf
rename-command FLUSHDB ""
rename-command FLUSHALL ""
rename-command KEYS ""
rename-command CONFIG ""
```

## Application Security

### Input Validation

**SIP Header Validation:**
```javascript
// In audioSocket server
const validatePhoneNumber = (number) => {
  return /^\+?[1-9]\d{1,14}$/.test(number);
};

const sanitizeInput = (input) => {
  return input.replace(/[^a-zA-Z0-9+\-]/g, '');
};
```

**API Input Sanitization:**
```javascript
// In socketDataCollector
app.use((req, res, next) => {
  // Validate and sanitize all inputs
  if (req.body.callId && !/^[a-f0-9\-]{36}$/.test(req.body.callId)) {
    return res.status(400).json({ error: 'Invalid callId format' });
  }
  next();
});
```

### Rate Limiting

**API Rate Limiting:**
```javascript
const rateLimit = require('express-rate-limit');

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // limit each IP to 100 requests per windowMs
  message: 'Too many requests from this IP'
});

app.use('/calls', limiter);
```

**SIP Rate Limiting:**
```ini
# In pjsip.conf
[global]
max_initial_qualify_time=4
contact_expiration_check_interval=30
```

## Monitoring & Logging

### Security Event Logging

**Asterisk Security Events:**
```ini
# In logger.conf
[logfiles]
security => security,verbose(4)
```

**Failed Authentication Monitoring:**
```bash
# Monitor failed SIP registrations
tail -f /var/log/asterisk/security | grep "Failed"

# Set up log rotation
sudo logrotate -f /etc/logrotate.d/asterisk
```

### Intrusion Detection

**Fail2ban Configuration:**
```ini
# /etc/fail2ban/jail.local
[asterisk]
enabled = true
port = 5060,5061
protocol = udp
filter = asterisk
logpath = /var/log/asterisk/security
maxretry = 3
bantime = 3600
```

**Fail2ban Filter:**
```ini
# /etc/fail2ban/filter.d/asterisk.conf
[Definition]
failregex = NOTICE.* .*: Registration from '.*' failed for '<HOST>:.*' - Wrong password
            NOTICE.* .*: Registration from '.*' failed for '<HOST>:.*' - No matching peer found
            NOTICE.* .*: Registration from '.*' failed for '<HOST>:.*' - Username/auth name mismatch
            NOTICE.* .*: Registration from '.*' failed for '<HOST>:.*' - Device does not match ACL
            NOTICE.* .*: Registration from '.*' failed for '<HOST>:.*' - Peer is not supposed to register
            NOTICE.* .*: Call from '.*' \(<HOST>:.*\) to extension '.*' rejected because extension not found in context
```

## Compliance & Privacy

### Data Retention

**Call Recording Retention:**
```bash
# Set S3 lifecycle policy
aws s3api put-bucket-lifecycle-configuration \
  --bucket legitsigma-recordings \
  --lifecycle-configuration '{
    "Rules": [{
      "ID": "DeleteOldRecordings",
      "Status": "Enabled",
      "Filter": {"Prefix": "recordings/"},
      "Expiration": {"Days": 2555}
    }]
  }'
```

**Redis Data Expiration:**
```javascript
// Ensure TTL is set for all call data
await redisClient.set(key, JSON.stringify(callData), {
  EX: 3600 // 1 hour expiration
});
```

### GDPR Compliance

**Data Minimization:**
- Only collect necessary call metadata
- Implement data purging procedures
- Provide data export capabilities

**Right to Erasure:**
```bash
# Script to delete specific user data
#!/bin/bash
USER_PHONE="$1"
aws s3 rm s3://legitsigma-recordings/recordings/ --recursive --exclude "*" --include "*${USER_PHONE}*"
redis-cli del "calls:*${USER_PHONE}*"
```

## Security Checklist

### Pre-Production

- [ ] Change all default passwords
- [ ] Enable TLS for all external connections
- [ ] Configure firewall rules
- [ ] Set up fail2ban
- [ ] Enable S3 encryption
- [ ] Configure Redis authentication
- [ ] Implement rate limiting
- [ ] Set up security logging

### Regular Maintenance

- [ ] Review and rotate credentials quarterly
- [ ] Update system packages monthly
- [ ] Review firewall logs weekly
- [ ] Monitor failed authentication attempts
- [ ] Audit user access permissions
- [ ] Test backup and recovery procedures
- [ ] Review security logs for anomalies

### Incident Response

1. **Immediate Actions:**
   - Isolate affected systems
   - Change compromised credentials
   - Block malicious IP addresses

2. **Investigation:**
   - Analyze security logs
   - Identify attack vectors
   - Assess data exposure

3. **Recovery:**
   - Restore from clean backups
   - Apply security patches
   - Update security configurations

4. **Post-Incident:**
   - Document lessons learned
   - Update security procedures
   - Conduct security training