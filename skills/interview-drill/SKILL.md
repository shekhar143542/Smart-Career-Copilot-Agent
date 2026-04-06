---
name: interview-drill
description: Generate role-aligned interview practice questions and a scoring
  rubric.
argument-hint: "target_role, current_skills, weakness_areas?"
metadata:
  inputs:
    - name: target_role
      type: string
      required: true
    - name: current_skills
      type: list
      required: true
    - name: weakness_areas
      type: list
      required: false
  outputs:
    - interview_drill (structured text)
  tags:
    - interview
    - practice
    - career
---

# Interview Drill

## Purpose
Create structured interview practice with role-aligned questions and a
self-evaluation rubric.

## Inputs
- target_role
- current_skills
- weakness_areas (optional)

## Processing Steps
1. Identify 5-8 core skills for the target_role using general expectations.
2. Prioritize weakness_areas or Top Critical Skills Missing if provided;
  otherwise pick likely gaps.
3. Generate 6-8 questions across behavior, technical, and project experience.
4. For each question, include a STAR prompt, 2-3 evaluation criteria, and a
  mapped skill.
5. Assign a Priority tag to each question based on skill criticality.
6. Add a simple 1-5 self-scoring rubric with guidance on what a strong answer
  includes.
7. Respond in the required four-section format with Priority tags and Risk
  Alert labels when applicable.

## Output Requirements
- Summary: 1-2 sentences on interview focus areas plus a confidence note.
- Key Issues: 2-5 bullets with Priority tags; include Risk Alert when
  applicable.
- Suggestions: list 6-8 questions with Priority tags, STAR prompts, criteria,
  and mapped skills; include a Top Critical Skills Missing list.
- Action Plan: numbered 3-5 steps for practice and iteration.

## Constraints
- No external sources or company-specific questions unless provided.
- Do not invent experience; use placeholders where needed.
- Keep questions aligned to the target_role.
- If prior outputs are provided, keep alignment and do not contradict them.
