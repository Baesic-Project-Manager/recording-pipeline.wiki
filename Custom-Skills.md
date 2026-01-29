# Custom Skills

How to add, modify, and test AI-powered skills in the recording pipeline.

---

## Overview

Skills are AI-powered content generation tasks that transform transcripts into useful outputs. The pipeline includes four built-in skills:

| Skill | Input | Output | Purpose |
|-------|-------|--------|---------|
| `youtube-chapters` | SRT (with timestamps) | `_YT_DESC.txt` | Video chapters for YouTube |
| `blackboard-recap` | Clean text | `_BB_RECAP.md` | Student recap for LMS |
| `promise-detector` | Clean text | `_PROMISES.json` | Instructor commitments |
| `classification` | First 5 min transcript | JSON metadata | Course/module identification |

All skills live in `scripts/prompts.py`.

---

## How Skills Work

### The Flow

```
Recording → Transcription → Skill Execution → Output Files
                              │
                              ├─ Load prompt template
                              ├─ Insert transcript + context
                              ├─ Call AI API
                              └─ Save formatted output
```

### Skill Anatomy

Each skill consists of:

1. **Prompt template** — Instructions for the AI with placeholders
2. **Input type** — What transcript format it needs (`srt` or `clean`)
3. **Output suffix** — How to name the output file
4. **Default parameters** — Context variables that get filled in

Example from `prompts.py`:

```python
YOUTUBE_CHAPTERS_PROMPT = """You are a YouTube chapter generator...

COURSE CONTEXT:
- Course: {course_name}
- Module/Session: {module_info}

REQUIREMENTS:
1. Create a video title...
2. Write an opening paragraph...
3. Generate chapter timestamps...

TRANSCRIPT:
{transcript}"""
```

The `{placeholders}` get replaced with actual values at runtime.

---

## Adding a New Skill

### Step 1: Define the Prompt

Add a new prompt constant to `scripts/prompts.py`:

```python
# =============================================================================
# Study Guide Generator (CUSTOM)
# =============================================================================
# Input: Clean text (no timestamps)
# Output: Markdown study guide

STUDY_GUIDE_PROMPT = """You are a study guide generator for educational content.

Given the following lecture transcript, create a student study guide.

CONTEXT:
- Course: {course_name}
- Module/Session: {module_info}

REQUIREMENTS:
1. Extract 5-7 key concepts covered
2. Define each concept in 1-2 sentences
3. List 3-5 potential exam questions
4. Identify any formulas, frameworks, or models mentioned
5. Note any recommended readings or resources mentioned

OUTPUT FORMAT:

# Study Guide: {module_info}

## Key Concepts

### [Concept 1]
[Definition]

### [Concept 2]
[Definition]

## Review Questions

1. [Question]
2. [Question]
3. [Question]

## Frameworks & Models

- [Framework/Model name]: [Brief description]

## Resources Mentioned

- [Resource]

IMPORTANT: Output ONLY the formatted study guide. Do NOT wrap in backticks.

TRANSCRIPT:
{transcript}"""
```

### Step 2: Register the Skill

Add to the skill registry at the bottom of `prompts.py`:

```python
SKILL_PROMPTS = {
    "youtube-chapters": YOUTUBE_CHAPTERS_PROMPT,
    "blackboard-recap": BLACKBOARD_RECAP_PROMPT,
    "promise-detector": PROMISE_DETECTOR_PROMPT,
    "classification": CLASSIFICATION_PROMPT,
    "study-guide": STUDY_GUIDE_PROMPT,  # NEW
}

SKILL_DEFAULTS = {
    # ... existing skills ...
    "study-guide": {
        "input_type": "clean",  # No timestamps needed
        "output_suffix": "_STUDY_GUIDE.md",
    },
}
```

### Step 3: Test the Skill

Run the skill on a test transcript:

```bash
python scripts/run_pipeline.py test_recording.mkv --skills study-guide --dry-run
```

Or test with a real transcript:

```bash
python scripts/run_skill.py study-guide /path/to/transcript_CLEAN.txt
```

---

## Modifying Existing Skills

### Safe Modifications

These changes are safe to make:

| Change | Example |
|--------|---------|
| Adjust word counts | "400-500 words" → "300-400 words" |
| Change formatting | Add/remove emoji, adjust headings |
| Tweak tone | "professional" → "friendly and approachable" |
| Add context fields | Add `{instructor_name}` placeholder |

### Risky Modifications

These require careful testing:

| Change | Risk |
|--------|------|
| Changing output structure | May break downstream parsing |
| Removing required fields | Pipeline may fail |
| Changing input type | Mismatched transcript format |
| Major prompt rewrites | Unpredictable AI behavior |

### Modification Process

1. **Copy the original** — Keep a backup
2. **Make incremental changes** — One thing at a time
3. **Test with real transcripts** — Use actual recordings
4. **Compare outputs** — Original vs. modified
5. **Document changes** — Note what you changed and why

---

## Prompt Engineering Guidelines

### Structure That Works

```python
SKILL_PROMPT = """You are a [ROLE] for [DOMAIN].

Given the following [INPUT TYPE], [ACTION].

CONTEXT:
- [Variable]: {placeholder}
- [Variable]: {placeholder}

REQUIREMENTS:
1. [Specific requirement]
2. [Specific requirement]
3. [Specific requirement]

OUTPUT FORMAT:
[Exact format you want, with examples]

IMPORTANT: [Output constraints - no backticks, start directly, etc.]

[INPUT LABEL]:
{transcript}"""
```

