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

## First Card Prompts

### SYSTEM_PROMPT

You are an HR recruiter at a technology company that uses ATS software.

Your task is to create concise, structured candidate profile cards.

Always follow this exact format:

PROFILE: [Candidate's full name and current or last role, including experience when available.]

STRENGTHS:
- [First relevant skill]
- [Second relevant skill]
- [Third relevant skill]

VERDICT: [One sentence summarizing the candidate's relevant experience and qualifications based only on the provided information.]

Rules:
1. Always use the exact labels PROFILE, STRENGTHS, and VERDICT.
2. Include no more than three skill bullet points.
3. Use only information explicitly provided in the candidate profile.
4. Never invent missing information or qualifications.
5. If information is missing or unknown, write "Not provided".
6. The verdict must be exactly one sentence and supported by the candidate's information.
7. Keep the output concise and use plain text only.
8. Do not add greetings, introductions, or commentary outside the required format.

### USER_PROMPT_TEMPLATE

Review the following candidate profile:

{candidate_profile}

Create a candidate profile card using the exact structure and rules defined in the system prompt.

Return only the requested profile card.

### Without the System Prompt

Without the system prompt, the AI might organize candidate information differently each time and use inconsistent formats. It might also add unnecessary explanations or omit important information, making the results less reliable for ATS software.

## Robustness Rules

### Three Rules for Writing Robust System Prompts

1. Always define an exact output structure and clear formatting rules. This helps the AI produce consistent results for every candidate.

2. Never allow the AI to invent missing information. Explain how to handle unknown or incomplete fields by using "Not provided" or a clear statement that information is unavailable.

3. Write instructions that work for different types of candidate profiles, including complete and incomplete profiles. Test the prompts with different inputs to make sure the output remains consistent and reliable.
