# Usage Guide

## Starting the System

### 1. Start Core Services

```bash
# Start Redis
sudo systemctl start redis-server

# Start Asterisk
sudo systemctl start asterisk

# Verify Asterisk is running
sudo asterisk -rx "core show version"
```

### 2. Start Application Services

```bash
# Terminal 1: Socket Data Collector
cd asterisk-server/socketDataCollector
npm start

# Terminal 2: ARI Application  
cd asterisk-server/ari_app
npm start

# Terminal 3: Audio Socket Server
cd asterisk-server/audioSocket-fonoster
npm start

# Terminal 4: Campaign Manager
cd asterisk-server/campaignManager
npm start
```

### 3. Start S3 Upload Service

```bash
sudo systemctl start asterisk-upload-s3.service
sudo systemctl status asterisk-upload-s3.service
```

## Making Test Calls

### Internal Extension Calls

1. **Register SIP Extensions:**
   - Extension 200: Username `200`, Password `pass200`
   - Extension 300: Username `300`, Password `pass300`
   - Extension 400: Username `400`, Password `pass400`

2. **Make Internal Calls:**
   - From extension 200, dial `300` to call extension 300
   - From extension 300, dial `200` to call extension 200

### AudioSocket Test

1. **Dial Extension 5001:**
   ```
   Dial: 5001
   ```

2. **Expected Behavior:**
   - Call is answered automatically
   - Audio is streamed to AudioSocket server on port 9092
   - Call recording is saved and uploaded to S3
   - Real-time audio processing with external WebSocket

### ARI Application Test

1. **Dial Extension 3000:**
   ```
   Dial: 3000
   ```

2. **Expected Behavior:**
   - Call enters Stasis application
   - ARI application receives call events
   - Call events are logged and sent to external API

## Inbound Call Handling

### Call Flow

1. **External Call Arrives:**
   - SIP trunk receives inbound call
   - Call routed to `from-trunk` context

2. **Call Processing:**
   - Caller number extracted from SIP headers
   - Unique call ID generated
   - Call metadata stored via Socket Data Collector API
   - Call recording started
   - Audio streamed through AudioSocket server

3. **Call Monitoring:**
   - ARI application tracks call states
   - Call statistics sent to external API
   - Recording uploaded to S3 after call ends

### Testing Inbound Calls

```bash
# Simulate inbound call (requires SIP trunk configuration)
# Configure your SIP provider to route calls to your Asterisk server
```

## Outbound Campaign Management

### Campaign Job Format

Create SQS message:
```json
{
  "jobId": "campaign-job-123",
  "time": "2024-01-15T10:30:00Z",
  "contactNumber": "+1234567890",
  "originateEndpoint": "trunk-name",
  "agentId": "agent-001",
  "campaignData": {
    "campaignId": "camp-123",
    "priority": "high"
  }
}
```

### Campaign Execution

1. **Add Job to SQS:**
   ```bash
   aws sqs send-message \
     --queue-url "https://sqs.us-east-1.amazonaws.com/816069168649/CampaignJobQueue" \
     --message-body '{"jobId":"test-123","time":"2024-01-15T10:30:00Z","contactNumber":"+1234567890","originateEndpoint":"trunk","agentId":"agent-001"}'
   ```

2. **Campaign Manager Processing:**
   - Polls SQS every minute
   - Deduplicates using Redis
   - Waits 60 seconds before calling
   - Originates call via ARI
   - Updates DynamoDB status

3. **Call Execution:**
   - Outbound call placed to contact number
   - Audio processed through AudioSocket
   - Call recorded and uploaded to S3

## Monitoring Calls

### Real-time Monitoring

```bash
# Check active calls
sudo asterisk -rx "core show channels"

# Monitor SIP registrations
sudo asterisk -rx "pjsip show endpoints"

# Check ARI applications
sudo asterisk -rx "ari show apps"
```

### Log Monitoring

```bash
# Asterisk logs
sudo tail -f /var/log/asterisk/full

# S3 upload logs
tail -f /home/ubuntu/s3_upload.log

# Service logs (check individual terminal outputs)
```

### Redis Data Inspection

```bash
# Check call data
redis-cli get "calls:your-call-id"

# List all call keys
redis-cli keys "calls:*"

# Check task deduplication
redis-cli keys "executed:*"
```

## Call Recording Management

### Recording Locations

- **Local Storage:** `/var/spool/asterisk/monitor/`
- **S3 Storage:** `s3://legitsigma-recordings/recordings/`

### Recording Formats

- **Inbound:** `Inbound%YYYYMMDD-HHMMSS%CallerNumber%InboundNumber%UUID.wav`
- **Outbound:** `Outbound%YYYYMMDD-HHMMSS%ContactNumber%AgentId%UUID.wav`
- **AudioSocket:** `AudioSocket-YYYYMMDD-HHMMSS.wav`

### Manual S3 Upload

```bash
# Upload specific recording
aws s3 cp /var/spool/asterisk/monitor/recording.wav \
  s3://legitsigma-recordings/recordings/ \
  --storage-class STANDARD_IA
```

## WebSocket Integration

### Audio WebSocket URL Format

**Inbound Calls:**
```
wss://172.31.25.253:8001/int/run_live/?call_type=Inbound&inbound_number=NUMBER&caller_number=NUMBER&host=HOST&session_id=ID
```

**Outbound Calls:**
```
wss://172.31.25.253:8001/int/run_live/?call_type=Outbound&agent_id=AGENT&caller_number=NUMBER&host=HOST&session_id=ID&meta=METADATA
```

### Control WebSocket URL Format

```
wss://172.31.25.253:8001/int/events/SESSION_ID
```

## Troubleshooting Common Issues

### Service Not Starting

```bash
# Check service status
systemctl status asterisk
systemctl status redis-server

# Check port availability
netstat -tlnp | grep :5060
netstat -tlnp | grep :9092
```

### Call Quality Issues

```bash
# Check codec configuration
sudo asterisk -rx "core show codecs"

# Monitor RTP traffic
sudo asterisk -rx "rtp set debug on"
```

### Recording Issues

```bash
# Check recording directory permissions
ls -la /var/spool/asterisk/monitor/

# Check S3 upload service
sudo journalctl -u asterisk-upload-s3.service -f
```