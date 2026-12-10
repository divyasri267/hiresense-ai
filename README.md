# HireSense AI — AI-Powered Resume Screening & Job Matching Platform

An automated recruitment screening platform built using **n8n, Google Gemini AI, Google Drive, Google Sheets, and Gmail**. It processes candidate applications, extracts structured information from resumes, evaluates candidates against job requirements, calculates matching scores, and sends evaluation reports to recruiters.

## Project Overview

Recruiters often receive multiple resumes for different job openings. Manually reviewing every resume and comparing candidates against job requirements can be time-consuming.

HireSense AI automates the initial screening process by extracting candidate information, comparing skills and qualifications with job descriptions, and generating structured candidate evaluations.

The platform supports multiple job openings and multiple candidate applications.

## Key Features

- **HR Job Creation:** Create and store multiple job openings with unique Job IDs.
- **Candidate Application:** Collect candidate details, LinkedIn profiles, Job IDs, and PDF resumes.
- **Resume Validation:** Validate resume formats and verify that the selected job exists and is open.
- **Resume Parsing:** Extract candidate skills, education, experience, projects, certifications, and summaries using Google Gemini.
- **AI-Powered Job Matching:** Compare candidate profiles with the selected job description.
- **Missing Skill Identification:** Identify matching skills and required skills not evidenced in the resume.
- **Weighted Candidate Scoring:** Calculate a score out of 100 using a predefined scoring framework.
- **Automated Data Storage:** Store candidate information, parsed resumes, and evaluations in Google Sheets.
- **Recruiter Notifications:** Automatically send candidate evaluation details through Gmail.
- **Human Review:** Keep recruiter review as part of the final hiring decision.

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Gemini AI | Resume information extraction and job matching |
| Google Drive | Resume storage |
| Google Sheets | Candidate, job, and evaluation database |
| Gmail | Recruiter email notifications |
| JavaScript | Weighted scoring and data processing |

## System Architecture

The platform consists of five independent but connected workflows.

### WF-01: HR Job Creation

- Collect job details from HR.
- Generate a unique Job ID.
- Store job descriptions and requirements in Google Sheets.
- Send job creation confirmation.

### WF-02: Candidate Application

- Collect candidate information and resume.
- Validate PDF/DOCX file format.
- Verify Job ID and job status.
- Upload valid resumes to Google Drive.
- Store candidate application details.
- Trigger resume parsing.

### WF-03: Resume Parsing

- Retrieve candidate resume from Google Drive.
- Extract text from PDF resumes.
- Use Google Gemini to extract structured resume information.
- Store parsed candidate information in Google Sheets.
- Trigger AI job matching.

### WF-04: AI Job Matching

- Retrieve parsed candidate information.
- Retrieve the corresponding job description and requirements.
- Combine candidate and job data.
- Use Google Gemini to identify matching skills, missing skills, strengths, gaps, and evaluation summaries.
- Calculate weighted scores using JavaScript.
- Store evaluation results in Google Sheets.
- Trigger recruiter notification.

### WF-05: Recruiter Notification & Reporting

- Receive candidate evaluation details.
- Generate a recruiter notification email.
- Include candidate information, job details, matching skills, missing skills, score, and AI summary.
- Maintain a pending human-review status.

## Weighted Scoring Methodology

Candidates are evaluated using a predefined scoring framework.

| Evaluation Category | Weight |
|---|---:|
| Technical Skills | 40 |
| Experience | 25 |
| Education | 10 |
| Projects | 15 |
| Preferred Skills | 10 |
| **Total** | **100** |

The AI model provides evaluation evidence. JavaScript calculates the weighted score separately to maintain consistent scoring.

The recommendation thresholds are:

| Score | Preliminary Recommendation |
|---|---|
| 80–100 | Strong Hire |
| 65–79 | Hire |
| 50–64 | Maybe |
| Below 50 | No Hire |

These recommendations are preliminary screening indicators, not automatic hiring decisions. Final decisions require human recruiter review.

## Database Structure

The Google Sheets database contains the following tabs:

1. **Jobs** — Job descriptions, required skills, preferred skills, qualifications, and job status.
2. **Candidates** — Candidate details, Job IDs, resume links, and application status.
3. **Parsed_Resumes** — Structured information extracted from resumes.
4. **Evaluations** — Matching skills, missing skills, individual scores, final score, compatibility, recommendation, and review status.

## Testing

The implemented workflows have been tested for:

- Valid candidate applications.
- Invalid Job ID validation.
- Unsupported resume format validation.
- Resume upload and parsing.
- AI-based candidate and job matching.
- Weighted score calculation.
- Evaluation storage in Google Sheets.
- Recruiter email delivery.
- Multiple candidates applying for the same job.

## Project Workflow

```text
HR Job Creation
       |
       v
Google Sheets (Jobs)
       
Candidate Application
       |
       v
Resume Validation
       |
       v
Job ID Validation
       |
       v
Google Drive Upload
       |
       v
Google Sheets (Candidates)
       |
       v
Resume Parsing (Gemini AI)
       |
       v
Google Sheets (Parsed_Resumes)
       |
       v
AI Job Matching (Gemini AI)
       |
       v
JavaScript Weighted Scoring
       |
       v
Google Sheets (Evaluations)
       |
       v
Recruiter Email Notification
       |
       v
Human Recruiter Review
```

## Future Enhancements

- Candidate application acknowledgment emails.
- Automated PDF evaluation reports.
- Duplicate application detection.
- Improved error handling and retry mechanisms.
- Recruitment analytics dashboard.
- More advanced job matching and scoring rules.

## Responsible AI

HireSense AI is designed as a recruitment assistance tool.

- AI-generated evaluations are based on information available in candidate resumes.
- Missing information is not treated as confirmed lack of ability.
- Protected personal attributes should not influence candidate scoring.
- AI recommendations do not replace human recruiter decisions.

## Project Status

**Core implementation completed and tested.**

Built as a workflow automation project to demonstrate practical applications of AI, recruitment automation, data processing, and system integration.
