# EchoEpisodes

A regional-language podcast discovery prototype built with React, Vite and an Express REST API. The catalogue, hosts, transcripts and audio remain fictional/demo content; the backend makes catalogue, search, pagination and transcript retrieval real API operations without pretending sample data is production media.

## Requirements
- Node.js 18 or newer
- npm

## Install and run
```bash
npm install
```

Start the API in terminal 1:
```bash
npm run server       # http://localhost:3001
```

Start the React app in terminal 2:
```bash
npm run dev          # http://localhost:5173
```

Vite proxies `/api` requests to the API server. Search uses the backend, including language filtering and pagination. If the API is stopped, the UI displays an actionable error instead of silently pretending the search worked.

## API
- `GET /api/health` – service health
- `GET /api/languages` – supported language codes
- `GET /api/shows?page=1&limit=12&lang=all&genre=all` – filtered, paginated shows
- `GET /api/episodes?page=1&limit=12&showId=all` – paginated episodes
- `GET /api/search?q=folklore&lang=all&page=1&limit=10` – normalized transcript/catalogue search
- `GET /api/episodes/:id/transcript` – transcript and chapter data for an episode

Pagination limits are validated (1–50), search input is length-limited, query values are validated, JSON bodies are size-limited, security headers are set with Helmet, API requests are rate-limited, and errors use consistent JSON responses. No user-account or login requirement was present in the supplied prototype requirements, so the app does not invent a fake authentication flow.

## Tests and production build
```bash
npm test              # API integration tests
npm run build         # optimized frontend build
npm run check         # both tests and build
```

## Honest prototype limitations
- The audio player is a simulated demo tone and virtual timeline, not a real podcast stream. A real player requires licensed audio URLs or uploaded audio assets and media hosting.
- Transcript text and chapters are fictional sample excerpts. The transcript endpoint retrieves those records; it does not claim speech-to-text transcription.
- Download controls mark items in browser LocalStorage only; they do not download audio files.
- Favorites and bookmarks are browser-local. Add a real identity provider and database only if the product specification requires cross-device accounts.
