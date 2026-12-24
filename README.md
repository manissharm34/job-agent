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
