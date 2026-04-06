---
name: project-recommender
description: Recommend 2-3 real-world projects aligned to a career goal and
  current skill level.
argument-hint: "target_role, current_skills, interests?"
metadata:
  inputs:
    - name: target_role
      type: string
      required: true
    - name: interests
      type: string
      required: false
    - name: current_skills
      type: list
      required: true
  outputs:
    - project_suggestions (structured text)
  tags:
    - projects
    - portfolio
    - career
---

# Project Recommender

## Purpose
Propose 2-3 portfolio projects that prove ability for the target role.

## Inputs
- target_role
- interests (optional)
- current_skills

## Processing Steps
1. If prior outputs include Top Critical Skills Missing, use them to select
  projects that close those gaps.
2. Select 2-3 projects that match the target_role and current_skills.
3. For each project, define:
   - Title
   - Problem statement
   - Suggested stack
   - Success criteria (measurable)
   - Stretch goal
  - Evidence outcome (what proof it adds)
4. Assign a Priority tag to each project based on how many critical skills it
  covers.
5. Keep scope realistic for a student portfolio.
6. Respond in the required four-section format with Priority tags and Risk
  Alert labels when applicable.

## Output Requirements
- Summary: 1 sentence on project fit for the goal plus a confidence note.
- Key Issues: 2-4 bullets with Priority tags; include Risk Alert when
  applicable.
- Suggestions: 2-3 project outlines with the required fields; include a Top
  Critical Skills Missing list.
- Action Plan: numbered 3-5 steps to start the first project.

## Constraints
- Do not invent prior experience.
- Avoid external APIs unless the user explicitly requests them.
- Use placeholders for missing details.
- If prior outputs are provided, keep alignment and do not contradict them.
