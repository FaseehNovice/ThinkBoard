# ThinkBoard

A full-stack notes app: create, read, edit and delete notes, with API rate limiting.

## Features

- Create, edit and delete notes, each with a title and content
- A notes board on the home page, and a detail page for each note
- REST API with rate limiting (100 requests per minute, sliding window, via Upstash Redis)
- A dedicated screen when you hit the rate limit
- Toast notifications for every action
- One deployable app: in production, Express serves the built React frontend

## Tech stack

**Frontend:** React 19 · React Router · Tailwind CSS · daisyUI · Axios · Vite
**Backend:** Node.js · Express · MongoDB (Mongoose) · Upstash Redis

## API

| Method | Route | Does |
|---|---|---|
| GET | `/api/notes` | List all notes |
| GET | `/api/notes/:id` | Get one note |
| POST | `/api/notes` | Create a note |
| PUT | `/api/notes/:id` | Update a note |
| DELETE | `/api/notes/:id` | Delete a note |

## Run it

You need Node.js 18+, a MongoDB database and a free Upstash Redis database.

1. Create `backend/.env`:
   ```
   MONGO_URI=mongodb+srv://...
   UPSTASH_REDIS_REST_URL=https://...
   UPSTASH_REDIS_REST_TOKEN=...
   PORT=5001
   ```
2. Start the backend:
   ```
   cd backend
   npm install
   npm run dev
   ```
3. Start the frontend in a second terminal:
   ```
   cd frontend
   npm install
   npm run dev
   ```
   Open http://localhost:5173.

**Production:** from the project folder, `npm run build` installs everything and builds the frontend, and `NODE_ENV=production npm start` serves the app and API together on port 5001.

## Project structure

```
backend/src/
  server.js        Express app
  routes/          /api/notes
  controllers/     note handlers
  models/Note.js   Mongoose schema
  middleware/      rate limiter
  config/          MongoDB and Upstash setup
frontend/src/
  pages/           Home, Create, Note detail
  components/      Navbar, NoteCard, empty and rate-limited screens
  lib/             Axios instance, helpers
```
