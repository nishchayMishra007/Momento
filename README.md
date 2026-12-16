# Clipping

AI video clipping app — paste a YouTube URL or upload a video, get short vertical clips with captions.

## Requirements

- Node.js 20+
- PostgreSQL (local or hosted)
- [yt-dlp](https://github.com/yt-dlp/yt-dlp) (on your PATH)
- [ffmpeg](https://ffmpeg.org/) and `ffprobe` on your PATH, with the `subtitles`/libass filter enabled. On macOS with Homebrew:
  ```bash
  brew install ffmpeg-full
  brew link --overwrite --force ffmpeg-full
  ```
- A [Google Gemini API key](https://aistudio.google.com/apikey)

## Setup

```bash
# 1. Env
cp .env.example .env
# Edit .env — set DATABASE_URL for your PostgreSQL database and GEMINI_API_KEY

# 2. Database
cd backend && npm install && npm run db:migrate && cd ..

# 3. Install deps (if needed)
cd frontend && npm install && cd ..
```

Database migration commands (run from `backend/`):

```bash
npm run db:migrate  # create the database if needed and apply pending migrations
npm run db:status   # show migration status
npm run db:rollback # roll back the latest migration
npm run db:new -- add_some_table # create a migration
```

## Run

```bash
# Terminal 1 — API
cd backend && npm run dev

# Terminal 2 — UI
cd frontend && npm run dev
```

- Frontend: http://localhost:3000  
- Backend:  http://localhost:4000  

## Pipeline

`pending → downloading → transcribing → analyzing → clipping → completed` (or `failed`)
