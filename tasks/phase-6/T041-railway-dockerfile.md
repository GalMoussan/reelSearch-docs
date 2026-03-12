# T041 — Railway Dockerfile for Worker

## Meta
- **Phase:** 6 — Polish & Deploy
- **Agent Type:** infra
- **Depends On:** T036, T009
- **Blocks:** T043
- **Branch:** `feat/T041-railway-dockerfile`

## Objective
Create a Dockerfile for the BullMQ worker with yt-dlp and ffmpeg installed, plus a docker-compose.yml for local development with Redis and Postgres.

## Context
The BullMQ worker (T009) processes reel URLs asynchronously and requires yt-dlp (for downloading Instagram reels) and ffmpeg (for audio extraction). These system dependencies need to be installed in the Docker image. Railway hosts the worker as a separate service. For local development, docker-compose provides Redis and Postgres so developers do not need to install them locally.

## Tasks
1. **Create worker Dockerfile** (`Dockerfile.worker`)
   - Base image: Node.js 20 Alpine
   - Install system dependencies: ffmpeg, python3, pip
   - Install yt-dlp via pip
   - Copy package.json and install Node dependencies
   - Copy worker source code
   - Set entrypoint to run the BullMQ worker process
   - Multi-stage build to minimize image size
   - Non-root user for security

2. **Create docker-compose for local dev** (`docker-compose.yml`)
   - Postgres 15 service with pgvector extension
   - Redis 7 service
   - Volume mounts for data persistence
   - Health checks for both services
   - Expose standard ports (5432, 6379)
   - Optional worker service using Dockerfile.worker

## Files to Create/Modify
```
Dockerfile.worker     # Docker image for BullMQ worker with yt-dlp + ffmpeg
docker-compose.yml    # Local dev setup with Postgres + Redis
```

## Acceptance Criteria
- [ ] Dockerfile.worker builds successfully
- [ ] Worker image includes yt-dlp and ffmpeg
- [ ] Worker process starts and connects to Redis
- [ ] docker-compose.yml starts Postgres with pgvector and Redis
- [ ] Health checks pass for both services
- [ ] Data persists across container restarts via volumes
- [ ] Worker runs as non-root user
- [ ] Image size is reasonable (multi-stage build)
