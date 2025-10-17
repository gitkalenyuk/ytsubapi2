# YouTube Subtitle Downloader

## Overview
A simple web application for downloading subtitles from YouTube videos. Built with React frontend and Python Flask backend.

## Project Structure
- **Frontend (React + TypeScript)**: Clean, minimal UI with two pages
  - Home page: URL input, download button, results display
  - API Documentation page: Complete API usage guide
- **Backend (Python Flask)**: Subtitle extraction service
  - `/api/transcript` - JSON endpoint with full metadata
  - `/subtitles?url=...` - Raw text endpoint

## Features
- Extract clean subtitle text from any YouTube video
- Language priority: English first, then any available language
- Automatic fallback to auto-generated subtitles
- Simple, clean white design
- Full API documentation with examples
- Copy to clipboard functionality

## Tech Stack
- **Frontend**: React, TypeScript, Tailwind CSS, Shadcn UI
- **Backend**: Python Flask, pytubefix
- **Server**: Node.js Express (proxy) + Flask

## Environment Variables
- `SESSION_SECRET` - Required for Flask session management

## API Endpoints

### POST /api/transcript
Returns JSON with subtitle text, language, and metadata.

Request:
```json
{
  "video_url": "https://www.youtube.com/watch?v=VIDEO_ID"
}
```

Response:
```json
{
  "success": true,
  "transcript": "subtitle text...",
  "language": "English",
  "video_url": "..."
}
```

### GET /subtitles
Returns raw subtitle text (plain text, no JSON).

Usage:
```
/subtitles?url=https://www.youtube.com/watch?v=VIDEO_ID
```

## Development
The app runs on port 5000 (Express + Vite frontend) with Flask backend on port 5001.

## Language Priority
1. English (manual)
2. English (auto-generated)
3. Any other available language (manual first, then auto-generated)
