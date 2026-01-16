# IndiChess

## Features
- Turn-wise play with full chess rules: captures, check, checkmate, stalemate, castling, en passant
- Move validation and move history synced to backend
- Real-time play via WebSocket
- Matchmaking: "Start Match (Standard)" waits up to 90 seconds to find an opponent
- Authentication: local users + OAuth (Google/GitHub)
- Duplicate username/email prevention and custom exception handling
- Secure route redirects for authenticated/unauthenticated users

## Tech Stack
- Backend: Java, Spring Boot, Maven
- Database: MySQL
- Frontend: JavaScript, React, npm
- Real-time: WebSocket (Spring WebSocket)
- Build / CI: Maven, npm

## How to run

Prerequisites:
- Java 17+
- Maven
- Node.js 18+ and npm
- MySQL (or other supported DB)

Backend (in `IndiChessBackend`):
1. Set environment variables:
   - `DB_URL` (e.g. `jdbc:mysql://localhost:3306/indichessdb`)
   - `DB_USERNAME`
   - `DB_PASSWORD`
   - `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` (if using OAuth)
2. Build and run:

Frontend (in `IndiChessFrontend`):
1. Install and start:
   - `npm install`
   - `npm start`
