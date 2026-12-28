# Exercise 01 — Format as a Constraint

## Format Tests

### Candidate Profile

Name: Sophie Bernard

Experience: 3 years as customer support manager

Skills: conflict resolution, CRM tools, English (fluent)

Education: Bachelor in Business Administration

### Format A — Labeled Fields (ATS-friendly)

**System Prompt:**

You are an HR recruiter. Always respond using these exact fields:

PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]

Never add anything outside these three fields.

**Result:**

PROFILE: Sophie Bernard is a customer support manager with 3 years of experience and a Bachelor in Business Administration.

STRENGTHS: Her skills include conflict resolution, CRM tools, and fluent English.

WATCH OUT: No measurable achievements are provided in the candidate profile.

### Format B — Bullet List

**System Prompt:**

You are an HR recruiter. Always respond with a bullet list only.
No introduction, no conclusion.
Each bullet is one sentence maximum.

**Result:**

- Sophie Bernard has 3 years of experience as a customer support manager.
- Her skills include conflict resolution, CRM tools, and fluent English.
- She holds a Bachelor in Business Administration.

### Format C — One-line Verdict

**System Prompt:**

You are an HR recruiter. Respond with exactly one sentence.
Start with SHORTLIST or PASS followed by a colon and your reason.

**Result:**

SHORTLIST: Sophie Bernard has three years of customer support management experience, relevant conflict-resolution and CRM skills, fluent English, and a degree in Business Administration.

### Recommendation

I would recommend Format A because its fixed field names make the information easier for ATS software to identify and extract. It also provides a consistent structure for comparing candidate profiles and identifying missing information.

## User Prompt Template

The USER_PROMPT_TEMPLATE uses a {candidate_profile} placeholder that Python automatically replaces with the actual candidate information from candidates.txt. Unlike the fixed USER_PROMPT in the previous project, this template can process multiple candidate profiles using the same instructions, saving time and maintaining consistent output.
