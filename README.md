# CodeMate

A developer portfolio and networking platform for discovering peers, sharing posts, and staying in touch through real-time messaging.

## What you can explore

- Browse developers and view their profiles.
- Create and manage posts from the dashboard.
- Follow other developers and exchange messages.
- Edit profile details and manage account settings.

## Technical overview

The React client lives in `client/`. The Express API in `backend/` uses MongoDB for persistence and Socket.IO for real-time messaging. Redux and React Context support client-side state.

## Run locally

Prerequisites are Node.js with npm and a MongoDB instance.

```bash
npm ci
npm ci --prefix backend
npm ci --prefix client
```

Configure the backend's local environment for your MongoDB instance, then start both applications.

```bash
npm run dev
```

The client is configured for `http://localhost:3000`. Check the backend terminal for its listening address.

## Repository guide

| Directory | Purpose |
| --- | --- |
| `client/src/pages/` | Dashboard, profiles, discovery and messaging screens |
| `client/src/components/` | Reusable interface components |
| `backend/routes/` | API routes for users, posts, follows and messages |
| `backend/controllers/` | Request handling |
| `backend/models/` | MongoDB data models |

## Engineering highlights

The client and API are separate packages. Socket.IO provides the event channel for chat alongside the REST endpoints used by the application.
