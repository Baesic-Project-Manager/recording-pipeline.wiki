# Configuration Reference

Complete reference for configuring the recording pipeline.

---

## Overview

The pipeline uses two main configuration files:

| File | Purpose | Required? |
|------|---------|-----------|
| `folder_structure.json` | Course definitions and output paths | Yes |
| `recording_config.json` | Advanced transcription settings | No (has defaults) |

Plus environment variables for API keys and runtime options.

---

## folder_structure.json

The single source of truth for course definitions and where files go.

### Minimal Example

```json
{
  "courses": {
    "COURSE1": {
      "name": "My Course",
      "base_path": "/path/to/recordings/COURSE1",
      "module_pattern": "Module {module_num}",
      "classification": {
        "module_format": "Module #",
        "verbal_patterns": ["my course", "module {n}"]
      }
    }
  },
  "paths": {
    "staging": "/path/to/staging",
    "job_tickets": "/path/to/job_tickets"
  }
}
```

### Full Schema

```json
{
  "courses": {
    "COURSE_CODE": {
      "name": "Human-readable course name",
      "base_path": "/absolute/path/to/recording/storage",
      "module_pattern": "Module {module_num}",
      "folders": {
        "C1": "Course 1 - Foundations",
        "C2": "Course 2 - Intermediate"
      },
      "classification": {
        "module_format": "C#M#",
        "verbal_patterns": ["course name", "course {n} module {m}"],
        "active_cohorts": ["Fall 2025", "Spring 2026"]
      }
    }
  },
  "paths": {
    "staging": "/path/to/staging",
    "universal_staging": "/path/to/universal_staging",
    "job_tickets": "/path/to/job_tickets"
  },
  "naming_conventions": {
    "recording": "{COURSE}_{MODULE}_{Topic}.{ext}",
    "srt": "{COURSE}_{MODULE}_{Topic}.srt",
    "clean": "{COURSE}_{MODULE}_{Topic}_CLEAN.txt",
    "youtube": "{COURSE}_{MODULE}_{Topic}_YT_DESC.txt",
    "recap": "{COURSE}_{MODULE}_{Topic}_BB_RECAP.md",
    "promises": "{COURSE}_{MODULE}_{Topic}_PROMISES.json"
  }
}
```

### Course Types

**Nested structure** (has `folders` dict):
- Uses hierarchical course/module codes like `C1M3`
- Example: A program with 3 courses, each with multiple modules
- Recording goes into `base_path/C1/Module 3/`

**Flat structure** (no `folders` dict):
- Uses simple module identifiers like `Module 5` or `Session 3`
- Example: A standalone course with numbered sessions
- Recording goes into `base_path/Module 5/`

### Field Reference

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Human-readable course name for AI prompts |
| `base_path` | string | Absolute path where recordings are stored |
| `module_pattern` | string | Template for folder names, `{module_num}` gets replaced |
| `folders` | object | Optional mapping of course codes to folder names |
| `classification.module_format` | string | How users/instructors reference modules verbally |
| `classification.verbal_patterns` | array | Phrases that identify this course in transcripts |
| `classification.active_cohorts` | array | Current cohort names for LMS recaps |

---

## recording_config.json (Optional)

Advanced transcription settings. If not present, defaults are used.

### Example

```json
{
  "transcription": {
    "default_model": "large-v3",
    "default_gpu": 0,
    "default_language": "en",
    "compute_type": "float16",
    "vad_settings": {
      "enabled": true,
      "min_silence_duration_ms": 500,
      "speech_pad_ms": 400
    },
    "accuracy_settings": {
      "beam_size": 10,
      "best_of": 5,
      "condition_on_previous_text": false,
      "temperature": 0
    },
    "domain_prompts": {
      "course1": "project management, RACI chart, stakeholder...",
      "generic": "educational content, lecture, presentation"
    }
  },
  "paths": {
    "transcripts_output": "/path/to/transcripts"
  },
  "output_organization": {
    "create_month_folders": true,
    "month_folder_format": "%B %Y"
  }
}
```

### Transcription Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `default_model` | `large-v3` | Whisper model size |
| `default_gpu` | `0` | GPU index for CUDA |
| `default_language` | `en` | Language code |
| `compute_type` | `float16` | GPU compute precision |

### VAD Settings (Voice Activity Detection)

| Setting | Default | Description |
|---------|---------|-------------|
| `enabled` | `true` | Use VAD filtering |
| `min_silence_duration_ms` | `500` | Min silence to split segments |
| `speech_pad_ms` | `400` | Padding around detected speech |

### Accuracy Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `beam_size` | `10` | Beam search width (higher = more accurate, slower) |
| `best_of` | `5` | Candidates per temperature |
| `condition_on_previous_text` | `false` | Use previous text as context |
| `temperature` | `0` | Sampling temperature (0 = deterministic) |

