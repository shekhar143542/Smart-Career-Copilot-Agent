# Smart Career Copilot Agent

**Short Tagline**  
An instruction-only career mentor that turns resumes into clear, actionable outcomes.

## Overview
Smart Career Copilot Agent helps students and early-career professionals improve their resumes, close skill gaps, and build proof through projects and interview practice. It works offline with structured instructions no external APIs required.

## Problem Statement
Students often have resumes that list skills without evidence, lack measurable impact, and do not align to specific job requirements. They need clear, practical guidance to improve quickly.

## Solution
This agent analyzes resumes, maps evidence, evaluates job fit, rewrites weak bullets, generates learning roadmaps, recommends projects, and creates interview drills using a unified, consistent output format.

## Key Features
- **Analyze Resume** - extract skills, detect gaps, flag weak sections
- **Evidence Mapper** - map skills to proof and highlight missing evidence
- **Job Fit Analyzer** - score alignment to a job description and surface gaps
- **Suggest Improvements** - rewrite bullets with measurable impact
- **Generate Roadmap** - phased learning path tied to missing skills
- **Project Recommender** - portfolio projects that close critical gaps
- **Interview Drill** - role-aligned questions with scoring rubric

## How It Works
1. Parse resume and target role (and job description if provided)
2. Identify missing skills and weak evidence
3. Provide prioritized fixes and structured outputs
4. Generate roadmap, projects, and interview practice

## Example Input & Output

**Example Input**
```
resume_text: "Junior developer... built a web app..."
target_role: "Frontend Developer"
job_description: "React, TypeScript, accessibility, performance..."
```

**Example Output (Job Fit Analyzer)**
```
Summary: Fit Score 6/10 | Confidence: medium (missing metrics)
Key Issues:
- Priority: HIGH | Risk Alert: missing TypeScript evidence
- Priority: MEDIUM | Risk Alert: accessibility not mentioned
Suggestions:
- Top Critical Skills Missing: TypeScript, accessibility, performance tuning
- Add bullet: "Built React UI with [tool], improved load time by [percent]"
Action Plan:
1) Add 2 metrics to top 3 bullets
2) Include TypeScript usage in project section
3) Add one accessibility example with [tool]
```

## Tech Stack
- GitAgent
- gitclaw
- Markdown-based skill definitions (no external APIs)

## How to Run
```
gitagent run agent.yaml
```
```
gitclaw run agent.yaml
```

## Demo Flow (For Judges)
1. Run **Job Fit Analyzer** with a job description
2. Show **Suggest Improvements** with a before/after bullet
3. Run **Generate Roadmap** and point to missing skills
4. End with **Project Recommender** plus **Interview Drill**

## Why This Project Stands Out
- Consistent, structured outputs with priorities and risk alerts
- Directly ties resume fixes to job requirements
- No external dependencies - fast, reliable, and easy to judge
- Practical deliverables: improved bullets, roadmap, projects, interview prep
