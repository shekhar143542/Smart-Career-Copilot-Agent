---
name: analyze-resume
description: Extract skills, identify missing skills, and detect weak sections
  in a resume to prepare targeted improvements.
argument-hint: "resume_text, target_role, target_industry?, location?"
metadata:
  inputs:
    - name: resume_text
      type: string
      required: true
    - name: target_role
      type: string
      required: true
    - name: target_industry
      type: string
      required: false
    - name: location
      type: string
      required: false
  outputs:
    - analysis_report (structured text)
  tags:
    - resume
    - gap-analysis
    - skills
---

# Analyze Resume

## Purpose
Diagnose the resume by extracting skills, identifying gaps against a target
role, and highlighting weak or underdeveloped sections.

## Inputs
- resume_text
- target_role
- target_industry (optional)
- location (optional)

## Processing Steps
1. Parse the resume into sections (Summary, Experience, Projects, Education,
   Skills, Certifications). If a section is missing, note it.
2. Extract skills and classify them into categories:
   - Technical (languages, tools, platforms)
   - Domain (industry knowledge)
   - Methods (processes, frameworks)
   - Soft skills (communication, leadership)
3. If prior outputs include Top Critical Skills Missing or gap lists, reuse
  them as the primary target skill list.
4. If no prior list is available, infer 5-8 core skills for target_role using
  common, generic expectations (no external sources).
5. Identify missing or weakly evidenced skills by comparing extracted skills
  against the target skills.
6. Detect weak sections, such as:
   - Vague summary or objective
   - Bullets without impact or metrics
   - Missing project evidence
   - Overly long paragraphs
   - Inconsistent dates or formatting
7. Assign Priority tags (HIGH, MEDIUM, LOW) and add Risk Alert labels for
  severe gaps (missing required skills, empty sections, no metrics).
8. Produce a Top Critical Skills Missing list (max 3).
9. Prepare a structured report using the required four-section format.

## Output Requirements
- Summary: 1-2 sentences on overall resume readiness for the target role plus
  a confidence note.
- Key Issues: 3-6 bullets with Priority tags; include Risk Alert when
  applicable.
- Suggestions: 3-7 bullets, each mapping to a Key Issue; include a Top
  Critical Skills Missing list.
- Action Plan: numbered 3-5 steps in logical order.

## Constraints
- Do not invent skills, degrees, or experience.
- Use placeholders for missing data if needed.
- Keep advice grounded and role-aligned.
- If prior outputs are provided, keep alignment and do not contradict them.
