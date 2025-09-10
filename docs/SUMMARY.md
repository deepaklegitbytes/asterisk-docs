# Table of Contents

* [Introduction](README.md)

## Getting Started
* [Overview](overview.md)
* [Installation](installation.md)
* [Configuration](configuration.md)

## System Documentation
* [Components](components.md)
* [API Reference](api-reference.md)
* [Usage Guide](usage.md)

## Operations
* [Troubleshooting](troubleshooting.md)
* [Security](security.md)

## Quick Reference

### Extensions
- **200, 300, 400**: Internal SIP extensions
- **3000**: ARI application trigger
- **5001**: AudioSocket test extension
- **9999**: Outbound call routing

### Services
- **Port 3000**: Socket Data Collector API
- **Port 5038**: Asterisk Manager Interface
- **Port 8088**: Asterisk REST Interface
- **Port 9092**: AudioSocket server
- **Port 6379**: Redis server

### Key Commands
```bash
# Check Asterisk status
sudo asterisk -rx "core show channels"

# Monitor Redis
redis-cli monitor

# Check services
sudo systemctl status asterisk-upload-s3.service
```