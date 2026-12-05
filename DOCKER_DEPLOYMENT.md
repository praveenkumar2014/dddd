# Docker & Container Deployment — praveenkumar2014/dddd

## Container Strategy
- **Service Port**: `5173`
- **Existing Dockerfile**: `False`
- **Existing Docker Compose**: `False`

## Quick Start
```bash
docker compose --env-file .env up -d --build
```

## Coolify / VPS Reverse Proxy
- Expose container port `5173` internally on the proxy network.
- Configure health check endpoint and persistent volumes for uploads/databases if stateful.
