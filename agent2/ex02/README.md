
# Exercise 02 — First Posting

## System Prompt

The system prompt defines the HR role, the required job posting structure, and the priority of factual accuracy over creative style.

## Style Reference

The style reference provides Maya Hassan's writing voice, including her clear, analytical, engaging, and objective tone.

## Why Use a Separate Style Reference?

Keeping the style reference separate from the system prompt makes the instructions easier to organize and reuse. A specific style reference provides a clearer example of the desired voice than simply asking the AI to write in an engaging style.

## Instruction Hierarchy

### Step 1 — Conflicting Instructions

**Prompt:**

Write a job posting for a Customer Success Manager.

The role is full-time and on-site in the Sales and Support team of 8 people.

Required skills: communication skills, CRM experience, and fluent English.

Keep the entire job posting to a maximum of five lines.

At the same time, start with a compelling and engaging opening sentence.

Do not specify which instruction is more important.

**Result:**

Make a difference in every customer interaction as our next Customer Success Manager!

Join our 8-person Sales and Support team in a full-time, on-site role.

You should have strong communication skills, CRM experience, and fluent English.

Help create positive customer experiences and build lasting relationships.

Apply today and become part of our team!

### Step 2 — Explicit Instruction Priority

**Prompt:**

Write a job posting for a Customer Success Manager.

The role is full-time and on-site in the Sales and Support team of 8 people.

Required skills: communication skills, CRM experience, and fluent English.

The job posting must contain no more than five lines. This limit is the highest priority and must never be exceeded.

Within the five-line limit, use a compelling and engaging opening sentence.

Use only the information provided. Do not invent company details or additional requirements.

**Result:**

Make every customer interaction count as our next Customer Success Manager!

Join our 8-person Sales and Support team in a full-time, on-site position.

We require strong communication skills, CRM experience, and fluent English.

Bring your skills to a role focused on supporting customers and building positive relationships.

Apply today!

### Comparison

In Step 1, both instructions were presented without a clear priority, so the AI had to balance the length restriction with the engaging opening. In Step 2, the five-line limit was explicitly given priority, making the instructions clearer and reducing ambiguity.

Explicit instruction hierarchy helps the AI understand which requirements are essential when instructions conflict.
