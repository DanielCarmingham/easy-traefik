# Local Traefik Setup

A simple local Traefik v3.6 reverse proxy for Docker on Mac.

## Files

| File | Description |
|------|-------------|
| `docker-compose.yml` | Docker Compose config for Traefik |
| `start_traefik.sh` | Start Traefik in detached mode |
| `stop_traefik.sh` | Stop Traefik |
| `tail_logs.sh` | Tail the last 100 log lines |

## Usage

```bash
./start_traefik.sh   # Start
./stop_traefik.sh    # Stop
./tail_logs.sh       # View logs
```

## Ports

- **80** - HTTP entrypoint for proxied services
- **8080** - Traefik dashboard (http://localhost:8080)

## Configuration

Traefik is configured to:
- Auto-discover Docker containers via the Docker socket
- Expose the dashboard (insecure mode, for local dev only)

Add labels to your other Docker services to route traffic through Traefik.

---
*Created 2025-12-26*
