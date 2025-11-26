# Simple Poker Site (Play Money) - Ready to run

This is a minimal poker site (very simple UI) for local testing and learning.
Includes:
- Accounts (register/login)
- Texas Hold'em & Omaha tables
- Play-money chips with request-chips endpoint
- Real-time via WebSocket
- 7-second auto-fold timer

## Run backend
```
cd backend
npm install
npm run dev
```
Backend runs on http://localhost:4000

## Run frontend
```
cd frontend
npm install
npm run dev
```
Frontend (Vite) runs on http://localhost:5173

Open multiple tabs to simulate multiple players.

Note: This is play-money only. Not production-ready.
