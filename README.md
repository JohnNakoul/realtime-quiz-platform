# Real-Time Multiplayer Quiz Platform

A Kahoot-style quiz game where players join a live lobby, answer timed questions together and watch the scores update in real time. It runs on the **web (Angular)** and as a **cross-platform Flutter app** (Android, iOS, Windows), both connected to the same **Node.js + Socket.IO** server.

Built by a student team over a full semester, with CI on every merge and AWS deployment.

## Features

- **Live games**: create a lobby, players join with a code, and questions, timers, answers and scores sync instantly over WebSockets
- **Quiz authoring**: question bank, quiz creation, and game templates / special modes
- **Accounts & social**: sign up / login (bcrypt-hashed passwords), public profiles, friends list, in-game and global **chat**
- **Progression**: game history, leaderboards, an in-game currency with entry fees and a **shop**
- **Results & stats**: end-of-game results with charts (Chart.js)
- **Bilingual**: full French / English UI on both clients (ngx-translate, Flutter l10n, i18next on the server)
- **Admin view** for managing quizzes and users

## Tech stack

| Layer | Technologies |
|---|---|
| Web client | Angular, TypeScript, Angular Material, RxJS, Socket.IO client, Chart.js |
| Mobile / desktop client | Flutter, Dart, Riverpod, go_router, socket_io_client |
| Server | Node.js, Express, TypeScript, Socket.IO, TypeDI, Swagger docs |
| Data | MongoDB (Mongoose), image uploads with Multer + Sharp |
| Quality & CI/CD | Mocha / Karma tests with an 80% per-file coverage gate, ESLint, Prettier, GitLab CI, AWS (EC2 + CloudWatch) |

## Repository layout

```
client/        Angular web app
android_app/   Flutter app (Android, iOS, Windows, web)
server/        Express + Socket.IO API and game engine
common/        Types shared by client and server
```

## Run locally

```bash
# server
cd server && npm ci && npm start

# web client
cd client && npm ci && npm start          # http://localhost:4200

# Flutter app
cd android_app && flutter pub get && flutter run
```

The server needs a MongoDB connection string in its environment. See [`DEPLOYMENT.md`](DEPLOYMENT.md) for the CI deployment flow.
