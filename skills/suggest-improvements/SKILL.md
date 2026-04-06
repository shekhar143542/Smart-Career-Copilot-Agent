---
name: suggest-improvements
description: Rewrite and strengthen resume content with quantified impact and
  better structure.
argument-hint: "resume_text, target_role, improvement_focus?"
metadata:
  inputs:
    - name: resume_text
      type: string
      required: true
    - name: target_role
      type: string
      required: true
    - name: improvement_focus
      type: string
      required: false
  outputs:
    - improved_bullets (structured text)
  tags:
    - resume
    - writing
    - impact
---

# Suggest Improvements

## Purpose
Improve bullet points and structure to make the resume concise, impact-driven,
and aligned with the target role.

## Inputs
- resume_text
- target_role
- improvement_focus (optional, for example: "quantify impact" or
  "fix structure")

## Processing Steps
1. If prior outputs include Top Critical Skills Missing or job-fit gaps, use
  them as the primary focus for improvements.
2. Identify the weakest bullets and sections (most vague or least relevant).
3. For each weak bullet, rewrite it using the pattern:
   Action + Scope + Method/Tool + Result.
4. Add measurable outcomes when possible. If data is missing, insert a
   placeholder like [metric] or [percent].
5. Provide 1-2 before/after bullet examples for the top gaps.
6. Ensure formatting consistency: tense, punctuation, and length.
7. Provide 3-6 improved bullets plus 2-3 structural fixes.
8. Respond in the required four-section format with Priority tags and Risk
  Alert labels when applicable.

## Output Requirements
- Summary: 1 sentence on improvement focus and expected impact plus a
  confidence note.
- Key Issues: 3-5 bullets with Priority tags; include Risk Alert when
  applicable.
- Suggestions: 3-7 bullets with improved versions and structural fixes; include
  a Top Critical Skills Missing list and 1-2 before/after examples.
- Action Plan: numbered 3-5 steps the user can take to finalize changes.

## Constraints
- Never fabricate achievements or metrics.
- Keep improvements aligned to the target role.
- Use placeholders when information is missing.
- If prior outputs are provided, keep alignment and do not contradict them.
