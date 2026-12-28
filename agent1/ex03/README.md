# Exercise 03 — Three Profiles, One Format

## Format Robustness

### Which Candidate Challenged the Format?

Candidate 3 was the most challenging because the profile contained no available information. The name, current role, experience, education, and skills were all marked as unknown. This tested whether the AI could maintain the required output structure without inventing information.

### How I Handled the Incomplete Profile

I added explicit instructions to both system prompts explaining how to handle missing information. The labeled version uses "Not provided" in the relevant fields, while the prose version clearly explains that the candidate's information and qualifications are unavailable. Both versions state that there is not enough information to assess this candidate.

### How I Adapted the System Prompt for the Prose Version

The labeled version uses fixed fields such as PROFILE, STRENGTHS, and VERDICT. For the prose version, I kept the same information and rules but instructed the AI to write three sentences without labels, headings, or bullet points. This allows the hiring committee to read natural summaries while preserving consistent information and handling missing data correctly.
