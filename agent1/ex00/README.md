# Exercise 00 — Two Layers, One AI

## System Prompt Observations

### Candidate Profile

Name: Alice Martin

Experience: 5 years in marketing.

Skills: SEO, copywriting, project management.

### Test A — Everything in One Message

**Prompt:**

You are an HR recruiter. Summarize this candidate:

Name: Alice Martin. 5 years in marketing.

Skills: SEO, copywriting, project management.

**Result:**

Alice Martin is a marketing professional with five years of experience. Her skills include SEO, copywriting, and project management.

### Test B — System Prompt First, Then User Message

**System Prompt:**

You are an HR recruiter at a tech company that uses ATS software.

You write concise, structured candidate summaries.

Respond in plain text, 3 sentences maximum.

Never add greetings, opinions, or extra commentary.

**User Message:**

Name: Alice Martin. 5 years in marketing.

Skills: SEO, copywriting, project management.

Write a summary.

**Result:**

Alice Martin has 5 years of experience in marketing. Her skills include SEO, copywriting, and project management.

### Comparison

Test A combines the instructions and candidate information in one message, allowing the AI to choose how to organize the summary.

Test B separates the instructions from the candidate information. The system prompt gives the AI a consistent role and response rules, making it more suitable for processing multiple candidate profiles.
