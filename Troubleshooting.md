# Troubleshooting

Common issues and their solutions.

---

## Installation Issues

### CUDA not detected

**Symptoms:**
- `torch.cuda.is_available()` returns `False`
- Transcription runs on CPU (very slow)
- Warning: "Running on CPU, this will be slow"

**Solutions:**

1. **Verify NVIDIA drivers are installed:**
   ```bash
   nvidia-smi
   ```
   If this fails, install drivers from [NVIDIA](https://www.nvidia.com/drivers).

2. **Check CUDA toolkit version matches PyTorch:**
   ```bash
   nvcc --version
   ```

3. **Reinstall PyTorch with CUDA support:**
   ```bash
   # For CUDA 12.1
   pip install torch --index-url https://download.pytorch.org/whl/cu121

   # For CUDA 11.8
   pip install torch --index-url https://download.pytorch.org/whl/cu118
   ```

4. **Verify installation:**
   ```python
   import torch
   print(torch.cuda.is_available())      # Should be True
   print(torch.cuda.get_device_name(0))  # Should show your GPU
   ```

---

### ffmpeg not found

**Symptoms:**
- `FileNotFoundError: ffmpeg`
- Pipeline fails at audio extraction step
- "ffmpeg not found in PATH"

**Solutions:**

1. **Install ffmpeg:**
   - **Windows:** Download from [ffmpeg.org](https://ffmpeg.org/download.html) and add to PATH
   - **macOS:** `brew install ffmpeg`
   - **Linux:** `sudo apt install ffmpeg` or `sudo dnf install ffmpeg`

2. **Set explicit path (if not in PATH):**
   ```bash
   export FFMPEG_PATH=/path/to/ffmpeg
   ```

3. **Verify installation:**
   ```bash
   ffmpeg -version
   ```

---

### Python version incompatibility

**Symptoms:**
- `SyntaxError` on import
- `ModuleNotFoundError` for standard library modules
- Type hint errors

**Solutions:**

1. **Check Python version (need 3.10+):**
   ```bash
   python --version
   ```

2. **Create virtual environment with correct version:**
   ```bash
   python3.10 -m venv venv
   source venv/bin/activate  # or venv\Scripts\activate on Windows
   pip install -r requirements.txt
   ```

---

## Runtime Errors

### "Config not found"

**Error:**
```
FATAL: Folder structure config not found
```

**Cause:** `folder_structure.json` not in expected location

**Solutions:**

1. **Copy template to config folder:**
   ```bash
   cp templates/folder_structure.json config/
   ```

2. **Set explicit path via environment:**
   ```bash
   export FOLDER_STRUCTURE_PATH=/path/to/config.json
   ```

3. **Verify file exists:**
   ```bash
   ls config/folder_structure.json
   ```

---

### "Unknown course"

**Error:**
```
Unknown course: XYZ. Known courses: ['COURSE1', 'COURSE2']
```

**Cause:** Course identifier not defined in configuration

**Solution:** Add course definition to `folder_structure.json`:

```json
{
  "courses": {
    "XYZ": {
      "name": "Your New Course",
      "code": "XYZ",
      "modules": {
        "M1": "Module 1",
        "M2": "Module 2"
      }
    }
  }
}
```

---

### "Invalid module code"

**Error:**
```
Invalid module code 'M3'. Expected format: C#M#
```

**Cause:** Module format doesn't match course type (nested vs flat)

**Solutions:**

| Course Type | Expected Format | Example |
|-------------|-----------------|---------|
| Nested | `C#M#` | `C1M3` |
| Flat | `Module #` or `M#` | `Module 5` or `M5` |
| Session | `Session #` | `Session 3` |

Check your course configuration to see which format it expects.

---

### API authentication failed

**Error:**
```
401 Unauthorized
Error: Invalid API key
```

**Solutions:**

1. **Check API key is set:**
   ```bash
   echo $AI_API_KEY
   ```

2. **Verify key format is correct:**
   - No leading/trailing whitespace
   - Correct prefix for your provider

3. **Check API URL matches your provider:**
   ```bash
   echo $AI_API_URL
   ```

4. **Verify key hasn't expired or been revoked**

5. **Test with a simple API call:**
   ```bash
   curl -H "Authorization: Bearer $AI_API_KEY" \
     $AI_API_URL/models
   ```

---

### Rate limiting errors

**Error:**
```
429 Too Many Requests
Rate limit exceeded
```

**Solutions:**

1. **Wait and retry:** Rate limits typically reset within minutes. Simply rerun the command.

2. **Use `--skip-transcribe`** if transcription completed before rate limit:
   ```bash
   python scripts/run_pipeline.py recording.mkv --skip-transcribe
   ```

3. **Process recordings sequentially** rather than in parallel to reduce API load.

---

## Transcription Issues

### Transcription very slow

**Cause:** Running on CPU instead of GPU

**Solutions:**

1. **Verify GPU is detected** (see CUDA section above)

2. **Check `WHISPER_DEVICE` isn't forced to CPU:**
   ```bash
   unset WHISPER_DEVICE
   ```

3. **Close other GPU-intensive applications**

4. **Check GPU memory isn't exhausted:**
   ```bash
   nvidia-smi
   ```

**Expected speeds:**
| Hardware | 1 hour audio |
|----------|--------------|
| GPU (RTX 3080) | ~5-10 minutes |
| CPU | ~60+ minutes |

---

### Poor transcript accuracy

**Symptoms:**
- Names consistently misspelled
- Technical terms garbled
- Missing or wrong words

**Causes and Solutions:**

1. **Background noise in recording:**
   - Use noise reduction in OBS
   - Record in quieter environment

2. **Multiple speakers talking over each other:**
   - Pause between speakers
   - Use push-to-talk if possible

3. **Domain-specific vocabulary not recognized:**

   Add vocabulary hints to `recording_config.json`:
   ```json
   {
     "domain_prompts": {
       "your_course": "ROAM model, Gantt chart, WBS, critical path, RACI matrix"
     }
   }
   ```

4. **Try higher accuracy settings** (slower):
   ```json
   {
     "transcription": {
       "beam_size": 10,
       "best_of": 5
     }
   }
   ```

---

### Transcription stops early

**Symptoms:**
- Transcript ends before video does
- Missing last portion of content

**Cause:** Audio extraction or processing issue

**Solutions:**

1. **Check audio duration matches video:**
   ```bash
   ffprobe -v error -show_entries format=duration recording.mkv
   ```

2. **Re-extract audio manually and transcribe:**
   ```bash
   ffmpeg -i recording.mkv -vn -acodec pcm_s16le audio.wav
   python scripts/transcribe.py audio.wav
   ```

3. **Try a smaller Whisper model** (uses less memory):
   ```bash
   python scripts/transcribe.py recording.mkv --model medium
   ```

---

## Skill Output Issues

### Chapters don't cover full video

**Cause:** Content sampling missed later sections

**Solutions:**

1. **Verify transcript covers full duration**

2. **Increase sampling in youtube-chapters skill:**
   Edit `prompts.py` to increase context window

3. **Manually review and add missing chapters**

---

### Recap missing key topics

**Cause:** AI summarization focused on less important content

**Solutions:**

1. **Review transcript for coverage:**
   - Is the topic actually mentioned?
   - How much time was spent on it?

2. **Manually edit recap output:**
   The `_BB_RECAP.md` file is meant to be reviewed and edited

3. **Adjust prompt guidance:**
   Add specific topics to include in `prompts.py`

---

### Promises detecting false positives

**Symptoms:**
- Conversational phrases flagged as promises
- Hypothetical statements marked as commitments

**Cause:** Broad detection patterns

**Solutions:**

1. **Review and filter `_PROMISES.json` manually**

2. **Adjust detection patterns in prompts:**
   Make patterns more specific to reduce false positives

3. **Add exclusion patterns:**
   ```python
   EXCLUDE_PATTERNS = [
       "I'll tell you what",
       "I'll be honest",
   ]
   ```

---

## Job Ticket Issues

### Job stuck in processing

**Symptoms:**
- Job shows "in_progress" but nothing is happening
- Pipeline appears hung

**Cause:** Previous run crashed mid-execution

**Solutions:**

1. **Check job ticket for last completed step:**
   ```bash
   cat job_tickets/recording_name.json
   ```

2. **Delete job ticket and reprocess:**
   ```bash
   rm job_tickets/recording_name.json
   python scripts/run_pipeline.py recording.mkv --course COURSE1 --module C1M1
   ```

3. **Use `--skip-transcribe`** if transcription completed:
   ```bash
   python scripts/run_pipeline.py recording.mkv --skip-transcribe
   ```

---

### Duplicate outputs

**Symptoms:**
- Multiple versions of same output file
- Conflicting content in outputs

**Cause:** Job ran multiple times

**Solutions:**

1. **Check job ticket timestamps:**
   ```bash
   cat job_tickets/recording_name.json
   ```

2. **Delete duplicates, keep most recent**

3. **Prevent future duplicates:**
   - Check for existing job ticket before running
   - Use `--dry-run` to preview before processing

---

### Job tickets filling up disk

**Cause:** Old job tickets accumulating

**Solution:** Archive or delete old tickets:

```bash
# Archive tickets older than 30 days
find job_tickets/ -name "*.json" -mtime +30 -exec mv {} archive/ \;

# Or delete them
find job_tickets/ -name "*.json" -mtime +30 -delete
```

---

## Getting More Help

If your issue isn't covered here:

1. **Search existing issues:** [GitHub Issues](https://github.com/Baesic-Project-Manager/recording-pipeline/issues)

2. **Ask in Discussions:** [GitHub Discussions](https://github.com/Baesic-Project-Manager/recording-pipeline/discussions)

3. **Include in your report:**
   - Exact error message
   - Command you ran
   - Operating system
   - Python version
   - GPU model (if applicable)

---

## See Also

- [[Quick-Start]] — Initial setup guide
- [[Configuration-Reference]] — Detailed config options
- [[FAQ]] — Common questions
