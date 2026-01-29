# Discord Webhook Integration

Get notified when pipeline processing completes.

---

## Overview

Discord webhooks allow the recording pipeline to send notifications to a Discord channel when:
- A recording finishes processing
- A job fails and needs attention
- Batch processing completes

This is useful for:
- Team awareness of content updates
- Monitoring automated processing
- Quick access to output summaries

---

## Setup

### 1. Create Webhook in Discord

1. Open Discord and go to your server
2. Select the channel for notifications
3. Click the gear icon (Edit Channel)
4. Go to **Integrations** > **Webhooks**
5. Click **New Webhook**
6. Name it (e.g., "Recording Pipeline")
7. Copy the webhook URL

The URL looks like:
```
https://discord.com/api/webhooks/123456789/abcdefghijklmnop
```

### 2. Configure Pipeline

Add the webhook URL to your environment:

**Linux/Mac:**
```bash
export DISCORD_WEBHOOK_URL="https://discord.com/api/webhooks/..."
```

**Windows (PowerShell):**
```powershell
$env:DISCORD_WEBHOOK_URL = "https://discord.com/api/webhooks/..."
```

**Or add to your `.env` file:**
```
DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/...
```

### 3. Enable Notifications

Run pipeline with notifications enabled:
```bash
python scripts/run_pipeline.py recording.mkv --notify-discord
```

Or enable by default in `recording_config.json`:
```json
{
  "notifications": {
    "discord": {
      "enabled": true,
      "on_success": true,
      "on_failure": true
    }
  }
}
```

---

## Notification Format

### Successful Processing

When a recording completes successfully:

```
Recording Processed: C1M3 - Risk Management

Course: Professional Certificate
Module: Course 1, Module 3
Duration: 1h 23m
Cohort: January 2026

Outputs Generated:
- _YT_DESC.txt (YouTube chapters)
- _BB_RECAP.md (LMS announcement)
- _PROMISES.json (3 promises detected)
- _CLEAN.txt (Clean transcript)
- _TRANSCRIPT.srt (Timestamped transcript)

Processing time: 4m 32s
```

### Failed Processing

When processing fails:

```
Pipeline Failed: recording.mkv

Error: Transcription failed
Details: CUDA out of memory

Partial outputs:
- Audio extraction: Complete
- Transcription: Failed
- Skills: Not started

Retry command:
python scripts/run_pipeline.py --retry-failed recording.mkv
```

### Batch Summary

When batch processing completes:

```
Batch Processing Complete

Processed: 5 recordings
Successful: 4
Failed: 1

Failed jobs:
- recording_3.mkv (API rate limit)

Total processing time: 23m 15s
```

---

## Customization

### Modifying Notification Format

Edit the notification function in `run_pipeline.py`:

```python
def send_discord_notification(job_result):
    """Send notification to Discord webhook."""
    webhook_url = os.environ.get('DISCORD_WEBHOOK_URL')
    if not webhook_url:
        return

    # Customize message content
    embed = {
        "title": f"Recording Processed: {job_result['module']}",
        "color": 0x00ff00 if job_result['success'] else 0xff0000,
        "fields": [
            {
                "name": "Course",
                "value": job_result['course'],
                "inline": True
            },
            {
                "name": "Module",
                "value": job_result['module'],
                "inline": True
            },
            {
                "name": "Outputs",
                "value": f"{len(job_result['outputs'])} files generated",
                "inline": False
            }
        ],
        "footer": {
            "text": f"Processing time: {job_result['duration']}"
        }
    }

    payload = {
        "embeds": [embed]
    }

    requests.post(webhook_url, json=payload)
```

### Adding Custom Fields

Add additional information to notifications:

```python
# Add promise summary
if job_result.get('promises'):
    embed['fields'].append({
        "name": "Promises Detected",
        "value": f"{len(job_result['promises'])} action items",
        "inline": True
    })

# Add chapter count
if job_result.get('chapters'):
    embed['fields'].append({
        "name": "Chapters",
        "value": f"{len(job_result['chapters'])} chapters",
        "inline": True
    })
```

### Notification Levels

Configure which events trigger notifications:

```json
{
  "notifications": {
    "discord": {
      "enabled": true,
      "on_success": true,
      "on_failure": true,
      "on_batch_complete": true,
      "include_outputs_list": true,
      "include_processing_time": true,
      "mention_on_failure": "@here"
    }
  }
}
```

---

## Multiple Channels

Send different notifications to different channels:

```json
{
  "notifications": {
    "discord": {
      "channels": {
        "success": "https://discord.com/api/webhooks/success-channel/...",
        "failure": "https://discord.com/api/webhooks/alerts-channel/...",
        "batch": "https://discord.com/api/webhooks/summary-channel/..."
      }
    }
  }
}
```

---

## Security Considerations

### Protect Your Webhook URL

- Don't commit webhook URLs to public repositories
- Use environment variables or `.env` files
- Add `.env` to `.gitignore`

### Webhook Permissions

Discord webhooks can only:
- Post messages to their assigned channel
- Not read messages
- Not access other channels

This makes them relatively safe, but still treat the URL as sensitive.

### Rate Limits

Discord webhooks have rate limits:
- ~30 messages per minute per webhook
- Pipeline automatically handles rate limiting
- For high-volume processing, consider batching notifications

---

## Troubleshooting

### Notifications not appearing

1. **Verify webhook URL is set:**
   ```bash
   echo $DISCORD_WEBHOOK_URL
   ```

2. **Test webhook manually:**
   ```bash
   curl -H "Content-Type: application/json" \
     -d '{"content":"Test message"}' \
     $DISCORD_WEBHOOK_URL
   ```

3. **Check Discord channel permissions:**
   - Webhook needs permission to post in channel
   - Channel might have slow mode enabled

### Webhook returning 401

**Cause:** Webhook was deleted or URL is invalid

**Solution:** Create a new webhook in Discord

### Webhook returning 429

**Cause:** Rate limited

**Solution:**
- Reduce notification frequency
- Use batch summaries instead of per-file notifications

---

## Alternative Notification Methods

The pipeline also supports:

| Method | Use Case |
|--------|----------|
| Discord | Team notifications, quick updates |
| Email | Formal notifications, attachments |
| Slack | Corporate environments |
| File | Local logging, audit trail |

Configure in `recording_config.json`:

```json
{
  "notifications": {
    "discord": { "enabled": true },
    "email": { "enabled": false },
    "slack": { "enabled": false },
    "file": { "enabled": true, "path": "logs/notifications.log" }
  }
}
```

---

## See Also

- [[Quick-Start]] — Pipeline setup
- [[Configuration-Reference]] — Full config options
- [[OBS-Setup]] — Recording setup
