# Job-agent
AI job application agent built with Python, Ollama, Playwright and SQLite. It collects job listings, tailors resumes and cover letters using a local LLM, creates PDFs, tracks application status and helps fill in forms. Includes duplicate checks and a review step before applying.

**AI Job Application Agent**

An AI assistant that collects job listings, tailors a resume and cover letter to each one using a locally hosted language model, and tracks every application. A person reviews each job before anything is submitted.

**Why this project**

Applying for jobs means repeating the same steps: searching listings, reading descriptions, editing a resume and filling in forms. This project automates the repetitive parts and leaves the decisions to the user.

**How it works**

Flowchart TD
    A[Collect job listings] --> B{Seen before?}
    B -- Yes --> C[Skip]
    B -- No --> D[Read job description]
    D --> E[Tailor resume and cover letter with local LLM]
    E --> F[Convert resume to PDF]
    F --> G{User review}
    G -- Reject --> H[Not submitted]
    G -- Approve --> I[Fill in application form]
    I --> J[(Status saved in SQLite)]


**Features**

Resume tailoring: drafts a resume and cover letter for each job description
Local LLM: runs through Ollama, with no per-request API fees
Review step: approve or reject each job from the menu before applying
Duplicate check: skips jobs already in the database
PDF creation: converts tailored resumes to PDF
Form filling: completes browser application forms with Playwright
Application tracking: stores the status of each job in SQLite

**Tech stack**

Part	            Tool
Language	        Python
Language model	    Mistral, through Ollama
Browser automation	Playwright (Chromium)
Database	        SQLite
PDF creation	    ReportLab

**Project structure**
Path	         Purpose
orchestrator.py	 Main menu that runs each step
scheduler.py	 Runs the pipeline on a schedule
config.py	     Job title, location and job limit
scrapper/	     Collects job listings
tailor/	         Tailors resumes and converts them to PDF
applicator/    	 Fills in application forms
tracker/	     Local job database (not included)
vault/	         Local login session and profile (private data not included)

**Setup**
1.Install Python and Ollama.
2.Download the language model:
    bash
    ollama pull mistral
3.Create and activate a virtual environment (Windows):
    powershell
    python -m venv .venv
    .venv\Scripts\activate
4.Install the dependencies:
    bash
    pip install playwright python-dotenv python-docx requests beautifulsoup4 reportlab schedule
    playwright install chromium
5.Set the job title, location and job limit in config.py.
6.Add your own resume text as tailor/base_resume.txt.

**Limitations**
Changes to a website's layout can break data collection or form filling.
AI-written resumes can contain mistakes, so every draft needs checking before use.
Unusual form questions still need the user's input.