### Domain Prompts

Provide context-specific vocabulary to improve transcription accuracy:

```json
"domain_prompts": {
  "project_management": "RACI, stakeholder, deliverable, scope creep, WBS",
  "data_science": "pandas, scikit-learn, DataFrame, regression, classification"
}
```

---

## Environment Variables

### Required

| Variable | Description | Example |
|----------|-------------|---------|
| `AI_API_KEY` | API key for AI backend | `sk-ant-...` |

### Optional

| Variable | Default | Description |
|----------|---------|-------------|
| `AI_API_URL` | `https://api.anthropic.com/v1/messages` | AI API endpoint |
| `AI_MODEL` | `claude-3-5-sonnet-20241022` | Model for skills |
| `FOLDER_STRUCTURE_PATH` | `../config/folder_structure.json` | Config file path |
| `TRANSCRIPT_DIR` | `./transcripts` | Default transcript output |
| `JOB_TICKET_DIR` | `./job_tickets` | Pipeline tracking files |
| `WHISPER_GPU` | `0` | GPU index |
| `WHISPER_DEVICE` | `cuda` | Device (`cuda` or `cpu`) |
| `FFMPEG_PATH` | `ffmpeg` | Path to ffmpeg |

### Setting Environment Variables

**Linux/macOS:**
```bash
export AI_API_KEY="sk-ant-..."
export FOLDER_STRUCTURE_PATH="/path/to/folder_structure.json"
```

**Windows (PowerShell):**
```powershell
$env:AI_API_KEY = "sk-ant-..."
$env:FOLDER_STRUCTURE_PATH = "C:\path\to\folder_structure.json"
```

**Using .env file:**
```bash
# .env
AI_API_KEY=sk-ant-...
FOLDER_STRUCTURE_PATH=/path/to/folder_structure.json
```

---

## AI Backend Options

The pipeline supports Anthropic-compatible APIs:

| Backend | API URL | Notes |
|---------|---------|-------|
| Anthropic (Claude) | `https://api.anthropic.com/v1/messages` | Default, most reliable |
| MiniMax | `https://api.minimax.io/anthropic/v1/messages` | Anthropic-compatible |
| Local (Ollama) | Requires code modification | For offline use |

---

## Path Configuration Examples

### Single Course Setup

```json
{
  "courses": {
    "MYCLASS": {
      "name": "Introduction to Data Science",
      "base_path": "D:/Recordings/DataScience",
      "module_pattern": "Week {module_num}",
      "classification": {
        "module_format": "Week #",
        "verbal_patterns": ["data science", "week {n}"],
        "active_cohorts": ["Spring 2026"]
      }
    }
  },
  "paths": {
    "staging": "D:/Recordings/Staging",
    "job_tickets": "D:/Recordings/JobTickets"
  }
}
```

### Multi-Course Program

```json
{
  "courses": {
    "CERT": {
      "name": "Professional Certificate Program",
      "base_path": "D:/Recordings/Certificate",
      "module_pattern": "Module {module_num}",
      "folders": {
        "C1": "Course 1 - Foundations",
        "C2": "Course 2 - Intermediate",
        "C3": "Course 3 - Advanced",
        "Supp": "Supplemental Sessions"
      },
      "classification": {
        "module_format": "C#M#",
        "verbal_patterns": ["certificate program", "course {n} module {m}"],
        "active_cohorts": ["Fall 2025", "Spring 2026"]
      }
    }
  },
  "paths": {
    "staging": "D:/Recordings/Staging",
    "universal_staging": "D:/Recordings/UniversalStaging",
    "job_tickets": "D:/Recordings/JobTickets"
  }
}
```

---

## Common Configuration Issues

### "Config not found"

```
FATAL: Folder structure config not found: /path/to/folder_structure.json
```

**Solutions:**
1. Copy template: `cp templates/folder_structure.json config/folder_structure.json`
2. Set explicit path: `export FOLDER_STRUCTURE_PATH=/absolute/path/to/config.json`

### "Unknown course"

```
Unknown course: XYZ. Known courses: ['COURSE1', 'COURSE2']
```

**Solution:** Add course definition to `folder_structure.json`.

### "Invalid module code"

```
Invalid module code 'M3' for CERT. Expected format: C#M# (e.g., C1M3)
```

**Solution:** Use the correct format for that course type. Nested courses use `C#M#`, flat courses use `Module #` or `Session #`.

### "Path does not exist"

```
ERROR: base_path does not exist: D:/Recordings/Course
```

**Solution:** Create the directory or fix the path in config.

---

## See Also

- [[Quick-Start]] — Get running quickly
- [[Architecture]] — How the system works
- [docs/configuration.md](https://github.com/Baesic-Project-Manager/recording-pipeline/blob/master/docs/configuration.md) — Full configuration documentation in repo
