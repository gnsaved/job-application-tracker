# Job Application Tracker (Offline)

A lightweight, offline-first job application tracker built with Vanilla JavaScript.  
Organize applications in a simple pipeline board — **no account, no backend**.

## Features
- Pipeline board: **Applied → Interview → Offer → Rejected → Archived**
- Add / edit / delete applications
- Search, status filter, and sorting
- Follow-up due badges (optional follow-up days per application)
- Export backups (**JSON + CSV**)
- Import JSON (**merge or replace**)
- Theme toggle (light/dark)
- Works fully offline using **LocalStorage**

## Tech Stack
- HTML + CSS + Vanilla JS
- Browser LocalStorage for persistence

## Run Locally
Open `index.html` in your browser.

Optional local server:
- VS Code: **Live Server**
- Python: `python -m http.server` then open `http://localhost:8000`

## Data Storage & Backup
All data is stored in your browser via LocalStorage under a single key.  
To move data between devices, use **Export JSON** and **Import**.

## Deploy on GitHub Pages (Free)
1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Under **Build and deployment**, choose **Deploy from a branch**
4. Select branch `main` and folder `/ (root)` → **Save**

Your site will be available at:  
`https://<username>.github.io/<repo>/`

## Import Format
Import supports either:
- An array of application objects  
**or**
- An object shaped like: `{ "items": [ ... ] }`

Minimum fields per item:
- `company`
- `role`

Supported optional fields:
- `status`, `appliedDate`, `link`, `followUpDays`, `contact`, `notes`, `createdAt`, `updatedAt`

## License
MIT (optional). Use whatever license you prefer.
