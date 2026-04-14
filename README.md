# ProFolio - Professional Portfolio Builder

A full-stack portfolio builder using React.js, Tailwind CSS, and Node.js with SQLite.

## Quick Start

### Backend
```bash
cd backend
npm install
npm start
# Runs on http://localhost:5030
```

### Frontend
```bash
cd frontend
npm install
npm run dev
# Runs on http://localhost:3020
```

## Features
- 4-step portfolio builder (About, Skills, Projects, Education & Contact)
- Beautiful dark-themed portfolio display with user's name and info
- PDF download with multi-page support
- Social sharing (LinkedIn, Facebook, Twitter/X, Copy Link)
- SQLite database for persistence
- Input validation and security (helmet, rate limiting)

## Tech Stack
- **Frontend**: React 18, Tailwind CSS, Vite, Lucide Icons
- **Backend**: Node.js, Express, SQLite (better-sqlite3)
- **PDF**: html2canvas + jsPDF