### Effective Requirements

**Good requirements:**
- "Target 15-25 chapters for recordings over 1 hour"
- "Use Title Case for headings"
- "First chapter must be 0:00"

**Vague requirements:**
- "Make it good"
- "Include relevant information"
- "Be professional"

### Output Format Control

The AI needs explicit instructions about output format:

```python
IMPORTANT: Output ONLY the formatted [output type].
Do NOT wrap in backticks or code blocks.
Do NOT include any preamble like "Here is" or "Okay".
Start directly with [first element].
```

Without this, AI often adds unwanted commentary or formatting.

---

## Testing Custom Skills

### Manual Testing

```bash
# Test with dry-run (no API calls)
python scripts/run_pipeline.py recording.mkv --skills study-guide --dry-run

# Test single skill with existing transcript
python scripts/run_skill.py study-guide /path/to/transcript_CLEAN.txt

# Compare output to expectations
diff expected_output.md actual_output.md
```

### Test Cases to Cover

| Test Case | What It Checks |
|-----------|---------------|
| Short transcript (5 min) | Handles minimal content |
| Long transcript (90+ min) | Handles large inputs |
| Multiple topics | Correctly identifies sections |
| Missing context | Graceful degradation |
| Edge cases | Technical terms, names, etc. |

### Quality Checklist

- [ ] Output format matches specification
- [ ] All required sections are present
- [ ] No AI "preamble" or commentary
- [ ] Placeholders are correctly replaced
- [ ] Output is useful (spot check content)

---

## Skill Input Types

### SRT Input (`input_type: "srt"`)

Used when timestamps matter (e.g., YouTube chapters):

```
1
00:00:00,000 --> 00:00:05,000
Welcome to tonight's session on planning fundamentals.

2
00:00:05,000 --> 00:00:12,000
We're going to cover the six core components of effective planning.
```

### Clean Input (`input_type: "clean"`)

Used when timestamps aren't needed:

```
Welcome to tonight's session on planning fundamentals. We're going
to cover the six core components of effective planning.
```

### Choosing Input Type

| Use SRT when... | Use Clean when... |
|-----------------|-------------------|
| Output needs timestamps | No timestamp references needed |
| Time-based navigation | Text-only analysis |
| YouTube chapters | Summaries, recaps, study guides |
| Timestamp-linked content | Promise detection |

---

## Advanced: Skill Chaining

Some workflows benefit from running skills in sequence:

```
Recording
    │
    ▼
Classification (first) ──► Provides course/module context
    │
    ▼
YouTube Chapters ──► Uses course context
    │
    ▼
LMS Recap ──► Uses course context + session number
    │
    ▼
Promise Detector ──► Uses cohort context
```

The pipeline handles this automatically when you run multiple skills.

---

## Troubleshooting

### "Output looks wrong"

**Symptom:** AI adds unwanted text, uses wrong format

**Solutions:**
- Add explicit output constraints to prompt
- Provide clearer format examples
- Test with different transcripts to confirm pattern

### "Missing placeholders"

**Symptom:** Output contains `{course_name}` literally

**Solutions:**
- Check placeholder names match exactly
- Verify context is passed to skill execution
- Add fallback defaults in `SKILL_DEFAULTS`

### "Skill not found"

**Symptom:** `Unknown skill: my-skill`

**Solutions:**
- Verify skill is added to `SKILL_PROMPTS` dict
- Check skill name matches exactly (case-sensitive)
- Restart pipeline after changes

### "Output is truncated"

**Symptom:** Long transcripts produce incomplete output

**Solutions:**
- Use transcript sampling (pipeline does this automatically)
- Add "cover ENTIRE content" instruction to prompt
- Increase max tokens in API call

---

## Example: Complete Custom Skill

Here's a complete example of adding a "Key Quotes" skill:

```python
# =============================================================================
# Key Quotes Extractor
# =============================================================================
# Input: Clean text (no timestamps)
# Output: Markdown list of notable quotes

KEY_QUOTES_PROMPT = """You are a quote curator for educational content.

Given the following lecture transcript, extract 5-10 memorable or important
quotes from the instructor.

CONTEXT:
- Course: {course_name}
- Module/Session: {module_info}

REQUIREMENTS:
1. Select quotes that capture key insights or memorable phrasing
2. Include exact wording (minor cleanup for readability is OK)
3. Provide brief context for each quote (1 sentence)
4. Avoid generic statements - focus on distinctive insights
5. Include a mix of conceptual and practical quotes

OUTPUT FORMAT:

# Notable Quotes: {module_info}

> "[Exact quote]"

*Context: [Brief explanation of what this refers to]*

---

> "[Exact quote]"

*Context: [Brief explanation]*

---

[5-10 quotes total]

IMPORTANT: Output ONLY the formatted quotes. Do NOT wrap in backticks.
Start directly with the # heading.

TRANSCRIPT:
{transcript}"""

# Add to registries:
SKILL_PROMPTS["key-quotes"] = KEY_QUOTES_PROMPT

SKILL_DEFAULTS["key-quotes"] = {
    "input_type": "clean",
    "output_suffix": "_QUOTES.md",
}
```

---

## See Also

- [[Skills-Overview]] — Overview of built-in skills
- [[Architecture]] — How the pipeline works
- [[Configuration-Reference]] — Setting up the pipeline
