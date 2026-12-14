# CNP EXPORT

A local-first resume builder by CodenProfit Technologies. Accordingly, this implementation uses a dependency-free browser application so it can be run and reviewed immediately.

## Stack and architecture

- Frontend: semantic HTML, CSS, vanilla JavaScript
- Backend: none in this initial build
- Persistence: browser `localStorage` (current draft and saved copies)
- Styling: custom responsive CSS
- AI provider/authentication: not configured; no credentials were supplied
- PDF: browser print dialog, choose “Save as PDF”
- DOCX: not implemented yet
- HTML and TXT: generated client-side downloads
- Deployment: static hosting compatible; no deployment target specified

The browser-only architecture keeps drafts on the current device and does not transmit resume content. It does not provide accounts, cross-device sync, server-side access controls, or a connected AI service.

## Run locally

Requirements: Python 3.10+ or another static file server.

```sh
python -m http.server 4173
```

Open `http://localhost:4173`. The npm `start` script runs the same server.

## Features

- Landing, resume editor, template gallery, saved resumes, and About views
- Ten separately styled preview layouts; changing templates preserves resume data
- Profile, work experience, education, skills, projects, certifications and achievements inputs
- Local autosave, manual named save, reopen, delete, font size, and accent color controls
- TXT and styled HTML downloads; PDF through browser printing
- Responsive desktop and mobile layout

## Pending work and limitations

- The PDF named in the prompt was not included, so requirements could not be checked against it.
- DOCX download is currently unavailable. The export menu reports this instead of producing a mislabeled file.
- AI resume suggestions and job description comparison are not implemented; they require provider choice and secure backend credentials.
- The ten layouts share one content renderer with distinct layout styling. Their visual structures are differentiated, but they need deeper per-template section ordering and typography work before claiming full design parity.
- Resume entries currently support add, edit, and delete; drag reordering and arbitrary custom sections are not implemented.
- Browser storage is device-local and should not be treated as account-level secure storage or a backup.
- No automated or cross-browser tests were run in this environment.

## Environment / API documentation

There are no environment variables or API endpoints in this version. When an AI provider, backend, database, authentication method, and deployment platform are selected, add server-side configuration and document those contracts here. Never put provider keys in browser code.
