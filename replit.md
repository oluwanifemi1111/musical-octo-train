# TAL MUR Homecare Website

## Overview
This is a static website for TAL MUR Homecare. The website features a simple, clean design with a green color scheme and includes navigation for various services and information pages.

## Project Structure
- `mur tal/` - Contains the website content
  - `index.html` - Main homepage with navigation and welcome message
- `server.py` - Python web server that serves the static files on port 5000
- `.gitignore` - Python-specific gitignore rules

## Technology Stack
- **Frontend**: Static HTML with embedded CSS
- **Server**: Python 3.11 with http.server module
- **Deployment**: Configured for autoscale deployment

## Development
The website runs on port 5000 using a Python HTTP server. The server is configured to:
- Serve files from the "mur tal" directory
- Disable caching for development (Cache-Control headers)
- Listen on 0.0.0.0:5000 to work with Replit's proxy

## Deployment
The project is configured for autoscale deployment, which is ideal for this stateless static website.

## Recent Changes
- 2025-10-04: Initial setup in Replit environment
  - Installed Python 3.11
  - Created server.py to serve static files
  - Configured workflow to run on port 5000
  - Set up deployment configuration
