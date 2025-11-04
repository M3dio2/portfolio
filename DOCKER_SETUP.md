# Portfolio Website Docker Setup

## Setup Complete

Your portfolio website is now running in a production-ready Docker container using nginx Alpine (lightweight).

## Access Information

**Primary URL:** http://localhost:8080
**Server IP:** http://69.62.118.146:8080

## Container Information

- **Container Name:** portfolio-container
- **Image:** portfolio-website:latest
- **Status:** Running (healthy)
- **Port Mapping:** 8080 (host) -> 80 (container)
- **Restart Policy:** unless-stopped (auto-restart on system reboot)

## Files Created

1. **Dockerfile** (`/root/portfolio/Dockerfile`)
   - Multi-stage build using nginx:alpine base image
   - Health checks configured
   - Optimized for production use

2. **nginx.conf** (`/root/portfolio/nginx.conf`)
   - Custom nginx configuration
   - Security headers enabled (X-Frame-Options, X-Content-Type-Options, etc.)
   - Gzip compression enabled
   - Cache control for static assets
   - Custom error handling

3. **docker-compose.yml** (`/root/portfolio/docker-compose.yml`)
   - Docker Compose configuration for easy container management
   - Volume mounting for live HTML updates without rebuild
   - Network configuration

4. **.dockerignore** (`/root/portfolio/.dockerignore`)
   - Excludes unnecessary files from Docker build context
   - Reduces image size and build time

## Volume Mounting for Live Updates

The container now uses **volume mounting** to serve the HTML file directly from the host filesystem. This means:

- Changes to `/root/portfolio/index.html` are immediately reflected in the browser
- No image rebuild required for HTML updates
- No container restart needed
- Perfect for rapid development and content updates

**How it works:**
The entire `/root/portfolio` directory is mounted as a read-only volume into the nginx html directory inside the container. When you edit `index.html` on the host, nginx serves the updated file instantly.

## Docker Commands Reference

### Using Docker Compose (Recommended)

Docker Compose simplifies container management and automatically handles volume mounting.

#### Start the container
```bash
cd /root/portfolio
docker-compose up -d
```

#### Stop the container
```bash
docker-compose down
```

#### Restart the container
```bash
docker-compose restart
```

#### View logs
```bash
docker-compose logs -f
```

#### View container status
```bash
docker-compose ps
```

### Using Docker CLI (Alternative)

#### View Container Status
```bash
docker ps | grep portfolio-container
```

#### View Container Logs
```bash
docker logs portfolio-container
docker logs -f portfolio-container  # Follow logs in real-time
```

#### Stop Container
```bash
docker stop portfolio-container
```

#### Start Container
```bash
docker start portfolio-container
```

#### Restart Container
```bash
docker restart portfolio-container
```

#### Remove Container
```bash
docker stop portfolio-container
docker rm portfolio-container
```

### Updating Content

#### For HTML/CSS/JS changes (No rebuild needed!)
```bash
# Simply edit the file
nano /root/portfolio/index.html

# Changes are immediately visible at http://localhost:8080
# No restart or rebuild required!
```

#### For configuration changes (nginx.conf, Dockerfile)
```bash
# Navigate to portfolio directory
cd /root/portfolio

# Rebuild the image
docker build -t portfolio-website:latest .

# Restart with docker-compose
docker-compose down
docker-compose up -d

# Or manually
docker stop portfolio-container
docker rm portfolio-container
docker run -d --name portfolio-container -p 8080:80 \
  -v /root/portfolio:/usr/share/nginx/html:ro \
  --restart unless-stopped portfolio-website:latest
```

## Technical Features Implemented

1. **Lightweight Base Image**
   - nginx:alpine (minimal size)
   - Fast startup time
   - Reduced attack surface

2. **Security**
   - Security headers (XSS protection, clickjacking prevention)
   - Hidden files access denied
   - Content type sniffing prevention
   - HTTPS-ready configuration

3. **Performance**
   - Gzip compression for text content
   - Cache headers for static assets (1 year)
   - Optimized nginx worker processes

4. **Reliability**
   - Health checks every 30 seconds
   - Auto-restart on failure
   - Proper error handling

5. **Production Ready**
   - Access and error logging
   - Proper file permissions
   - Clean shutdown handling

## Health Check

The container includes automated health checks:
- **Interval:** 30 seconds
- **Timeout:** 3 seconds
- **Start Period:** 5 seconds
- **Retries:** 3

View health status:
```bash
docker inspect --format='{{.State.Health.Status}}' portfolio-container
```

## Troubleshooting

### Container won't start
```bash
# Check logs
docker logs portfolio-container

# Verify port is not in use
netstat -tuln | grep 8080
```

### Cannot access website
```bash
# Verify container is running
docker ps | grep portfolio-container

# Test from inside server
curl http://localhost:8080

# Check firewall rules (if accessing from external network)
sudo ufw status
```

### Update website content
```bash
# Edit index.html
nano /root/portfolio/index.html

# Changes are immediately visible - no rebuild needed!
# Simply refresh your browser at http://localhost:8080
```

## Resource Usage

The nginx Alpine container is extremely lightweight:
- **Image Size:** ~50MB
- **Memory Usage:** ~5-10MB
- **CPU Usage:** Minimal (<1% idle)

## Notes

- The GSAP libraries are loaded from CDN, so the browser viewing the site needs internet access
- The container will automatically restart on system reboot
- Logs are stored in `/var/log/nginx/` inside the container
- The website is a single-page application with horizontal scrolling
