# API Reference

## Socket Data Collector API

### Store Call Data

**Endpoint:** `POST /calls`

**Description:** Store call metadata with Redis persistence

**Request:**
```http
POST /calls HTTP/1.1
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

**Response:**
```json
{
  "message": "Call saved",
  "id": "uuid-string"
}
```

**Status Codes:**
- `201`: Call data saved successfully
- `400`: Missing required field (callId)
- `500`: Internal server error

## WebSocket Audio Protocol

### Audio Data Message

**Direction:** Bidirectional

**Format:**
```json
{
  "mime_type": "audio/pcm",
  "data": "base64-encoded-pcm-data"
}
```

**Description:** Streams PCM audio data encoded in base64 format

### Control Messages

**Direction:** Server to Client

**Interruption Signal:**
```json
{
  "interrupted": true
}
```

**Turn Complete:**
```json
{
  "turn_complete": true
}
```

**Disconnect Command:**
```json
{
  "action": "DISCONNECT"
}
```

## Asterisk REST Interface (ARI)

### Originate Call

**Endpoint:** `POST /ari/channels/{channelId}`

**Authentication:** Basic Auth (ari_user:strongpassword123)

**Parameters:**
- `endpoint`: SIP endpoint (e.g., `PJSIP/number@trunk`)
- `extension`: Dialplan extension to execute
- `callerId`: Caller ID for the call
- `context`: Dialplan context
- `variables`: Channel variables

**Example:**
```bash
curl -X POST "http://localhost:8088/ari/channels/call-uuid" \
  -u "ari_user:strongpassword123" \
  -d "endpoint=PJSIP/1234567890@trunk" \
  -d "extension=9999" \
  -d "context=outbound" \
  -d "callerId=Campaign <1234567890>"
```

## External API Integration

### Call Statistics

**Endpoint:** `POST https://172.31.25.253:8001/int/call_stats`

**Request:**
```json
{
  "id": "channel-id",
  "status": "new|ringing|answered|hangup",
  "cause": "hangup-cause",
  "details": {
    "callData": {},
    "data": {}
  },
  "remark": "additional-notes"
}
```

**Description:** Updates external system with call status changes

## Redis Data Structures

### Call Metadata

**Key Pattern:** `calls:{callId}` or `calls:{channelId}`

**Value Structure:**
```json
{
  "callId": "uuid",
  "callType": "Inbound|Outbound",
  "callerNumber": "+1234567890",
  "inboundNumber": "+0987654321", 
  "outboundNumber": "+1234567890",
  "extension": "extension-name",
  "agentId": "agent-id",
  "campaignBody": {}
}
```

**TTL:** 3600 seconds (1 hour)

### Task Deduplication

**Key Pattern:** `executed:{taskId}`

**Value:** `"1"`

**TTL:** 3600 seconds (1 hour)

## AWS SQS Message Format

### Campaign Job Message

```json
{
  "jobId": "job-uuid",
  "time": "timestamp",
  "contactNumber": "+1234567890",
  "originateEndpoint": "trunk-name",
  "agentId": "agent-id",
  "campaignData": {}
}
```

**Queue:** `CampaignJobQueue`

**Processing:** Messages are polled every minute and processed with 60-second delay

## DynamoDB Schema

### Campaign_Jobs Table

**Primary Key:**
- `jobId` (String): Partition key
- `time` (String): Sort key

**Attributes:**
- `completed` (String): "true" when job is finished

**Update Operation:**
```json
{
  "TableName": "Campaign_Jobs",
  "Key": {
    "jobId": {"S": "job-uuid"},
    "time": {"S": "timestamp"}
  },
  "UpdateExpression": "SET #completed = :completed",
  "ExpressionAttributeNames": {"#completed": "completed"},
  "ExpressionAttributeValues": {":completed": {"S": "true"}}
}
```

## Error Handling

### Common Error Responses

**400 Bad Request:**
```json
{
  "message": "Missing required field: callId"
}
```

**500 Internal Server Error:**
```json
{
  "message": "Internal server error"
}
```

### WebSocket Error Handling

**Connection Errors:** Automatic reconnection with exponential backoff

**Audio Processing Errors:** Logged with Winston logger, call continues

**Control Message Errors:** Logged and ignored, connection maintained