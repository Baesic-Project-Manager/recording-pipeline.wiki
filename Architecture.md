# Architecture

How the recording pipeline transforms raw recordings into curriculum assets.

---

## Pipeline Overview

The system follows a **capture → transcribe → transform** pattern:

```
┌─────────────────────────────────────────────────────────────────────┐
│  CAPTURE                                                            │
│  OBS Recording → Staging Folder                                     │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│  CLASSIFY (optional)                                                │
│  Extract first 5 min → Whisper → AI → course, module, cohort       │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│  TRANSCRIBE                                                         │
│  Full recording → faster-whisper (GPU) → .srt + .txt               │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│  TRANSFORM                                                          │
│  Transcript → AI Skills (parallel) → Multiple outputs              │
│                                                                     │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                │
│  │  YouTube    │  │    LMS      │  │   Promise   │                │
│  │  Chapters   │  │    Recap    │  │   Detector  │                │
│  └─────────────┘  └─────────────┘  └─────────────┘                │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Core Components

### 1. Classification Agent

**File:** `classify_recording.py`

**Purpose:** Automatically extract metadata from verbal announcements at recording start.

**Process:**
1. Extract first 5 minutes of audio (ffmpeg)
2. Transcribe segment (~30 seconds)
3. Send to AI for classification
4. Extract: course code, module code, cohort, topic

**Confidence Thresholds:**

| Threshold | Action |
|-----------|--------|
| >= 0.85 | Auto-proceed to pipeline |
| 0.60-0.84 | Suggest with confirmation prompt |
| < 0.60 | Require manual input |

---

### 2. Orchestrator

**File:** `run_pipeline.py`

**Purpose:** Coordinate the full post-recording workflow.

**Steps:**
1. **Archive** — Move recording to module folder with canonical name
2. **Job Ticket** — Create tracking file for progress/failure recovery
3. **Transcribe** — Run faster-whisper transcription (GPU-accelerated)
4. **Convert** — Transform SRT to clean text (filler removal)
5. **Skills** — Run AI content generation (parallel)
6. **Review** — Interactive approval of outputs (unless `--skip-review`)

---

### 3. Transcription

**File:** `transcribe.py`

**Technology:**
- faster-whisper (CTranslate2 backend)
- large-v3 model (configurable)
- CUDA acceleration

**Performance:** ~6x realtime on RTX 3080 (1-hour recording ≈ 10 minutes)

**Usage:**
```bash
python scripts/transcribe.py recording.mkv
python scripts/transcribe.py recording.mkv --model medium --prompt gpm
```

---

### 4. SRT Converter

**File:** `convert_srt.py`

**Processing:**
- Remove timestamps and sequence numbers
- Strip filler words (um, uh, like, basically, etc.)
- Merge fragmented sentences
- Add paragraph breaks

---

### 5. AI Skills

**File:** `prompts.py`

Skills run in parallel after transcription:

| Skill | Output | Purpose |
|-------|--------|---------|
| youtube-chapters | `_YT_DESC.txt` | Video navigation |
| lms-recap | `_BB_RECAP.md` | Student announcement |
| promise-detector | `_PROMISES.json` | Instructor commitments |

---

## Data Flow

### File Naming Convention

**Pattern:** `{COURSE}_{MODULE}_{Topic}{SUFFIX}.{ext}`

**Example:**
```
COURSE1_M2_Topic.mkv           # Source recording
COURSE1_M2_Topic.srt           # Timestamped transcript
COURSE1_M2_Topic_CLEAN.txt     # Filler-removed text
COURSE1_M2_Topic_YT_DESC.txt   # YouTube chapters
COURSE1_M2_Topic_BB_RECAP.md   # Student recap
COURSE1_M2_Topic_PROMISES.json # Detected commitments
```

### Folder Structure

```
recordings/
├── _STAGING/              # New recordings land here
├── _JOB_TICKETS/          # Pipeline progress tracking
└── {Course}/
    └── {Module}/
        ├── {recording}.mkv
        ├── {recording}.srt
        └── {recording}_*.* (outputs)
```

---

## Job Tickets

Each pipeline run creates a job ticket for tracking and recovery:

```json
{
  "recording": "recording.mkv",
  "course": "COURSE1",
  "module": "M2",
  "started": "2026-01-20T19:00:00",
  "steps": {
    "archive": "complete",
    "transcribe": "complete",
    "convert": "complete",
    "youtube-chapters": "complete",
    "lms-recap": "failed",
    "promise-detector": "pending"
  }
}
```

**Recovery:**
Delete the job ticket and rerun with `--skip-transcribe` if transcription completed:
```bash
rm job_tickets/recording_name.json
python scripts/run_pipeline.py recording.mkv --skip-transcribe
```

---

## Configuration Files

### folder_structure.json

Path mappings and course definitions:

```json
{
  "courses": {
    "COURSE1": {
      "name": "Course Name",
      "modules": {
        "M2": "Module 2"
      }
    }
  },
  "paths": {
    "staging": "./staging",
    "job_tickets": "./job_tickets"
  }
}
```

### recording_config.json

Transcription and conversion settings:

```json
{
  "transcription": {
    "model": "large-v3",
    "language": "en"
  },
  "srt_conversion": {
    "remove_fillers": true,
    "paragraph_sentence_count": 5
  }
}
```

---

## See Also

- [[Quick-Start]] — Get running quickly
- [[Skills-Overview]] — AI content generation details
- [[FAQ]] — Common issues and solutions

---

*For more detail, see [docs/architecture.md](https://github.com/Baesic-Project-Manager/recording-pipeline/blob/master/docs/architecture.md) in the main repo.*
