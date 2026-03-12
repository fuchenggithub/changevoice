# AGENTS.md

## Cursor Cloud specific instructions

This is a simple single-process Node.js/Express app (Speech-to-Text AI Assistant with DeepSeek integration). No build step, no database, no Docker required.

### Services

| Service | Command | Port | Notes |
|---------|---------|------|-------|
| Express dev server | `npm run dev` | 3000 | Uses nodemon for auto-reload. `npm start` for non-reload mode. |

### Key files

- `server.js` — Express backend, serves static files and proxies AI requests to DeepSeek API (`POST /api/ask`)
- `app.js` — Frontend JS (speech recognition via Web Speech API, AI query handling)
- `index.html` / `styles.css` — Single-page frontend
- `.env` — Contains `DEEPSEEK_API_KEY` (required for AI features)

### Caveats

- No lint or test scripts are defined in `package.json`. There is no ESLint or test framework configured.
- The speech recognition feature (Web Speech API) only works in Chrome/Chromium with microphone access; it cannot be tested in headless/terminal mode.
- The project uses ES Modules (`"type": "module"` in `package.json`).
- The `.env` file contains the DeepSeek API key. If the key becomes invalid, the `/api/ask` endpoint will return 500 errors.
