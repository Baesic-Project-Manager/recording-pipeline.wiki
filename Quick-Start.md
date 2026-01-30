# Quick Start Guide

Get the recording pipeline running in minutes.

---

## Video Demo

> **"Pipeline Demo" (3-5 min)** — Watch the pipeline process a recording and generate all outputs.
>
> *Video coming soon — will be embedded here when available.*
>
> The video shows: Raw recording input, pipeline execution, output file generation, and YouTube chapters in action.

---

## Prerequisites

### 1. Install Required Software

| Software | Purpose | Installation |
|----------|---------|--------------|
| Python 3.10+ | Runtime | [python.org](https://python.org) |
| ffmpeg | Audio extraction | [ffmpeg.org](https://ffmpeg.org) |
| CUDA Toolkit | GPU acceleration | [NVIDIA](https://developer.nvidia.com/cuda-toolkit) |

### 2. Install Python Dependencies

```bash
pip install faster-whisper torch requests
```

### 3. Set Up API Access

```bash
export AI_API_KEY="your-api-key-here"
```

---

## First Run

### Step 1: Clone the Repository

```bash
git clone https://github.com/Baesic-Project-Manager/recording-pipeline.git
cd recording-pipeline
```

### Step 2: Configure Paths

Copy the template:
```bash
cp templates/folder_structure.json config/folder_structure.json
```

Edit `config/folder_structure.json`:
```json
{
  "courses": {
    "YOUR_COURSE": {
      "name": "Your Course Name",
      "code": "YC",
      "modules": {
        "C1M1": "Course 1/Module 1"
      }
    }
  },
  "paths": {
    "recordings_base": "/path/to/your/recordings",
    "staging": "/path/to/staging",
    "job_tickets": "/path/to/job_tickets"
  }
}
```

### Step 3: Process Your First Recording

```bash
python scripts/run_pipeline.py "recording.mkv" \
  --course YOUR_COURSE \
  --module C1M1 \
  --cohort "January 2026"
```

---

## Common Commands

### Manual Metadata Entry

```bash
python scripts/run_pipeline.py "recording.mkv" \
  --course COURSE1 \
  --module M2 \
  --cohort "November 2025" \
  --session 15
```

### Auto-Classification

Let the system extract metadata from verbal announcements:

```bash
python scripts/classify_recording.py "recording.mkv"
```

### Batch Processing

Process all recordings in staging:

```bash
python scripts/classify_recording.py --scan-staging
```

### Reprocess After Failure

If a job fails partway through, delete the job ticket and rerun:

```bash
# Remove the failed job ticket
rm job_tickets/recording_name.json

# Reprocess
python scripts/run_pipeline.py "recording.mkv" --course COURSE1 --module C1M1
```

Use `--skip-transcribe` if transcription already completed:

```bash
python scripts/run_pipeline.py "recording.mkv" --skip-transcribe
```

---

## Verify Your Setup

### Check Dependencies

```bash
# Verify Python version (need 3.10+)
python --version

# Verify faster-whisper installed
python -c "import faster_whisper; print('faster-whisper OK')"

# Verify prompts load
python -c "from scripts.prompts import SKILL_PROMPTS; print('Prompts loaded OK')"
```

### Check GPU Access

```python
import torch
print(torch.cuda.is_available())      # Should be True
print(torch.cuda.get_device_name(0))  # Should show your GPU
```

---

## Getting Help

### Discussions vs Issues

| Use... | For... |
|--------|--------|
| **[Discussions](https://github.com/Baesic-Project-Manager/recording-pipeline/discussions)** | Questions, troubleshooting help, sharing custom skills |
| **Issues** | Bug reports, error messages, specific feature requests |

---

## Next Steps

- [[Architecture]] — Understand how the system works
- [[Skills-Overview]] — Learn about AI content generation
- [[Configuration-Reference]] — Detailed config options
- [[Custom-Skills]] — Build your own skills
- [[FAQ]] — Troubleshoot common issues
