# Andreas Boutique

Luxury boutique site — React frontend + **two backend options**:

1. **MongoDB backend** (recommended) — Node.js + Express + MongoDB in `/backend` (JWT auth, products, orders).
2. **SQLite server** — lightweight API in `/server` (admin + products only).

## Run with MongoDB backend (recommended)

1. Install and run **MongoDB** locally (or use MongoDB Atlas and set `MONGODB_URI` in `backend/.env`).
2. **Backend:**
   ```bash
   cd backend && npm install && npm run dev
   ```
   API: http://localhost:5000
3. **Frontend:** from project root:
   ```bash
   npm install && npm run dev
   ```
   Site: **http://localhost:5173** (Vite proxies `/api` to the backend).

## Run with SQLite server (no MongoDB)

```bash
npm install
npm run dev:all
```

Then open **http://localhost:5173**.

## Admin login

- URL: http://localhost:5173/admin/login  
- Username: `admin`  
- Password: `admin123`

(MongoDB backend seeds this admin on first run.)

## Commands

| Command         | Description                    |
|-----------------|--------------------------------|
| `npm run dev`   | Frontend only (Vite)           |
| `npm run server`| SQLite API (port 3001)         |
| `npm run dev:all`| Frontend + SQLite API together |
| `npm run build` | Production build               |

Backend details (MongoDB): see **backend/README.md** (API routes, auth, orders, env vars).
