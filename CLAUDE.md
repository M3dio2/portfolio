# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a single-page portfolio website built with vanilla HTML, CSS, and JavaScript. The site features a horizontal scrolling design with GSAP animations, 3D parallax effects, and WebGL distortion shaders. It's containerized using Docker with nginx Alpine for production deployment.

## Architecture

### Single-File Application
The entire application is contained in `index.html` (1100 lines):
- **Lines 1-12**: HTML head with GSAP CDN imports (core, ScrollTrigger, ScrollToPlugin)
- **Lines 13-450**: Embedded CSS styles (including responsive design and navigation areas)
- **Lines 451-650**: HTML structure with 4 horizontal sections (Hero, About, Work, Contact)
- **Lines 651-1100**: Embedded JavaScript (GSAP ScrollTrigger, parallax effects, WebGL shader, navigation system)

### Key Design Patterns
1. **Horizontal Scrolling**: Uses GSAP ScrollTrigger to map vertical scroll to horizontal translation of a 400vw-wide container
2. **Smart Snap Scrolling**: GSAP's built-in snap functionality ensures sections align perfectly after scrolling stops
3. **Click Navigation**: Left/right screen areas enable intuitive section navigation with custom cursors
4. **3D Parallax**: Red circle decorative elements respond to both mouse movement and scroll progress
5. **WebGL Distortion**: Canvas overlay with fragment shader creates a mouse-following distortion effect
6. **Visual Navigation Dots**: Fixed navigation dots on the right side display current section (visualization-only, not interactive)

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
- **Snap Behavior**: Uses GSAP's built-in `snap: { snapTo: function }` for smooth section alignment
  - Adaptive snap duration: 0.2s (fast) to 0.6s (slow) based on scroll velocity
  - Snap conditionally disables during click navigation to prevent conflicts
  - `isNavigating` flag prevents double-jump when clicking and snapping simultaneously

### Click Navigation System
- **Left/Right Screen Areas**: Invisible navigation zones cover the left and right 45% of the viewport
- **Smart Click Detection**: Navigation only triggers when clicking the background (not links or interactive elements)
- **Custom Cursors**: Left area shows `w-resize` cursor, right area shows `e-resize` cursor
- **Smooth Animations**: 0.7s duration with `power2.inOut` easing using GSAP ScrollToPlugin
- **Section Boundaries**: Automatically prevents navigation beyond first/last sections
- **HTML Structure**: Navigation areas positioned absolutely with z-index: 50 to stay above content but below navigation dots

### Volume Mount Strategy
The Docker setup uses volume mounting (not COPY) for the HTML file. This means:
- Changes to `index.html` on the host are immediately served by nginx
- No container restart or image rebuild is needed for content updates
- Only nginx/Docker configuration changes require rebuilding

### Dependencies
All JavaScript libraries are loaded from CDN:
- GSAP 3.12.5 (core animation library)
- ScrollTrigger 3.12.5 (scroll-based animations)
- ScrollToPlugin 3.12.5 (smooth programmatic scrolling for click navigation)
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
- Main horizontal scroll animation: ScrollTrigger configuration with snap behavior
- Click navigation animations: 0.7s with `power2.inOut` easing
- Snap scroll duration: Adaptive 0.2s-0.6s based on velocity
- Red circle parallax: Mouse and scroll-based transformations
- Section entrance animations: Fade and scale effects
- Navigation dot transitions: CSS transitions for opacity and scale

### Changing Colors
- Primary background: `#000000` (black)
- Secondary background: `#FFFFFF` (white)
- Accent color: `#FF0000` (red) - used for interactive elements and emphasis
- All color definitions are in the CSS section (lines 12-393)

### WebGL Distortion Shader
- Canvas element with full viewport coverage and pointer-events: none
- Shader initialization in JavaScript section
- Fragment shader code creates distortion effect around mouse cursor
- Runs at 60fps using requestAnimationFrame

## Performance Considerations

- The WebGL canvas runs at 60fps and uses `requestAnimationFrame`
- GSAP ScrollTrigger uses `scrub: true` for smooth scroll-linked animations
- Red circles use `will-change: transform` for GPU acceleration
- nginx gzip compression reduces HTML payload from 27KB to ~8KB
- Container resource usage: ~5-10MB RAM, <1% CPU when idle

## Recent Session Changes

### Session: November 4, 2025 - Navigation & UX Improvements

**Major Enhancements:**

1. **Fixed Snap Scrolling Bug** (Critical Fix)
   - Replaced broken custom snap implementation with GSAP's built-in snap functionality
   - Now uses `snap: { snapTo: function }` within ScrollTrigger configuration
   - Adaptive snap duration (0.2s-0.6s) based on scroll velocity for natural feel
   - Added `isNavigating` flag to prevent snap/click navigation conflicts

2. **Implemented Left/Right Click Navigation**
   - Added intuitive section navigation: click right half to go forward, left half to go back
   - Created invisible navigation areas (45% viewport width each) with custom cursors
   - Smart click detection prevents navigation when clicking interactive elements (links, work items)
   - Smooth 0.7s animations using GSAP ScrollToPlugin with `power2.inOut` easing
   - Automatic boundary detection prevents navigation beyond first/last sections

3. **Fixed Window Resize Bugs**
   - Implemented proper section preservation during window resize events
   - Modified `setupHorizontalScroll()` to accept `preserveSection` parameter
   - Eliminates visual glitches and position jumping when browser window is resized
   - Calculates and restores correct scroll position based on current section index

4. **Made Navigation Dots Visualization-Only**
   - Removed all click handlers from navigation dots
   - Added `pointer-events: none` CSS to prevent interaction
   - Dots now serve purely as visual indicators of current section position
   - Improves UX consistency by having one primary navigation method (click areas)

5. **Fixed Double-Jump Bug**
   - Added conditional snap disabling during click navigation
   - `isNavigating` flag prevents simultaneous snap and click animations
   - Ensures perfect one-section-at-a-time navigation without overshooting

**Technical Changes:**
- Added GSAP ScrollToPlugin to CDN imports
- Expanded CSS for navigation area styling and cursors
- Refactored scroll setup to support section preservation
- Added event listeners for left/right navigation areas
- Updated snap configuration to be conflict-aware

**Files Modified:**
- `index.html`: +251 lines, -60 lines (311 net additions)
- File size increased from 909 to 1100 lines

**Testing Completed:**
- Snap scrolling behavior verified (smooth section alignment)
- Click navigation tested (left/right areas, boundary conditions)
- Resize functionality confirmed (section position preserved)
- Interactive element clicks tested (links, work items don't trigger navigation)
- Navigation dots visual feedback verified

**Known Behavior:**
- Navigation dots are now visual-only and cannot be clicked
- All section navigation is performed via left/right click areas or scroll
- Snap may briefly delay if rapidly switching between scroll and click navigation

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
