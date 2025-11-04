# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a single-page portfolio website built with vanilla HTML, CSS, and JavaScript. The site features a horizontal scrolling design with GSAP animations, 3D parallax effects, and WebGL distortion shaders. It's containerized using Docker with nginx Alpine for production deployment.

## Architecture

### Single-File Application
The entire application is contained in `index.html` (909 lines):
- **Lines 1-11**: HTML head with GSAP CDN imports
- **Lines 12-393**: Embedded CSS styles (including responsive design)
- **Lines 394-550**: HTML structure with 4 horizontal sections (Hero, About, Work, Contact)
- **Lines 551-909**: Embedded JavaScript (GSAP ScrollTrigger, parallax effects, WebGL shader)

### Key Design Patterns
1. **Horizontal Scrolling**: Uses GSAP ScrollTrigger to map vertical scroll to horizontal translation of a 400vw-wide container
2. **3D Parallax**: Red circle decorative elements respond to both mouse movement and scroll progress
3. **WebGL Distortion**: Canvas overlay with fragment shader creates a mouse-following distortion effect
4. **Section Navigation**: Fixed navigation dots on the right side for direct section access

### Container Architecture
- **Base Image**: nginx:alpine (lightweight, ~50MB)
- **Volume Mount**: `/root/portfolio` mounted to `/usr/share/nginx/html` for instant updates without rebuild
- **Port Mapping**: Container port 80 mapped to host port 8080 (127.0.0.1 only)
- **Health Checks**: Automated health monitoring every 30 seconds

## Development Commands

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

**Check container status:**
```bash
docker-compose ps
```

**View container health:**
```bash
docker inspect --format='{{.State.Health.Status}}' portfolio-container
```

### Content Updates

**Edit HTML (no rebuild required):**
```bash
nano /root/portfolio/index.html
# Changes are immediately visible at http://localhost:8080
# Refresh browser to see updates
```

**Rebuild image (only needed for nginx.conf or Dockerfile changes):**
```bash
cd /root/portfolio
docker build -t portfolio-website:latest .
docker-compose down
docker-compose up -d
```

### Testing

**Test from host:**
```bash
curl http://localhost:8080
```

**Verify port availability:**
```bash
netstat -tuln | grep 8080
```

## File Structure

```
/root/portfolio/
├── index.html           # Single-page application (HTML + CSS + JS)
├── Dockerfile           # Multi-stage nginx Alpine build
├── docker-compose.yml   # Container orchestration with volume mounts
├── nginx.conf           # Custom nginx config with security headers
├── .dockerignore        # Build context exclusions
├── DOCKER_SETUP.md      # Comprehensive Docker documentation
└── QUICK_START.md       # Quick reference for common tasks
```

## Important Implementation Details

### GSAP ScrollTrigger Configuration
- Horizontal scroll is achieved by pinning the `.scroll-container` and translating `.horizontal-sections`
- Total scroll distance: `(sections.length - 1) * window.innerWidth`
- Each section is exactly 100vw wide
- ScrollTrigger maps vertical scroll (0-300vh) to horizontal translation (0-300vw)

### Volume Mount Strategy
The Docker setup uses volume mounting (not COPY) for the HTML file. This means:
- Changes to `index.html` on the host are immediately served by nginx
- No container restart or image rebuild is needed for content updates
- Only nginx/Docker configuration changes require rebuilding

### Dependencies
All JavaScript libraries are loaded from CDN:
- GSAP 3.12.5 (core animation library)
- ScrollTrigger 3.12.5 (scroll-based animations)
- Requires internet access for the browser viewing the site

### Security Headers (nginx.conf)
The nginx configuration includes:
- X-Frame-Options: SAMEORIGIN (clickjacking protection)
- X-Content-Type-Options: nosniff
- X-XSS-Protection: 1; mode=block
- Referrer-Policy: no-referrer-when-downgrade
- Gzip compression for text content
- 1-year cache headers for static assets

## Access Information

- **Local**: http://localhost:8080
- **Server IP**: http://69.62.118.146:8080
- **Container Name**: portfolio-container
- **Image**: portfolio-website:latest

## Common Modifications

### Adding a New Section
1. Add new `<section>` to HTML structure (around line 394-550)
2. Update `.horizontal-sections` width calculation (currently 400vw for 4 sections)
3. Add corresponding navigation dot in `.nav-dots`
4. Update GSAP ScrollTrigger end value: `(sections.length - 1) * window.innerWidth`

### Modifying Animation Timings
- Main horizontal scroll animation: `index.html:603-609` (ScrollTrigger configuration)
- Red circle parallax: `index.html:737-791`
- Section entrance animations: `index.html:794-850`
- Navigation dot transitions: CSS at `index.html:117-136`

### Changing Colors
- Primary background: `#000000` (black)
- Secondary background: `#FFFFFF` (white)
- Accent color: `#FF0000` (red) - used for interactive elements and emphasis
- All color definitions are in the CSS section (lines 12-393)

### WebGL Distortion Shader
- Canvas element: `index.html:30-38`
- Shader initialization: `index.html:551-650`
- Fragment shader code: `index.html:575-625` (distortion effect around mouse cursor)

## Performance Considerations

- The WebGL canvas runs at 60fps and uses `requestAnimationFrame`
- GSAP ScrollTrigger uses `scrub: true` for smooth scroll-linked animations
- Red circles use `will-change: transform` for GPU acceleration
- nginx gzip compression reduces HTML payload from 27KB to ~8KB
- Container resource usage: ~5-10MB RAM, <1% CPU when idle

## Troubleshooting

**Container won't start:**
```bash
docker logs portfolio-container
netstat -tuln | grep 8080  # Check if port is in use
```

**Changes not visible:**
- Hard refresh browser (Ctrl+Shift+R)
- Verify volume mount: `docker inspect portfolio-container | grep Mounts -A 10`
- Check file permissions: `ls -la /root/portfolio/index.html`

**WebGL not working:**
- Check browser console for WebGL errors
- Verify browser supports WebGL2
- Some browsers may block WebGL in certain security contexts
