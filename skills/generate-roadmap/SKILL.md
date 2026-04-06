---
name: generate-roadmap
description: Build a step-by-step learning roadmap from beginner to advanced
  for a target career goal.
argument-hint: "target_role, current_skills, time_horizon, weekly_hours?"
metadata:
  inputs:
    - name: target_role
      type: string
      required: true
    - name: current_skills
      type: list
      required: true
    - name: time_horizon
      type: string
      required: true
    - name: weekly_hours
      type: string
      required: false
  outputs:
    - learning_roadmap (structured text)
  tags:
    - roadmap
    - learning
    - career
---

# Generate Roadmap

## Purpose
Create a clear learning path from beginner to advanced that closes skill gaps
for the target role.

## Inputs
- target_role
- current_skills
- time_horizon
- weekly_hours (optional)

## Processing Steps
1. If prior outputs include Top Critical Skills Missing or gap lists, reuse
  them as the primary target skills.
2. If no prior list is available, identify 6-10 target skills for the role
  using general expectations.
3. Compare current_skills to target skills and select the top 4-6 gaps.
3. Build three phases: Beginner, Intermediate, Advanced.
4. For each phase, include:
   - Goal
   - Key topics (2-4)
  - Practice output (deliverable)
  - Mapped missing skill(s)
5. Allocate effort using time_horizon and weekly_hours. If missing, give a
  default pacing note.
6. Add a Risk Alert if time_horizon is too short for the number of gaps.
7. Respond in the required four-section format with Priority tags and Risk
  Alert labels when applicable.

## Output Requirements
- Summary: 1-2 sentences on the roadmap goal and pacing plus a confidence
  note.
- Key Issues: 3-5 bullets with Priority tags; include Risk Alert when
  applicable.
- Suggestions: 3-7 bullets outlining the roadmap phases; include a Top
  Critical Skills Missing list.
- Action Plan: numbered 3-5 steps the user can start immediately.

## Constraints
- No external links or paid resources.
- Keep steps deterministic and role-aligned.
- Use placeholders for missing inputs.
- If prior outputs are provided, keep alignment and do not contradict them.
