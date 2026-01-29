# OBS Studio Setup for Recording Pipeline

Configure OBS for optimal recording pipeline integration.

---

## Why OBS?

OBS Studio is recommended for recording because:
- Free and open source
- Consistent, high-quality output
- Crash-safe MKV recording
- Automation via plugins
- Cross-platform (Windows, Mac, Linux)

---

## Recommended Settings

### Video Settings

Navigate to **Settings > Video**:

| Setting | Recommended Value | Notes |
|---------|-------------------|-------|
| Base Resolution | 1920x1080 | Match your slides |
| Output Resolution | 1920x1080 | Same as base |
| FPS | 30 | Sufficient for slides/talking head |

Higher resolutions (1440p, 4K) increase file size significantly with minimal benefit for slide-based content.

### Audio Settings

Navigate to **Settings > Audio**:

| Setting | Recommended Value |
|---------|-------------------|
| Sample Rate | 48 kHz |
| Channels | Stereo |

### Output Settings

Navigate to **Settings > Output**:

#### Recording Tab

| Setting | Recommended Value | Notes |
|---------|-------------------|-------|
| Recording Format | MKV | Crash-safe, remux to MP4 later |
| Recording Path | Your staging folder | Where pipeline will scan |
| Encoder | NVENC H.264 (if NVIDIA) or x264 | Hardware encoding faster |
| Rate Control | CRF | Better quality consistency |
| CRF Value | 18-23 | Lower = better quality, larger files |
| Audio Bitrate | 160 kbps | Good quality, reasonable size |

#### Why MKV?

MKV format is crash-safe. If OBS crashes or your computer loses power:
- MKV file is still usable
- MP4 file would be corrupted

After recording, remux to MP4:
```bash
ffmpeg -i recording.mkv -c copy recording.mp4
```

---

## Scene Setup

### Basic Scene (Slides Only)

1. **Add Display Capture:**
   - Sources > + > Display Capture
   - Select your presentation display
   - If using multiple monitors, capture the one with slides

2. **Add Audio Input:**
   - Sources > + > Audio Input Capture
   - Select your microphone
   - Test levels (aim for peaks around -12dB)

### With Webcam (Picture-in-Picture)

1. **Display Capture** (full screen)
2. **Video Capture Device** (webcam)
   - Resize to corner (e.g., 320x180)
   - Position in lower-right

### Scene Layout Example

```
┌────────────────────────────────┐
│                                │
│                                │
│      Display Capture           │
│      (Your slides)             │
│                                │
│                         ┌────┐ │
│                         │cam │ │
└─────────────────────────┴────┴─┘
```

---

## Audio Configuration

### Microphone Setup

1. **Set as default device** in Windows/Mac sound settings
2. **Test in OBS:**
   - Open Audio Mixer panel
   - Speak at normal volume
   - Peaks should hit around -12dB (yellow)
   - Never hit red (0dB) - that's clipping

### Filters for Better Audio

Right-click your microphone in Audio Mixer > Filters:

1. **Noise Suppression** (if background noise)
   - Method: RNNoise
   - Suppression Level: Adjust to taste

2. **Compressor** (for consistent volume)
   - Ratio: 3:1
   - Threshold: -20dB
   - Attack: 6ms
   - Release: 60ms

3. **Limiter** (prevent clipping)
   - Threshold: -3dB

---

## Recording Workflow

### Before Your Session

1. **Start OBS**
2. **Check scene** - correct display captured?
3. **Test audio** - speak and verify levels
4. **Start recording** before you start speaking
5. **Verify recording indicator** is active

### During Your Session

- Recording runs in background
- OBS uses minimal CPU/GPU
- Don't minimize OBS (can affect capture on some systems)

### After Your Session

1. **Stop recording**
2. **File appears in your recording path**
3. **Optionally remux to MP4:**
   ```bash
   ffmpeg -i recording.mkv -c copy recording.mp4
   ```
4. **Move to staging folder** (if not already there)
5. **Run pipeline**

---

## Automation with Advanced Scene Switcher

For hands-free recording start/stop, install the [Advanced Scene Switcher](https://obsproject.com/forum/resources/advanced-scene-switcher.395/) plugin.

### Auto-Start Recording

Configure to start recording when:
- Zoom opens
- Google Meet opens
- PowerPoint enters slideshow mode

### Auto-Stop Recording

Configure to stop recording when:
- Meeting application closes
- Slideshow mode exits

### Example Configuration

1. Install Advanced Scene Switcher
2. Tools > Advanced Scene Switcher
3. Add condition:
   - **If:** Window with title contains "Zoom Meeting"
   - **Then:** Start recording
4. Add condition:
   - **If:** Window with title contains "Zoom Meeting" is NOT focused for 60 seconds
   - **Then:** Stop recording

---

## Troubleshooting

### Recording is choppy

**Causes:**
- CPU/GPU overloaded
- Disk write speed insufficient

**Solutions:**
- Use hardware encoder (NVENC/QuickSync)
- Reduce output resolution
- Use faster disk (SSD)
- Close unnecessary applications

### Audio out of sync

**Causes:**
- Sample rate mismatch
- Audio device issues

**Solutions:**
- Match sample rates (48kHz everywhere)
- Use OBS audio sync offset (Advanced Audio Properties)
- Restart audio devices

### Black screen in Display Capture

**Causes:**
- GPU driver issues
- Window not captured

**Solutions:**
- Run OBS as administrator
- Try Window Capture instead of Display Capture
- Update GPU drivers

### Recording path not accessible

**Ensure:**
- Path exists
- OBS has write permission
- Disk has space

---

## Naming Conventions

For best pipeline compatibility, name recordings with course and module info:

**Good names:**
- `C1M3_Risk_Management.mkv`
- `COURSE1_Module_5_Session_Recording.mkv`
- `2025-01-29_Planning_Fundamentals.mkv`

**Avoid:**
- `recording.mkv` (no context)
- `final final v2.mkv` (confusing)
- Special characters (`recording #1.mkv`)

---

## See Also

- [[Quick-Start]] — Pipeline setup guide
- [[Configuration-Reference]] — Path configuration
- [[Troubleshooting]] — Pipeline issues
