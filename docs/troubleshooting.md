# Troubleshooting Guide

## Common Issues

### 1. Audio Quality Problems

**Symptoms:**
- Poor audio quality
- Audio dropouts
- Echo or feedback

**Solutions:**
```bash
# Check codec configuration
sudo asterisk -rx "core show codecs"

# Verify RTP settings
sudo asterisk -rx "rtp show settings"

# Check network latency
ping external-websocket-server

# Monitor RTP traffic
sudo asterisk -rx "rtp set debug on"
```

**Configuration Check:**
- Ensure `allow=ulaw` in pjsip.conf
- Verify `direct_media=no` for AudioSocket endpoints
- Check network firewall for RTP ports (10000-20000)

### 2. Call Routing Issues

**Symptoms:**
- Calls not connecting
- Wrong extension routing
- Dialplan errors

**Solutions:**
```bash
# Check dialplan syntax
sudo asterisk -rx "dialplan show"

# Verify extension configuration
sudo asterisk -rx "pjsip show endpoints"

# Test dialplan execution
sudo asterisk -rx "dialplan show internal"
```

**Common Fixes:**
- Verify context names match between pjsip.conf and extensions.conf
- Check extension patterns in dialplan
- Ensure proper priority numbering

### 3. WebSocket Connection Failures

**Symptoms:**
- AudioSocket server cannot connect to external WebSocket
- Connection timeouts
- SSL/TLS errors

**Solutions:**
```bash
# Test WebSocket connectivity
curl -I https://172.31.25.253:8001/int/run_live/

# Check SSL certificate
openssl s_client -connect 172.31.25.253:8001

# Verify DNS resolution
nslookup 172.31.25.253
```

**Configuration Check:**
- Verify WebSocket URLs in environment variables
- Check SSL certificate validity
- Ensure proper network connectivity

### 4. Recording Upload Failures

**Symptoms:**
- Recordings not appearing in S3
- S3 upload service errors
- Permission denied errors

**Solutions:**
```bash
# Check S3 upload service status
sudo systemctl status asterisk-upload-s3.service

# View service logs
sudo journalctl -u asterisk-upload-s3.service -f

# Test AWS credentials
aws s3 ls s3://legitsigma-recordings/

# Check file permissions
ls -la /var/spool/asterisk/monitor/
```

**Common Fixes:**
```bash
# Fix recording directory permissions
sudo chown -R asterisk:asterisk /var/spool/asterisk/monitor
sudo chmod 755 /var/spool/asterisk/monitor

# Restart S3 upload service
sudo systemctl restart asterisk-upload-s3.service
```

### 5. Redis Connection Issues

**Symptoms:**
- Services cannot connect to Redis
- Call data not being stored
- Campaign deduplication failures

**Solutions:**
```bash
# Check Redis status
sudo systemctl status redis-server

# Test Redis connectivity
redis-cli ping

# Check Redis logs
sudo journalctl -u redis-server -f

# Verify Redis configuration
redis-cli config get "*"
```

**Common Fixes:**
```bash
# Restart Redis
sudo systemctl restart redis-server

# Check Redis binding
sudo netstat -tlnp | grep :6379
```

## Debug Commands

### Asterisk CLI Debugging

```bash
# Enter Asterisk CLI
sudo asterisk -rvvv

# Set verbose logging
CLI> core set verbose 5
CLI> core set debug 5

# Monitor specific modules
CLI> module set debug 5 chan_pjsip.so
CLI> module set debug 5 app_audiosocket.so

# Check channel status
CLI> core show channels verbose

# Monitor SIP traffic
CLI> pjsip set logger on
```

### Service Debugging

```bash
# Check all Node.js processes
ps aux | grep node

# Monitor service logs
tail -f /var/log/asterisk/full
tail -f /home/ubuntu/s3_upload.log

# Check port usage
sudo netstat -tlnp | grep -E "(3000|5038|8088|9092)"
```

### Network Debugging

```bash
# Check SIP connectivity
sudo asterisk -rx "pjsip show transports"

# Monitor network traffic
sudo tcpdump -i any port 5060

# Check firewall rules
sudo ufw status verbose
```

## Error Messages and Solutions

### "No such context 'from-trunk'"

**Cause:** Missing or incorrect context in extensions.conf

**Solution:**
```bash
# Add context to extensions.conf
[from-trunk]
exten => _X.,1,NoOp(Incoming call)
```

### "Unable to create channel of type 'PJSIP'"

**Cause:** PJSIP endpoint not configured or not registered

**Solution:**
```bash
# Check endpoint configuration
sudo asterisk -rx "pjsip show endpoint 200"

# Verify registration
sudo asterisk -rx "pjsip show registrations"
```

### "Redis connection refused"

**Cause:** Redis server not running or wrong connection parameters

**Solution:**
```bash
# Start Redis
sudo systemctl start redis-server

# Check Redis binding
redis-cli -h localhost -p 6379 ping
```

### "AudioSocket connection failed"

**Cause:** AudioSocket server not running or wrong port

**Solution:**
```bash
# Check AudioSocket server
netstat -tlnp | grep :9092

# Restart AudioSocket server
cd asterisk-server/audioSocket-fonoster
npm start
```

### "SQS access denied"

**Cause:** Incorrect AWS credentials or IAM permissions

**Solution:**
```bash
# Verify AWS credentials
aws sts get-caller-identity

# Test SQS access
aws sqs get-queue-attributes --queue-url YOUR_QUEUE_URL
```

## Performance Monitoring

### System Resources

```bash
# Check CPU usage
top -p $(pgrep asterisk)

# Check memory usage
free -h

# Check disk space
df -h /var/spool/asterisk/monitor
```

### Call Statistics

```bash
# Active calls
sudo asterisk -rx "core show calls"

# Call completion rates
sudo asterisk -rx "core show call-completion-stats"

# Channel statistics
sudo asterisk -rx "core show channelstats"
```

## Log Analysis

### Important Log Locations

- **Asterisk Full Log:** `/var/log/asterisk/full`
- **Asterisk Messages:** `/var/log/asterisk/messages`
- **S3 Upload Log:** `/home/ubuntu/s3_upload.log`
- **System Log:** `/var/log/syslog`

### Log Filtering

```bash
# Filter for specific call
grep "UNIQUEID" /var/log/asterisk/full

# Filter for errors
grep "ERROR" /var/log/asterisk/full

# Filter for specific extension
grep "extension 200" /var/log/asterisk/full
```

## Recovery Procedures

### Service Recovery

```bash
# Restart all services
sudo systemctl restart asterisk
sudo systemctl restart redis-server
sudo systemctl restart asterisk-upload-s3.service

# Restart Node.js services
pkill -f node
# Then restart each service manually
```

### Database Recovery

```bash
# Clear Redis cache if corrupted
redis-cli flushall

# Restart with clean state
sudo systemctl restart redis-server
```

### Configuration Recovery

```bash
# Backup current config
sudo cp -r /etc/asterisk /etc/asterisk.backup

# Restore from project
sudo cp asterisk-server/asterisk/* /etc/asterisk/

# Reload configuration
sudo asterisk -rx "core reload"
```