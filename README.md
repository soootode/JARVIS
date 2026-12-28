# JARVIS

A personal AI assistant and cognitive scaffolding app: an external brain for clarity, planning and reflection.

## Features
- Chat interface with the assistant
- Daily view with feedback
- Weekly planning grid with inline editing
- Reminders stored in the database with a scheduler
- Notification polling in the frontend

## Stack
- Frontend: React (Vite)
- Backend: Python
- Database: Supabase

## Structure
- `frontend/` — React app (ChatView, DailyView, WeeklyView, NotificationPoller)
- `backend/` — API, auth, database, email and reminder services
- `supabase/` — database configuration

## Status
Working prototype. Notification delivery uses frontend polling for the local MVP; real push notifications (Service Worker) require HTTPS. See CHANGES.md for recent frontend and notification work.
