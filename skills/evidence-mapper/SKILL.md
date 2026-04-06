---
name: evidence-mapper
description: Map each claimed skill to concrete resume evidence and flag gaps.
argument-hint: "resume_text, target_role"
metadata:
  inputs:
    - name: resume_text
      type: string
      required: true
    - name: target_role
      type: string
      required: true
  outputs:
    - evidence_map (structured text)
  tags:
    - resume
    - evidence
    - skills
---

# Evidence Mapper

## Purpose
Create a skill-to-evidence map that shows which skills are proven and which
lack proof.

## Inputs
- resume_text
- target_role

## Processing Steps
1. If prior outputs include Top Critical Skills Missing, use them to prioritize
  the mapping order.
2. Extract the declared skills from the Skills section and implied skills from
  Experience or Projects.
3. For each skill, locate a matching bullet or project statement.
4. Classify each skill as:
   - Proven: evidence includes action + tool + result or metric
   - Weak: evidence is vague or missing results
   - Missing: no supporting evidence found
5. Build a simple evidence map with the format:
  Skill | Evidence | Status | Priority
6. Add Risk Alert labels for skills claimed without evidence or critical gaps.
7. Suggest 3-5 improvement lines with placeholders for metrics.
8. Respond in the required four-section format with Priority tags and Risk
  Alert labels when applicable.

## Output Requirements
- Summary: 1-2 sentences on evidence coverage quality plus a confidence note.
- Key Issues: 3-6 bullets with Priority tags; include Risk Alert when
  applicable.
- Suggestions: include an Evidence Map plus 2-4 improved evidence lines and a
  Top Critical Skills Missing list.
- Action Plan: numbered 3-5 steps the user can follow to strengthen proof.

## Constraints
- Do not invent projects or outcomes.
- Use placeholders like [metric] and [scope] when needed.
- Keep guidance aligned to the target_role.
- If prior outputs are provided, keep alignment and do not contradict them.
