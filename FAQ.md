# FAQ & Troubleshooting

Common questions and solutions.

---

## Installation Issues

### "CUDA not available"

**Symptom:** `torch.cuda.is_available()` returns `False`

**Solutions:**
1. Verify NVIDIA drivers are installed
2. Check CUDA toolkit version matches PyTorch requirements
3. Reinstall PyTorch with CUDA support:
   ```bash
   pip install torch --index-url https://download.pytorch.org/whl/cu118
   ```

### "ffmpeg not found"

**Symptom:** Classification fails with ffmpeg error

**Solutions:**
- Windows: Download from [ffmpeg.org](https://ffmpeg.org), add to PATH
- Mac: `brew install ffmpeg`
- Linux: `sudo apt install ffmpeg`

---

## Runtime Issues

### "FastAPI server not running"

**Symptom:** Pipeline fails at transcription step

**Solution:** Start the transcription server first:
```bash
python scripts/transcribe.py --serve --port 8000
```

Keep this running in a separate terminal while processing recordings.

### "API key not found"

**Symptom:** Skills fail with authentication error

**Solutions:**
1. Set environment variable:
   ```bash
   export AI_API_KEY="your-key"
   ```
2. Or create a `.env` file in project root:
   ```
   AI_API_KEY=your-key
   ```

### "Out of GPU memory"

**Symptom:** Transcription crashes with CUDA OOM error

**Solutions:**
1. Close other GPU-intensive applications
2. Use a smaller Whisper model:
   ```bash
   python scripts/transcribe.py --serve --model medium
   ```
3. Process shorter recordings

---

## Output Quality Issues

### Transcription has repeated phrases/hallucinations

**Cause:** Audio quality issues or silence periods

**Solutions:**
1. Check source audio isn't corrupted
2. Trim long silence periods before processing
3. Try a different Whisper model size

### Chapters have wrong timestamps

**Cause:** SRT timestamps misaligned

**Solutions:**
1. Verify the SRT file has correct timing
2. Re-run transcription if needed
3. Manually adjust critical chapters

### Recap tone seems off

**Cause:** AI prompt may need tuning for your context

**Solutions:**
1. Review `prompts.py` and adjust the system prompt
2. Provide more context about your course style
3. Post-edit the recap for your voice

---

## Classification Issues

### "Low confidence" on every recording

**Cause:** Verbal announcements aren't clear enough

**Solutions:**
1. Start recordings with clear metadata:
   - "Welcome to [Course Name], Module [X]..."
   - "This is session [N] of [Course]..."
2. Use manual metadata entry instead:
   ```bash
   python scripts/run_pipeline.py "recording.mkv" --course COURSE1 --module M2
   ```

### Wrong course/module detected

**Cause:** Classification heard similar content from different course

**Solution:** Always review classification output before confirming. Use `--dry-run` to preview.

---

## File/Path Issues

### "Recording not found"

**Cause:** Path issues or file moved

**Solutions:**
1. Use absolute paths
2. Check the staging folder location in config
3. Verify file extension is recognized (`.mkv`, `.mp4`, `.mov`)

### Outputs going to wrong folder

**Cause:** `folder_structure.json` misconfigured

**Solution:** Review and update:
```json
{
  "paths": {
    "recordings_base": "/correct/path/here",
    "staging": "/correct/staging/path"
  }
}
```

---

## Recovery

### How do I retry a failed job?

```bash
# See what failed
python scripts/run_pipeline.py --retry-failed --dry-run

# Retry all failed jobs
python scripts/run_pipeline.py --retry-failed

# Skip a specific step (e.g., already have transcript)
python scripts/run_pipeline.py "recording.mkv" --skip-transcribe
```

### How do I re-run just one skill?

Currently, skills run as a group. To re-run a single skill:
1. Delete the specific output file (e.g., `_YT_DESC.txt`)
2. Run the pipeline with `--skip-transcribe`

---

## Performance

### How long does processing take?

For a 1-hour recording:

| Stage | Duration |
|-------|----------|
| Classification | ~30 seconds |
| Transcription | ~10 minutes |
| SRT Conversion | ~2 seconds |
| AI Skills (3x) | ~15 seconds |
| **Total** | **~11 minutes** |

### Can I process multiple recordings at once?

The transcription server handles one recording at a time (GPU constraint). However, you can:
1. Queue recordings in the staging folder
2. Use `transcription_watcher.py` for automatic sequential processing

---

## Still Stuck?

1. Check the [Lessons Learned](https://github.com/Baesic-Project-Manager/recording-pipeline/tree/main/lessons-learned) directory in the main repo
2. Start a [discussion on GitHub](https://github.com/Baesic-Project-Manager/recording-pipeline/discussions) with:
   - Error message
   - Command you ran
   - Relevant config snippets
