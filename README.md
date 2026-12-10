# AI Automation Portfolio

Selected work samples covering AI-assisted lead qualification, workflow automation, API-oriented integration design, and automated reporting.

**Owner:** [@mikaelworks](https://github.com/mikaelworks)  
**Portfolio site:** [Open the portfolio](https://mikaelworks.github.io/ai-automation-portfolio/) *(available after GitHub Pages is enabled)*

## Featured work

### 1. Real-estate lead qualification workflow
A workflow concept for turning incoming property enquiries into structured, actionable lead assessments.

**Direct contribution areas represented:** defining qualification criteria; structuring lead inputs; designing prompt/output formats; applying a weighted scoring rubric; identifying missing information; and generating recommended follow-up actions and pre-call briefs.

**Technologies:** n8n, Zapier, Google Gemini, JSON, spreadsheets/CRM concepts.

- [Workflow blueprint](workflows/lead-qualification.json)
- [Synthetic lead scoring dataset](data/sample-leads.csv)
- [Scoring and reporting specification](reporting/metrics-and-scoring.md)

### 2. Workflow automation and API integration patterns
Automation design connecting triggers, data validation, AI analysis, conditional routing, notifications, and record updates. The sample blueprint documents the flow and expected data contracts.

**Technologies:** n8n, Zapier, REST API concepts, JSON, Google Gemini.

### 3. Automated reporting
A practical reporting specification for tracking lead volume, qualification scores, priority distribution, incomplete records, follow-up actions, and workflow/API errors.

**Technologies:** Excel/Google Sheets, JSON, SQL concepts.

## How to review this repository

1. Start with the [portfolio overview](index.html).
2. Inspect the [workflow blueprint](workflows/lead-qualification.json).
3. Review the [synthetic lead dataset](data/sample-leads.csv).
4. Read the [scoring and reporting specification](reporting/metrics-and-scoring.md).

## Important project context

Some files in this repository are **demonstration artifacts** prepared to make the workflow approach reviewable. The lead dataset is synthetic and contains no real client information. The JSON file is a technology-neutral workflow blueprint, not an exported/importable n8n or Zapier workflow. Do not interpret the sample outputs as measured production results. Descriptions of personal contributions should be retained only where they accurately match work personally performed.

## Contact

For project discussion, use the contact options on the [GitHub profile](https://github.com/mikaelworks).
