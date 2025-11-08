# React Calendar Pro

A polished month-view calendar (React + Vite + Tailwind + dayjs).

## Features
- Shows current month by default with grid layout
- Navigate previous/next months, quick "Today" button
- Highlights today's date
- Loads events from a static `/public/events.json` (title, date, time, duration, color)
- Handles overlapping events by assigning visual "lanes" and indicating conflicts
- Clean, responsive UI

## Quickstart
```bash
npm install
npm run dev
```

## Build
```bash
npm run build
npm run preview
```

## Events data
Edit `public/events.json`. Example:
```json
[
  {"id": 1, "title": "Standup", "date": "2025-11-03", "time": "10:00", "duration": 30, "color": "#0ea5e9"}
]
```

## Deploy to GitHub Pages (one option)
1. In `vite.config.js`, set `base` to `'/REPO_NAME/'` (replace with your repo).
2. Push to GitHub.
3. Build locally: `npm run build` then publish the `dist/` folder to the `gh-pages` branch (e.g., via GitHub Pages settings or any static hosting).

## Notes
- Uses dayjs with `isoWeek` for Monday-first weeks.
- Tailwind is already configured in this template.
- Keep event IDs unique.
