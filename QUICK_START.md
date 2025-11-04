# Portfolio Docker - Quick Start Guide

## Live Updates Without Rebuild

Your Docker setup now uses volume mounting for instant updates!

### Edit Your HTML
```bash
# Edit the HTML file
nano /root/portfolio/index.html

# Save and exit (Ctrl+X, Y, Enter)

# Refresh your browser - changes are LIVE!
# No rebuild, no restart required!
```

### Container Management

**Start the container:**
```bash
cd /root/portfolio
docker-compose up -d
```

**Stop the container:**
```bash
docker-compose down
```

**Restart the container:**
```bash
docker-compose restart
```

**View logs:**
```bash
docker-compose logs -f
```

**Check status:**
```bash
docker-compose ps
```

### Access Your Website

- Local: http://localhost:8080
- Server IP: http://69.62.118.146:8080

### How It Works

The `/root/portfolio` directory is mounted as a volume into the container. When you edit files on the host, nginx serves them directly without any caching or delay.

**Volume Mount:**
```
Host: /root/portfolio/index.html
  |
  v (mounted directly)
  |
Container: /usr/share/nginx/html/index.html
```

### When Do You Need to Rebuild?

**No rebuild needed for:**
- HTML changes
- CSS changes (if inline in HTML)
- JavaScript changes (if inline in HTML)
- Any content updates

**Rebuild required for:**
- nginx.conf changes
- Dockerfile changes
- Adding new files to the image (not recommended, use volumes instead)

To rebuild:
```bash
docker build -t portfolio-website:latest .
docker-compose down
docker-compose up -d
```

### Benefits

1. Instant updates - see changes immediately
2. No downtime - container keeps running
3. Faster development workflow
4. No image rebuild overhead
5. Separation of code from infrastructure
