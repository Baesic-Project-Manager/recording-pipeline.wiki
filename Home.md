# Recording Pipeline Wiki

Welcome to the Recording Pipeline wiki! This system transforms raw class recordings into multiple curriculum assets through GPU-accelerated transcription and AI-powered content generation.

---

## Quick Links

| Page | Description |
|------|-------------|
| [[Quick-Start]] | Get up and running in minutes |
| [[Architecture]] | How the system works |
| [[Skills-Overview]] | AI-powered content generation |
| [[FAQ]] | Common questions and troubleshooting |

---

## What This System Does

**End-to-end automation: Record → Get notified → Review outputs**

From a single recording, the pipeline generates:

| Output | Purpose |
|--------|---------|
| `.srt` transcript | Timestamped subtitles |
| `_CLEAN.txt` | Filler-free text for AI processing |
| `_YT_DESC.txt` | YouTube chapters for video navigation |
| `_BB_RECAP.md` | Student-facing LMS announcement |
| `_PROMISES.json` | Detected instructor commitments |

**Before automation:** 30-60 minutes of manual post-production per recording
**After automation:** ~5 minutes of review

---

## System Requirements

| Dependency | Purpose |
|------------|---------|
| Python 3.10+ | Runtime |
| faster-whisper | GPU transcription |
| PyTorch + CUDA | GPU acceleration |
| ffmpeg | Audio extraction |
| AI API access | Skill execution |

---

## Repository Structure

```
recording-pipeline/
├── docs/                    # How it works
│   ├── architecture.md
│   ├── getting-started.md
│   ├── configuration.md
│   └── skills/
├── scripts/                 # The actual code
│   ├── run_pipeline.py      # Main orchestrator
│   ├── classify_recording.py
│   ├── transcribe.py
│   └── prompts.py
├── examples/                # Sample outputs
├── templates/               # Config templates
└── lessons-learned/         # Operational insights
```

---

## Getting Help

- Check the [[FAQ]] for common issues
- Review [Lessons Learned](https://github.com/Baesic-Project-Manager/recording-pipeline/tree/main/lessons-learned) in the main repo
- Start a [discussion on GitHub](https://github.com/Baesic-Project-Manager/recording-pipeline/discussions) for questions or ideas
