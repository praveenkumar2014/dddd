# Backend Deployment Guide — praveenkumar2014/dddd

## Runtime & Stack
- **Stack**: React, Tailwind CSS, Vite
- **Databases**: Supabase (PostgreSQL)
- **Port**: `5173`
- **Health Route Detected**: `False`

## Server Environment Variables
- `BASE_URL`

## Production Checklist
- Bind to `0.0.0.0:5173` inside containers.
- Configure strict CORS allowlists for production frontend origins.
- Configure structured logging and `/api/health` (or `/health`) readiness probe.
- Run database migrations before traffic cutover; keep previous container image tag for rollback.
