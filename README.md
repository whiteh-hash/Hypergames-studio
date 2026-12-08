# HyperGames Studio

HyperGames Studio is a workspace for creating and managing game projects.

## Requirements

- Node.js
- npm

## Run locally

1. Install dependencies:

   ```bash
   npm install
   ```

2. Configure the environment variables required by your setup.

3. Start the development server:

   ```bash
   npm run dev
   ```

## Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Build the application and server |
| `npm start` | Run the built server |
| `npm run preview` | Preview the production frontend build |
| `npm run lint` | Check TypeScript types |
| `npm run clean` | Remove generated build files |

## Repository structure

- `src/` — application source code
- `public/` — static assets
- `backend/` — backend components
- `server/` — server-side modules

See [README-TERMUX.md](README-TERMUX.md) for Android/Termux setup instructions.
