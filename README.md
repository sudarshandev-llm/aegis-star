# Aegis Star

Near-Earth asteroid telemetry dashboard with an interactive 3D solar system view, ISS tracking, and space weather feeds built with React, Three.js, Express, and SQLite.

**Live Demo:** [https://beastsudarsh09.hackclub.app](https://beastsudarsh09.hackclub.app)

> **Screenshot:** _Add a screenshot of the 3D solar system view here._

---

## Features

- **Near-Earth Asteroid Tracking**: Fetches asteroid close-approach distance (lunar distances), relative velocity, and hazardous flags from NASA NeoWs.
- **Space Weather & ISS Telemetry**: Exposes `/api/iss` and backend polling for NASA/NOAA space weather events persisted in SQLite.
- **3D Solar System View**: Interactive React + Three.js frontend dashboard.
- **Optional Briefing Summary**: Backend integrates `@anthropic-ai/sdk` (`ANTHROPIC_API_KEY`) for generated briefings when configured.

## Tech Stack

- **Frontend:** React 18, Three.js, Vite, Tailwind CSS, Lucide Icons
- **Backend:** Node.js (20–22), Express 4, `better-sqlite3`, `dotenv`, `cors`, `node-fetch`, `@anthropic-ai/sdk`
- **External APIs:** NASA NeoWs, NASA DONKI, NOAA Space Weather
- **Deployment Config:** `Dockerfile` and `render.yaml`

## System Architecture

```mermaid
flowchart LR
    NASA[NASA NeoWs / DONKI & NOAA] --> POLLER[server/src/poller.js]
    POLLER --> DB[(SQLite: better-sqlite3)]
    API[Express Server: server/src/index.js] --> DB
    API -. Optional .-> LLM[Anthropic SDK Briefing]
    UI[React + Three.js Client] --> API
```

## Getting Started

1. **Install dependencies:**
   ```bash
   npm run install:client
   npm run install:server
   ```
2. **Configure environment variables:**
   Copy `.env.example` to `.env`. By default `render.yaml` uses NASA's `DEMO_KEY`; supply your own `NASA_API_KEY` and optional `ANTHROPIC_API_KEY` locally. Never commit `.env`.
3. **Run in development:**
   ```bash
   npm run dev:server
   npm run dev:client
   ```
4. **Build and start:**
   ```bash
   npm run build
   npm start
   ```

## What I Learned

_To be added by Sudarshan Hadmode._

## Credits

Created by Sudarshan Hadmode.

## License

License choice pending confirmation (default proposal: MIT — see Phase 3 review).
