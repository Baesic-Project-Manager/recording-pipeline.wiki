# Skills Overview

AI-powered content generation from transcripts.

---

## What Are Skills?

Skills are AI prompts that transform raw transcripts into specific output formats. Each skill takes transcript text and produces a structured deliverable.

| Skill | Input | Output | Purpose |
|-------|-------|--------|---------|
| `youtube-chapters` | SRT (with timestamps) | `_YT_DESC.txt` | Video navigation |
| `lms-recap` | Clean text | `_BB_RECAP.md` | Student announcement |
| `promise-detector` | Clean text | `_PROMISES.json` | Instructor accountability |

Skills run in parallel after transcription completes.

---

## YouTube Chapters

**Purpose:** Generate timestamped chapter markers for YouTube video navigation.

**Input:** SRT transcript with timestamps

**Output Example:**
```
Project Management - Module 2: Risk Management

This session covers risk identification, analysis, and response planning...

CHAPTERS:
0:00 - Introduction and Session Overview
2:45 - What is Project Risk?
8:30 - The ROAM Model Explained
15:20 - Building a Risk Register
28:15 - Risk Response Strategies

KEY TOPICS:
• Risk identification techniques
• ROAM model
• Risk register components
```

> **Screenshot:** Sample `_YT_DESC.txt` output
>
> *Screenshot placeholder — will show actual YouTube description file with chapters formatted for copy/paste.*

**Guidelines:**
- First chapter always at 0:00
- Aim for one chapter every 5-10 minutes
- Chapter titles should be 3-6 words
- Focus on substantive topic changes

---

## LMS Recap

**Purpose:** Generate student-facing announcements for posting to your learning management system.

**Input:** Clean text (filler words removed)

**Output Example:**
```markdown
# Session Recap: Risk Management Fundamentals

Hey everyone!

Great session today covering risk management. Here's what we discussed...

## Key Takeaways
- Risk is any uncertain event that could affect project objectives
- The ROAM model helps categorize and track risks
- Every project needs a living risk register

## Action Items
- Complete the risk register template by Friday
- Review the case study materials

## What's Next
Next session we'll dive into stakeholder management...
```

**Tone:** Conversational, supportive, encouraging

> **Screenshot:** Sample `_BB_RECAP.md` output
>
> *Screenshot placeholder — will show formatted LMS announcement ready for posting.*

---

## Promise Detector

**Purpose:** Extract instructor commitments from lecture content for accountability tracking.

**Input:** Clean text

**Output Example:**
```json
{
  "promises_found": true,
  "count": 3,
  "promises": [
    {
      "task_title": "Share project charter template",
      "context": "I'll post the template to the LMS after class",
      "priority": "Medium"
    },
    {
      "task_title": "Send case study link",
      "context": "That article I mentioned - I'll share the link",
      "priority": "Low"
    }
  ]
}
```

**Detection Patterns:**
- "I'll share/post/send..."
- "I'll get that to you..."
- "Let me find that and..."
- "I'll follow up with..."

> **Screenshot:** Sample `_PROMISES.json` output
>
> *Screenshot placeholder — will show JSON output with detected promises.*

---

## Adding Custom Skills

Skills are defined in `scripts/prompts.py`. To add a new skill:

1. Add the prompt template to `SKILL_PROMPTS` dictionary
2. Define the output format
3. Add the skill name to the pipeline execution list

Example skill structure:
```python
SKILL_PROMPTS = {
    "your-skill-name": """
    You are creating [output type] from a lecture transcript.

    ## Context
    Course: {course_name}
    Module: {module_info}

    ## Transcript
    {transcript}

    ## Task
    [Instructions for the AI]

    ## Output Format
    [Expected structure]
    """
}
```

---

## Performance

| Skill | Typical Duration |
|-------|-----------------|
| YouTube Chapters | ~10 seconds |
| LMS Recap | ~10 seconds |
| Promise Detector | ~10 seconds |
| **Total (parallel)** | **~15 seconds** |

Skills run in parallel, so total time is approximately the longest single skill, not the sum.

---

## See Also

- [[Architecture]] — How skills fit into the pipeline
- [[FAQ]] — Troubleshooting skill execution

---

*For detailed skill specifications, see [docs/skills/](https://github.com/Baesic-Project-Manager/recording-pipeline/tree/master/docs/skills) in the main repo.*
