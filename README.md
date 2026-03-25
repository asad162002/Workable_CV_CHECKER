
<img width="1587" height="661" alt="image" src="https://github.com/user-attachments/assets/f739a76a-5311-4fd1-9b95-30876aed306c" />


# 🤖 Automated Candidate Processing — n8n Workflow

An end-to-end recruitment automation workflow built with **n8n** that automatically screens, scores, and processes job applicants as soon as they apply — without any manual effort.

Built for a client to eliminate hours of manual CV review per week.

---

## 📸 Screenshots

> _Add your n8n workflow screenshots here._
> In GitHub, you can drag and drop images directly into this file when editing it.

| Workflow Overview | Scoring Logic |
|---|---|
| ![Workflow Overview](screenshots/workflow-overview.png) | ![Scoring Logic](screenshots/scoring-logic.png) |

---

## 🧠 How It Works

When a candidate applies for a job, the workflow triggers automatically and runs through the following steps:

1. **Webhook Trigger** — Receives the application payload from Workable (candidate data, resume URL, answers)
2. **Resume Extraction** — Downloads the resume file and extracts text from both PDF and DOCX formats
3. **Answer Formatting** — Parses and formats the candidate's application Q&A responses into readable text
4. **Rubric Lookup** — Pulls the job-specific scoring rubric from a Google Sheet based on the job shortcode
5. **AI Scoring** — Sends the CV, cover letter, answers, and rubric to an LLM (OpenAI) which scores the candidate and writes a review
6. **Score Normalization** — Converts the AI score to Workable's rating scale and compares against the pass threshold
7. **Auto Accept or Reject:**
   - ✅ **Pass** → Adds score + review to Workable, tags the candidate, and moves them to the next stage
   - ❌ **Fail** → Adds score + review and disqualifies the candidate with a reason
8. **Caching** — Redis caching is used to avoid re-processing the same candidate twice

---

## 🛠️ Setup Instructions

### Prerequisites

- [n8n](https://n8n.io/) (self-hosted or cloud)
- A [Workable](https://www.workable.com/) account with API access
- A Google account with access to Google Sheets, Google Drive, and Google Docs
- An OpenAI API key
- Redis (for caching, optional but recommended)

### Step 1 — Import the Workflow

1. Download `_Prod__Daphne_AutomatedProcessing_SANITIZED.json`
2. In n8n, go to **Workflows → Import from File**
3. Select the downloaded JSON file

### Step 2 — Set Up Credentials

In n8n, create the following credentials and connect them to the relevant nodes:

| Credential | Used For |
|---|---|
| Google Sheets OAuth2 | Reading the scoring rubric |
| Google Drive OAuth2 | Uploading and converting DOCX resumes |
| Google Docs OAuth2 | Reading converted resume text |
| Google OAuth2 (general) | Converting MS files to Google Docs |
| OpenAI API | AI scoring via LLM chain |

### Step 3 — Configure the Placeholders

Search the workflow JSON for these placeholders and replace them with your own values:

| Placeholder | Where to Find It |
|---|---|
| `YOUR_WORKABLE_API_TOKEN` | Workable → Settings → Integrations → API |
| `YOUR_WORKABLE_MEMBER_ID` | Workable member profile URL |
| `YOUR-COMPANY.workable.com` | Your Workable subdomain |
| `YOUR_GOOGLE_SHEET_ID` | Google Sheets URL |
| `YOUR_GOOGLE_DRIVE_ID` | Google Drive URL |
| `YOUR_GOOGLE_DRIVE_FOLDER_ID` | Target folder URL in Google Drive |

### Step 4 — Set Up the Google Sheet

Create a Google Sheet with a tab named `Sheet1` containing at minimum these columns:

- `job_shortcode` — matches the shortcode from Workable
- `score_to_pass` — minimum score threshold (0–100)
- Any scoring criteria columns your rubric uses

### Step 5 — Activate the Workflow

1. Set up your Workable webhook to point to the n8n webhook URL
2. Toggle the workflow to **Active** in n8n
3. Submit a test application and verify it flows through correctly

---

## 🔧 Tech Stack

- **n8n** — Workflow automation
- **Workable** — ATS (Applicant Tracking System)
- **OpenAI GPT** — AI-powered candidate scoring
- **Google Sheets** — Scoring rubric storage
- **Google Drive / Docs** — Resume file handling
- **Redis** — Caching to prevent duplicate processing

---

## 📌 Notes

- The workflow handles both **PDF** and **DOCX** resume formats
- Scoring rubrics are fully customizable per job role via Google Sheets
- All credentials are managed through n8n's credential store — no secrets are hardcoded in this template
