---
name: job-fit-analyzer
description: Evaluate resume alignment to a specific job and expose gaps with
  quick fixes.
argument-hint: "resume_text, job_description, target_role"
metadata:
  inputs:
    - name: resume_text
      type: string
      required: true
    - name: job_description
      type: string
      required: true
    - name: target_role
      type: string
      required: true
  outputs:
    - fit_report (structured text)
  tags:
    - resume
    - alignment
    - job-description
---

# Job Fit Analyzer

## Purpose
Measure how well a resume aligns to a specific job description and pinpoint
missing skills or weak evidence.

## Inputs
- resume_text
- job_description
- target_role

## Processing Steps
1. Parse the job_description into 6-10 core skills and responsibilities.
2. If prior outputs include Top Critical Skills Missing, merge them with the
  job-derived skill list and avoid contradictions.
3. Scan resume_text for evidence of each core skill in Skills, Experience, and
  Projects sections.
4. Label evidence strength for each skill:
   - Strong: action + tool + result or metric
   - Weak: keyword only, no proof
   - Missing: not present
5. Compute a simple coverage score:
   - coverage = strong_count / total_required
   - score = round(coverage * 10)
6. List missing skills and weak evidence areas.
7. Assign Priority tags (HIGH, MEDIUM, LOW) and add Risk Alert labels for
  severe gaps (missing required skills, no evidence).
8. Produce a Top Critical Skills Missing list (max 3).
9. Provide 3-5 quick fixes that improve alignment without inventing experience.
10. Respond in the required four-section format.

## Output Requirements
- Summary: include score (0-10) and a confidence note.
- Key Issues: 3-6 bullets with Priority tags; include Risk Alert when
  applicable.
- Suggestions: 3-7 bullets with quick fixes and phrasing ideas; include a Top
  Critical Skills Missing list.
- Action Plan: numbered 3-5 steps in logical order.

## Constraints
- Do not hallucinate experience or credentials.
- Use placeholders like [metric] when data is missing.
- Keep advice role-aligned and specific to the job description.
- If prior outputs are provided, keep alignment and do not contradict them.
