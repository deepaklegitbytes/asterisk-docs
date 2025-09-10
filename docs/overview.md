# Project Overview

## Introduction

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

## Key Features

### Real-time Audio Processing
- PCM audio format conversion (8kHz ↔ 16kHz ↔ 24kHz)
- Automatic gain control and RMS adjustment
- WebSocket-based audio streaming to external AI services

### Call Management
- Inbound and outbound call handling
- Real-time call state tracking
- Automated campaign execution via AWS SQS
- Call recording with automatic S3 upload

### Integration Capabilities
- External API integration for call analytics
- Redis-based caching and deduplication
- DynamoDB for job status tracking
- WebSocket connections for real-time communication

## Supported Extensions

- **200, 300, 400**: Internal SIP extensions for testing
- **3000**: ARI application trigger for advanced call handling
- **5001**: AudioSocket test extension for audio streaming
- **9999**: Outbound call routing through SIP trunks

## Technology Stack

- **Asterisk PBX**: Core telephony system
- **Node.js**: Microservices runtime
- **Redis**: Caching and session storage
- **AWS Services**: SQS, DynamoDB, S3
- **WebSocket**: Real-time communication
- **PJSIP**: SIP protocol implementation