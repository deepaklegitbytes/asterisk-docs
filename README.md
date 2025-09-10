# Tazzo-Asterisk Project

A comprehensive Asterisk-based telephony system with real-time audio processing, campaign management, and cloud integration capabilities.

## Overview

The Tazzo-Asterisk project is a sophisticated VoIP communication platform that integrates Asterisk PBX with modern web technologies, AI-powered audio processing, and cloud services. It supports both inbound and outbound call handling with real-time audio streaming, campaign management, and automated call recording with S3 storage.

## Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   SIP Clients   │◄──►│   Asterisk PBX   │◄──►│  External APIs  │
│  (Extensions)   │    │   (Core System)  │    │  (WebSocket)    │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │
                                ▼
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   ARI App       │◄──►│   Audio Socket   │◄──►│   Redis Cache   │
│ (Call Monitor)  │    │  (Audio Stream)  │    │ (Call Storage)  │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │
                                ▼
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│ Campaign Mgr    │◄──►│ Socket Collector │◄──►│   AWS S3        │
│ (Outbound)      │    │ (Call Data API)  │    │ (Recordings)    │
└─────────────────┘    └──────────────────┘    └─────────────────┘
```

## Components

### 1. Asterisk Server (`asterisk-server/`)

The core telephony system with comprehensive configuration files for handling SIP communications, call routing, and media processing.

#### Key Configuration Files:
- **`extensions.conf`**: Dialplan configuration for call routing
- **`pjsip.conf`**: SIP endpoint and transport configuration
- **`ari.conf`**: Asterisk REST Interface configuration

#### Supported Extensions:
- **200, 300, 400**: Internal SIP extensions
- **3000**: ARI application trigger
- **5001**: AudioSocket test extension
- **9999**: Outbound call routing

### 2. ARI Application (`ari_app/`)

Real-time call monitoring and event processing system using Asterisk Manager Interface (AMI).

**Features:**
- Call state tracking (new, ringing, answered, hangup)
- Redis-based call data storage
- External API integration for call statistics
- Event-driven architecture

**Dependencies:**
- `ari-client`: Asterisk REST Interface client
- `asterisk-manager`: AMI connection management
- `redis`: Call data caching
- `axios`: HTTP client for external APIs

### 3. Audio Socket Server (`audioSocket-fonoster/`)

High-performance audio streaming server that bridges Asterisk audio with external WebSocket services.

**Key Features:**
- Real-time PCM audio processing
- Audio format conversion (8kHz ↔ 16kHz ↔ 24kHz)
- WebSocket-based audio streaming
- Automatic gain control and RMS adjustment
- Dual WebSocket connections (audio + control)

**Audio Processing Pipeline:**
1. Receives audio from Asterisk (8kHz PCM)
2. Upsamples to 16kHz for external processing
3. Applies gain control for optimal audio levels
4. Streams to external WebSocket service
5. Receives processed audio and downsamples back to 8kHz

### 4. Campaign Manager (`campaignManager/`)

Automated outbound calling system with AWS SQS integration for campaign execution.

**Features:**
- SQS message polling for campaign jobs
- Redis-based deduplication
- Automatic call origination via ARI
- DynamoDB job status tracking
- Configurable call delays and retry logic

**Workflow:**
1. Polls SQS queue for campaign jobs
2. Validates and deduplicates messages
3. Stores call metadata in Redis
4. Originates outbound calls via Asterisk ARI
5. Updates job completion status in DynamoDB

### 5. Socket Data Collector (`socketDataCollector/`)

REST API service for call metadata management and storage.

**Endpoints:**
- `POST /calls`: Store call metadata with Redis persistence
- Supports both `callId` and `channelId` indexing
- Automatic data expiration (1 hour TTL)

### 6. Recording Upload System (`scripts/`)

Automated call recording upload to AWS S3 with file monitoring.

**Components:**
- **`upload_to_s3.sh`**: inotify-based file monitoring and S3 upload
- **`asterisk-upload-s3.service`**: systemd service configuration
- **`env.sh`**: Environment variable configuration

## Installation & Setup

### Prerequisites

- Ubuntu/Debian Linux system
- Asterisk 18+ with PJSIP support
- Node.js 18+ with ES modules support
- Redis server
- AWS CLI configured with appropriate permissions
- inotify-tools for file monitoring

### 1. Asterisk Configuration

```bash
# Copy configuration files
sudo cp asterisk-server/asterisk/* /etc/asterisk/

# Restart Asterisk
sudo systemctl restart asterisk
```

### 2. Node.js Services

```bash
# Install dependencies for all services
cd asterisk-server/ari_app && npm install
cd ../audioSocket-fonoster && npm install
cd ../campaignManager && npm install
cd ../socketDataCollector && npm install
```

### 3. Redis Setup

```bash
# Install and start Redis
sudo apt install redis-server
sudo systemctl start redis-server
sudo systemctl enable redis-server
```

### 4. S3 Upload Service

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

## Configuration

### Environment Variables

Create environment files for each service:

```bash
# ARI App environment
export REDIS_URL="redis://localhost:6379"
export EXTERNAL_API_URL="https://172.31.25.253:8001/int/call_stats"

# Audio Socket environment
export CHANNEL_ID="default_channel"
export ASTERISK_HOST="172.31.91.15"
export CUSTOM_WS_URL="wss://172.31.25.253:8001/int/run_live/"
export CUSTOM_CONTROL_WS_URL="wss://172.31.25.253:8001/int/events/"

# Campaign Manager environment
export AWS_REGION="us-east-1"
export SQS_QUEUE_URL="https://sqs.us-east-1.amazonaws.com/816069168649/CampaignJobQueue"

# S3 Upload environment (from scripts/env.sh)
export RECORDING_DIR="/var/spool/asterisk/monitor"
export AWS_BUCKET="legitsigma-recordings"
export AWS_PATH="recordings"
export LOG_FILE="/home/ubuntu/s3_upload.log"
```

### Asterisk ARI Configuration

Add to `/etc/asterisk/ari.conf`:

```ini
[general]
enabled = yes
pretty = yes

[ari_user]
type = user
read_only = no
password = strongpassword123
```

### Asterisk Manager Configuration

Add to `/etc/asterisk/manager.conf`:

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

## Usage

### Starting Services

```bash
# Start all services in separate terminals or use process manager
cd asterisk-server/ari_app && npm start
cd asterisk-server/audioSocket-fonoster && npm start
cd asterisk-server/campaignManager && npm start
cd asterisk-server/socketDataCollector && npm start
```

### Making Test Calls

1. **Internal Extension Call**: Dial 200 or 300 from registered SIP clients
2. **AudioSocket Test**: Dial 5001 for audio streaming test
3. **ARI Application**: Dial 3000 to trigger ARI application

### Inbound Call Flow

1. External call arrives at SIP trunk
2. Asterisk routes to `from-trunk` context
3. Call metadata stored via Socket Data Collector
4. Audio streamed through AudioSocket server
5. Call events monitored by ARI application
6. Recording automatically uploaded to S3

### Outbound Campaign Flow

1. Campaign job added to SQS queue
2. Campaign Manager polls and processes job
3. Call metadata stored in Redis
4. Outbound call originated via ARI
5. Audio processing through AudioSocket
6. Job completion tracked in DynamoDB

## API Reference

### Socket Data Collector API

#### Store Call Data
```http
POST /calls
Content-Type: application/json

{
  "callId": "uuid-string",
  "channelId": "asterisk-channel-id",
  "callType": "Inbound|Outbound",
  "callerNumber": "+1234567890",
  "inboundNumber": "+0987654321",
  "extension": "extension-name"
}
```

### WebSocket Audio Protocol

#### Audio Data Message
```json
{
  "mime_type": "audio/pcm",
  "data": "base64-encoded-pcm-data"
}
```

#### Control Messages
```json
{
  "interrupted": true,
  "turn_complete": true,
  "action": "DISCONNECT"
}
```

## Monitoring & Logging

### Log Locations

- **Asterisk Logs**: `/var/log/asterisk/`
- **S3 Upload Logs**: `/home/ubuntu/s3_upload.log`
- **Service Logs**: Check individual service console outputs

### Health Checks

```bash
# Check Asterisk status
sudo asterisk -rx "core show channels"

# Check Redis connection
redis-cli ping

# Check service processes
ps aux | grep node

# Check S3 upload service
sudo systemctl status asterisk-upload-s3.service
```

## Security Considerations

- Change default SIP extension passwords
- Use strong ARI and AMI credentials
- Configure firewall rules for SIP ports (5060, 10000-20000)
- Enable TLS for WebSocket connections
- Implement proper AWS IAM policies
- Regular security updates for all components

## Troubleshooting

### Common Issues

1. **Audio Quality Problems**: Check codec configuration and network latency
2. **Call Routing Issues**: Verify dialplan syntax in extensions.conf
3. **WebSocket Connection Failures**: Check SSL certificates and network connectivity
4. **Recording Upload Failures**: Verify AWS credentials and S3 bucket permissions
5. **Redis Connection Issues**: Ensure Redis server is running and accessible

### Debug Commands

```bash
# Asterisk CLI debugging
sudo asterisk -rvvv
CLI> core set verbose 5
CLI> core set debug 5

# Check SIP registrations
CLI> pjsip show endpoints

# Monitor call flow
CLI> core show channels verbose
```

## Contributing

1. Fork the repository
2. Create feature branch
3. Follow existing code style and patterns
4. Add comprehensive tests
5. Update documentation
6. Submit pull request

## License

This project is licensed under the ISC License. See individual package.json files for specific licensing information.

## Support

For technical support and questions:
- Check logs for error messages
- Verify configuration files
- Test individual components separately
- Review network connectivity and firewall settings