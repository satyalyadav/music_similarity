# Music Similarity Studio

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

Music Similarity Studio finds Spotify tracks related to a song you like. Connect Spotify, then choose a seed from a Spotify link or search, or use your top or recently played tracks. The app uses Last.fm similarity data and Spotify's catalog to recommend tracks. Build a queue of tracks to listen to or save as a Spotify playlist with compatible credentials. In-browser playback requires Spotify Premium.

## Features

- **Multiple Seed Selection Methods:**

  - Paste a Spotify track URL or ID directly
  - Search for tracks on Spotify
  - Use your top tracks from Spotify
  - Use your recently played tracks

- **Smart Recommendations:**

  - Uses Last.fm similarity data combined with Spotify's catalog
  - Multiple fallback strategies for finding similar tracks
  - Displays similarity scores for each recommendation
  - Configurable number of recommendations (5-50)

- **In-Browser Playback:**

  - Listen to recommendations without leaving the page (Spotify Premium required)
  - Full playback controls (play, pause, seek)
  - Real-time progress tracking
  - Track information display

- **Queue & Playlist Management:**
  - Build a queue of favorite recommendations
  - Save your queue as a Spotify playlist
  - Custom playlist naming
  - Easy track removal from queue

## Stack

- Frontend: Vite + React + TypeScript
- Backend: Spring Boot (Java 21), WebFlux
- DB: Postgres (Docker)
- Integrations: Spotify Web API + Web Playback SDK, Last.fm API

## Run locally with Docker

### Requirements

- [Docker Desktop](https://www.docker.com/get-started), or Docker Engine with Docker Compose v2. The images build the frontend and API, so you do not need to install Node.js or Java on your machine.
- Docker Compose binds host ports `5173`, `8080`, and `5433`.

### Create credentials

- Create a Spotify app with Web API and Web Playback SDK enabled. Copy its Client ID and Client Secret, and register `http://127.0.0.1:8080/auth/callback` as its redirect URI. Spotify requires an IP address for local HTTP callbacks. [Spotify Developer Dashboard](https://developer.spotify.com/dashboard) · [Redirect URI requirements](https://developer.spotify.com/documentation/web-api/concepts/redirect_uri)
- For a Development Mode app, the owner needs Spotify Premium. Add each account that will connect to the app's allowlist. [Spotify quota modes](https://developer.spotify.com/documentation/web-api/concepts/quota-modes)
- Create a Last.fm API key for similarity lookups. [Last.fm API account](https://www.last.fm/api/account/create)

Playlist saving still uses Spotify endpoints that are unavailable to newly created Development Mode apps. You can start the app locally with these credentials, but saving playlists requires credentials that support the legacy endpoints. [Spotify Development Mode migration guide](https://developer.spotify.com/documentation/web-api/tutorials/february-2026-migration-guide)

### Configure environment

Copy the example environment file and create the additional file loaded by Compose:

```
cp .env.example .env
touch api/.env
```

In PowerShell, create the second file with `New-Item -ItemType File -Path api/.env` instead of `touch api/.env`.

Set `SPOTIFY_CLIENT_ID`, `SPOTIFY_CLIENT_SECRET`, and `LASTFM_API_KEY` in `.env`. Change `SPOTIFY_REDIRECT_URI` to `http://127.0.0.1:8080/auth/callback` to match the URI in your Spotify app settings. The example file already sets the local CORS and database values. Compose also loads `api/.env`, which can stay empty when the values are in the root `.env`.

### Start the app

```
docker compose up --build
```

Open the app at [http://localhost:5173](http://localhost:5173), then click "Connect Spotify." Compose exposes the API at `http://localhost:8080` and PostgreSQL on port `5433` for local database clients. Keep the frontend on `localhost` to match the configured CORS origin. Spotify uses `127.0.0.1` for the callback.

Last.fm similarity calls are skipped when `LASTFM_API_KEY` is empty. Stop any local service using ports `5173`, `8080`, or `5433` before starting Compose.

## License

MIT — see [LICENSE](./LICENSE)
