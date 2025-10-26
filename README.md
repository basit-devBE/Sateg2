# Blue/Green Docker Compose

Simple blue/green deployment demo with Docker Compose.

## What it does
- Runs two app containers (`blue` and `green`)
- Uses Nginx to route traffic to the active container
- Automatically switches between containers for zero-downtime deployments

## Quick Start

1. **Setup environment**
```bash
cp .env.example .env
# Edit .env with your image names and settings
chmod +x ./nginx/entrypoint.sh
```

2. **Run the stack**
```bash
docker compose up -d
```

3. **Check status**
```bash
docker compose ps
docker compose logs nginx
```

## Environment Variables (.env)
```bash
BLUE_IMAGE=your-image:tag
GREEN_IMAGE=your-image:tag
ACTIVE_POOL=blue
PORT=3000
RELEASE_ID_BLUE=v1.0
RELEASE_ID_GREEN=v1.1
```

**Important:** No spaces around `=` in the .env file.

## Common Issues

**Image not found?**
```bash
docker pull your-image:tag  # Test if image exists
```

**Empty environment variables?**
- Check .env file formatting (no spaces around `=`)
- Don't run `./nginx/entrypoint.sh` directly on host

**Need to restart?**
```bash
docker compose down
docker compose up -d
```
