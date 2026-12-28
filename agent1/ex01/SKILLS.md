# SKILLS.md — HR Recruiter

## System Prompt Observations

### Test A result (everything in one message):

Alice Martin is a marketing professional with five years of experience. She has skills in SEO, copywriting, and project management. Her background includes experience in digital marketing and project coordination.

### Test B result (with system prompt):

Alice Martin has 5 years of experience in marketing. Her skills include SEO, copywriting, and project management.

### Why the system prompt approach is more reliable:

Without a system prompt, the AI may produce different summaries and formats for each candidate. A system prompt establishes consistent instructions about the AI's role, writing style, and response format, making it more reliable when processing many profiles.

## Chosen Approach

The system prompt provides fixed instructions that define the AI's role and control its response format. This approach is more reliable when processing many candidate profiles because it helps produce consistent and structured results every time.

---

## Format Tests

**Format A — Labeled fields:**

System prompt used:

You are an HR recruiter. Always respond using these exact fields:

PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]

Never add anything outside these three fields.

Result:

PROFILE: Sophie Bernard is a customer support manager with 3 years of experience and a Bachelor in Business Administration.

STRENGTHS: Her skills include conflict resolution, CRM tools, and fluent English.

WATCH OUT: No measurable achievements are provided in the candidate profile.

**Format B — Bullet list:**

System prompt used:

You are an HR recruiter. Always respond with a bullet list only.
No introduction, no conclusion.
Each bullet is one sentence maximum.

Result:

- Sophie Bernard has 3 years of experience as a customer support manager.
- Her skills include conflict resolution, CRM tools, and fluent English.
- She holds a Bachelor in Business Administration.

**Format C — One-line verdict:**

System prompt used:

You are an HR recruiter. Respond with exactly one sentence.
Start with SHORTLIST or PASS followed by a colon and your reason.

Result:

SHORTLIST: Sophie Bernard has three years of customer support management experience, relevant conflict-resolution and CRM skills, fluent English, and a degree in Business Administration.

**My recommendation to the hiring committee:**

I recommend Format A because its fixed field names make the information easier for ATS software to identify and extract. It also provides a consistent structure for comparing candidate profiles and identifying missing information.

## Chosen Format

You are an HR recruiter. Always respond using these exact fields:

PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]

Never add anything outside these three fields.

I chose this format because labeled fields provide consistent, structured information that ATS software can parse reliably.

**My recommendation to the hiring committee:**
I recommend Format A because its fixed field names make the information easier for ATS software to identify and extract. It also provides a consistent structure for comparing candidate profiles and identifying missing information.

## Chosen Format

You are an HR recruiter. Always respond using these exact fields:

PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]

Never add anything outside these three fields.

I chose this format because labeled fields provide consistent, structured information that ATS software can parse reliably.
---

## First Card

**System prompt used in profile.py:**
(paste here)

**User prompt template used in profile.py:**
(paste here)

**What would happen without the system prompt:**
(2 sentences)

---

## Format Robustness

**Which candidate broke my format:**
(describe what happened)

**How I handled the incomplete profile:**
(describe your fix)

**How I adapted for the prose version:**
(describe the change in your system prompt)

**3 rules for writing a robust system prompt:**

1. (rule one)
2. (rule two)
3. (rule three)
