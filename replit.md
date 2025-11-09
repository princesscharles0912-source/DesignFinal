# Sirens Digital Marketing Website

## Overview
This is a static website for Sirens, a digital marketing and brand audio identity agency. The website was built using Pinegrow, a visual web design tool, and features a modern, animated design showcasing Sirens' services in audio branding, content creation, ad shoots, SEO, web design, and brand identity.

## Project Type
Static HTML/CSS/JavaScript website

## Architecture

### Structure
- **Static Assets**: All HTML, CSS, JavaScript, images, and fonts are pre-built and stored in the project
- **Web Server**: Simple Python HTTP server serving static files on port 5000
- **No Build Process**: The website is ready to serve as-is, with no compilation or bundling required

### Key Directories
- `/` - Root HTML files (index.html, longevity-intelligence.html)
- `/about/` - About page
- `/contact/` - Contact page
- `/ventures/` - Ventures page
- `/longevity-intelligence/` - Longevity Intelligence content
- `/the-intelligence-report/` - Blog posts and articles
- `/the-longevity-library/` - Library section
- `/assets/` - All static assets (CSS, JS, images, fonts)
- `/_pginfo/` - Pinegrow metadata
- `/_pgbackup/` - Pinegrow backups

### Technology Stack
- **Frontend**: HTML5, CSS3, JavaScript (pre-compiled)
- **Server**: Python 3.11 with built-in HTTP server
- **Design Tool**: Pinegrow (visual web design)

## Setup & Configuration

### Development
The website runs on a Python HTTP server configured to:
- Bind to `0.0.0.0:5000` for Replit compatibility
- Serve all static files from the project root
- Disable caching for development
- Allow address reuse for easy restarts

### Deployment
Configured for Replit Autoscale deployment:
- **Target**: `autoscale` (stateless website)
- **Run Command**: `python3 server.py`
- No build step required

## Recent Changes

### 2025-11-09: Complete Content Replacement from Sample Site
- **Content Migration**: Replaced ALL text content with content from https://samplesirens.netlify.app/ while preserving all design, animations, and styling
- **Sound Wave Animation**: Replaced molecule animation with professional sound wave/equalizer animation (40 animated vertical bars) above "SIRENS" heading
- **Services Updated**: Updated all service labels and descriptions to match sample site:
  - Brand Theme Song / Audio Identity
  - Social Authority Content Creation
  - Professional Ad Shoots
  - SEO & Ads
  - Web Design
  - The Brand Book
- **Hero Section**: Updated to "We create signature sounds and comprehensive digital experiences that make your brand unforgettable - heard even before it's seen."
- **Section Headings**: "Why Your Brand Needs a Sound", "Full-Spectrum Digital Marketing", "Let's Create Something Amazing Together"
- **Quote Update**: Replaced longevity quote with brand sound messaging
- **Zero Longevity References**: Completely removed all remaining longevity-related content from index.html
- **Verification**: Sound wave animation working perfectly, all content matches sample site
- Preserved all design elements: animations, SVG graphics, layout, colors, and styling

### 2025-11-09: Final Brand Polish - Logo Image & Molecule Animation
- **Logo Image**: Replaced text logo with actual Sirens logo image (assets/images/sirens-logo.jpg) across all 48 pages
- **Molecule Animation**: Created canvas-based molecule/dot animation (assets/js/molecule-animation.js) above "Sirens" heading on main page
- **Removed "Denner"**: Updated index.html main heading to show only "Sirens" (not "Sirens Denner")
- **Photo Cleanup**: Verified and removed all remaining photograph references from 42 HTML files
- **Verification**: Architect-reviewed and approved - all core requirements successfully implemented
- Preserved all design elements: animations, SVG graphics, layout, colors, and styling

### 2025-11-09: Complete Sirens Rebranding & Dot Animation
- **Logo**: Replaced "Jasmina" SVG logo with "Sirens" text across all 48 HTML pages
- **Hero Animation**: Created canvas-based dot convergence animation (assets/js/hero-dots.js) replacing lady figure photographs
- **Navigation**: Updated all menus - "J. Ventures" → "Services", "Longevity Intelligence" → "Sound Demos"
- **Content**: Updated all service descriptions, hero sections, and footer with Sirens marketing copy
- **Meta Tags**: Updated titles, descriptions, keywords, OpenGraph, and Twitter cards across all pages
- **Contact**: Changed all email addresses from jasminadenner.com to sirens.agency
- **Social Media**: Updated LinkedIn, Twitter, Instagram links to Sirens agency accounts
- **Photographs**: Removed all lady figure images, replaced with animated dots converging from both sides
- **Verification**: Architect-reviewed and approved - all 48 pages consistently branded as Sirens
- Preserved all design elements: animations, SVG graphics, layout, colors, and styling

### 2025-11-08: Content Replacement with Sirens Branding
- Replaced main visible content with Sirens brand audio identity agency content from samplesirens.netlify.app
- Changed headlines, service descriptions, and body text throughout the site
- Preserved all design elements: animations, SVG graphics, layout, colors, and styling
- Content-only changes - no visual design modifications

### 2025-11-08: Initial Replit Setup
- Installed Python 3.11
- Created `server.py` with cache-control headers and port reuse
- Fixed all hardcoded URLs from jasminadenner.com to relative paths (48 HTML files)
- Configured workflow to run on port 5000
- Set up deployment configuration for production
- Added .gitignore for Python and Replit files

## Important Notes

### URL Fix
All HTML files originally contained hardcoded URLs pointing to `http://jasminadenner.com/` and `https://jasminadenner.com/`. These have been replaced with relative paths (e.g., `/assets/...`) to work properly in the Replit environment.

### External Dependencies
The website references some external services:
- Google Tag Manager (analytics)

### Cache Control
The server is configured to disable browser caching during development to ensure changes are immediately visible. This is important because Replit shows the website in a nested iframe.

## Maintenance

### Adding New Content
1. Edit HTML files directly or use Pinegrow
2. Place any new assets in the appropriate `/assets/` subdirectory
3. Ensure all URLs are relative (not absolute)
4. Restart the workflow to see changes

### Troubleshooting
- If changes aren't visible: Check that the workflow is running and restart it
- If assets don't load: Verify URLs are relative paths, not absolute URLs
- If port conflicts occur: The server now includes `allow_reuse_address = True`

## User Preferences
None specified yet.
