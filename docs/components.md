# System Components

## 1. Asterisk Server (`asterisk-server/`)

The core telephony system with comprehensive configuration files for handling SIP communications, call routing, and media processing.

### Key Configuration Files
- **`extensions.conf`**: Dialplan configuration for call routing
- **`pjsip.conf`**: SIP endpoint and transport configuration  
- **`ari.conf`**: Asterisk REST Interface configuration
- **`manager.conf`**: Asterisk Manager Interface configuration

### Dialplan Contexts
- **`internal`**: Internal extension calls (200, 300, 400)
- **`default`**: Default context for AudioSocket testing (5001)
- **`from-trunk`**: Inbound call handling from SIP trunks
- **`outbound`**: Outbound call routing (9999)

## 2. ARI Application (`ari_app/`)

Real-time call monitoring and event processing system using Asterisk Manager Interface (AMI).

### Features
- Call state tracking (new, ringing, answered, hangup)
- Redis-based call data storage
- External API integration for call statistics
- Event-driven architecture

### Dependencies
```json
{
  "ari-client": "^2.2.0",
  "asterisk-manager": "^0.2.0", 
  "axios": "^1.10.0",
  "redis": "^5.5.6"
}
```

### Event Handling
- **Newchannel**: New call detection
- **Newstate**: Call state changes (ringing, answered)
- **DialBegin**: Outbound dialing events
- **Hangup**: Call termination
- **UserEvent**: Custom application events

## 3. Audio Socket Server (`audioSocket-fonoster/`)

High-performance audio streaming server that bridges Asterisk audio with external WebSocket services.

### Key Features
- Real-time PCM audio processing
- Audio format conversion (8kHz ↔ 16kHz ↔ 24kHz)
- WebSocket-based audio streaming
- Automatic gain control and RMS adjustment
- Dual WebSocket connections (audio + control)

### Dependencies
```json
{
  "@fonoster/streams": "^0.14.0",
  "ws": "^8.18.2",
  "winston": "^3.17.0",
  "redis": "^5.5.6"
}
```

### Audio Processing Pipeline
1. Receives audio from Asterisk (8kHz PCM)
2. Upsamples to 16kHz for external processing
3. Applies gain control for optimal audio levels
4. Streams to external WebSocket service
5. Receives processed audio and downsamples back to 8kHz

## 4. Campaign Manager (`campaignManager/`)

Automated outbound calling system with AWS SQS integration for campaign execution.

### Features
- SQS message polling for campaign jobs
- Redis-based deduplication
- Automatic call origination via ARI
- DynamoDB job status tracking
- Configurable call delays and retry logic

### Dependencies
```json
{
  "@aws-sdk/client-dynamodb": "^3.826.0",
  "@aws-sdk/client-sqs": "^3.821.0",
  "node-cron": "^4.1.0",
  "redis": "^5.5.6"
}
```

### Workflow
1. Polls SQS queue for campaign jobs every minute
2. Validates and deduplicates messages using Redis
3. Stores call metadata in Redis with 1-hour TTL
4. Waits 60 seconds before originating calls
5. Originates outbound calls via Asterisk ARI
6. Updates job completion status in DynamoDB

## 5. Socket Data Collector (`socketDataCollector/`)

REST API service for call metadata management and storage.

### Features
- Express.js REST API
- Redis persistence with TTL
- Dual indexing (callId and channelId)
- JSON request/response handling

### Dependencies
```json
{
  "express": "^5.1.0",
  "redis": "^5.5.6"
}
```

### API Endpoints
- **POST /calls**: Store call metadata with Redis persistence
- Supports both `callId` and `channelId` indexing
- Automatic data expiration (1 hour TTL)

## 6. Recording Upload System (`scripts/`)

Automated call recording upload to AWS S3 with file monitoring.

### Components
- **`upload_to_s3.sh`**: inotify-based file monitoring and S3 upload
- **`asterisk-upload-s3.service`**: systemd service configuration
- **`env.sh`**: Environment variable configuration

### Features
- Real-time file monitoring using inotify
- Automatic S3 upload with STANDARD_IA storage class
- Local file cleanup after successful upload
- Comprehensive logging
- Systemd service integration

### File Processing Flow
1. Monitors `/var/spool/asterisk/monitor` for new .wav files
2. Uploads files to S3 bucket with organized path structure
3. Deletes local files after successful upload
4. Logs all operations for troubleshooting