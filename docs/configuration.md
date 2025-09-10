# Configuration Guide

## Environment Variables

### ARI Application
```bash
export REDIS_URL="redis://localhost:6379"
export EXTERNAL_API_URL="https://172.31.25.253:8001/int/call_stats"
```

### Audio Socket Server
```bash
export CHANNEL_ID="default_channel"
export ASTERISK_HOST="172.31.91.15"
export CUSTOM_WS_URL="wss://172.31.25.253:8001/int/run_live/"
export CUSTOM_CONTROL_WS_URL="wss://172.31.25.253:8001/int/events/"
```

### Campaign Manager
```bash
export AWS_REGION="us-east-1"
export SQS_QUEUE_URL="https://sqs.us-east-1.amazonaws.com/816069168649/CampaignJobQueue"
```

### S3 Upload Service
```bash
export RECORDING_DIR="/var/spool/asterisk/monitor"
export AWS_BUCKET="legitsigma-recordings"
export AWS_PATH="recordings"
export LOG_FILE="/home/ubuntu/s3_upload.log"
```

## Asterisk Configuration

### ARI Configuration (`/etc/asterisk/ari.conf`)
```ini
[general]
enabled = yes
pretty = yes

[ari_user]
type = user
read_only = no
password = strongpassword123
```

### Manager Configuration (`/etc/asterisk/manager.conf`)
```ini
[general]
enabled = yes
port = 5038
bindaddr = 0.0.0.0

[monitorapp]
secret = monitorpass
read = all
write = all
```

### PJSIP Transport Configuration
```ini
[transport-udp]
type=transport
protocol=udp
bind=0.0.0.0
domain=52.1.63.209
external_signaling_address=52.1.63.209
external_media_address=52.1.63.209
```

### SIP Extensions
```ini
[200]
type=endpoint
context=default
disallow=all
allow=ulaw
auth=200
aors=200
direct_media=no

[200]
type=auth
auth_type=userpass
password=pass200
username=200

[200]
type=aor
max_contacts=4
```

## Redis Configuration

### Connection Settings
- **Host**: localhost
- **Port**: 6379
- **Database**: 0 (default)
- **TTL**: 3600 seconds (1 hour) for call data

### Key Patterns
- `calls:{callId}`: Call metadata indexed by call ID
- `calls:{channelId}`: Call metadata indexed by channel ID
- `executed:{taskId}`: Campaign task deduplication

## AWS Configuration

### Required Services
- **SQS**: Campaign job queue
- **DynamoDB**: Job status tracking
- **S3**: Call recording storage

### IAM Permissions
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
      "Resource": "arn:aws:sqs:us-east-1:816069168649:CampaignJobQueue"
    },
    {
      "Effect": "Allow", 
      "Action": [
        "dynamodb:UpdateItem"
      ],
      "Resource": "arn:aws:dynamodb:us-east-1:816069168649:table/Campaign_Jobs"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::legitsigma-recordings/*"
    }
  ]
}
```

## Network Configuration

### Required Ports
- **5060**: SIP signaling (TCP/UDP)
- **10000-20000**: RTP media ports
- **5038**: Asterisk Manager Interface
- **8088**: Asterisk REST Interface
- **9092**: AudioSocket server
- **3000**: Socket Data Collector API
- **6379**: Redis server

### Firewall Rules
```bash
# SIP signaling
sudo ufw allow 5060/tcp
sudo ufw allow 5060/udp

# RTP media
sudo ufw allow 10000:20000/udp

# Application ports
sudo ufw allow 8088/tcp
sudo ufw allow 9092/tcp
sudo ufw allow 3000/tcp
```

## Service Configuration Files

### Environment File Template
Create `.env` files for each service:

```bash
# ari_app/.env
REDIS_URL=redis://localhost:6379
EXTERNAL_API_URL=https://172.31.25.253:8001/int/call_stats

# audioSocket-fonoster/.env
CHANNEL_ID=default_channel
ASTERISK_HOST=172.31.91.15
CUSTOM_WS_URL=wss://172.31.25.253:8001/int/run_live/
CUSTOM_CONTROL_WS_URL=wss://172.31.25.253:8001/int/events/

# campaignManager/.env
AWS_REGION=us-east-1
SQS_QUEUE_URL=https://sqs.us-east-1.amazonaws.com/816069168649/CampaignJobQueue

# socketDataCollector/.env
REDIS_URL=redis://localhost:6379
PORT=3000
```

## SSL/TLS Configuration

### WebSocket Connections
For production environments, ensure WebSocket URLs use `wss://` protocol with valid SSL certificates.

### API Endpoints
Configure HTTPS for external API integrations with proper certificate validation.