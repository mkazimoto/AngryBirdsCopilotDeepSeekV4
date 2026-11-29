# Technology Stack

## Core Technologies
- **HTML5**: Standard HTML5 with Canvas element
- **CSS3**: Responsive design with mobile-first approach
- **Vanilla JavaScript**: No frameworks or build tools
- **Matter.js**: Physics engine (0.19.0 minified, vendored)

## Key Libraries
- `matter.min.js` (0.19.0) - Physics engine
- **No additional dependencies** - All other code is custom

## Architecture
- **IIFE pattern**: Immediately Invoked Function Expressions for encapsulation
- **Namespace pattern**: Uses `AB` global namespace for game components
- **Module separation**: Files organized by responsibility (audio, entities, levels, game logic, main)

## Audio System
- **Web Audio API**: Real-time audio synthesis
- **No external files**: All sounds generated programmatically
- **Oscillators and noise buffers**: For sound effects
- **Music sequencer**: Pentatonic scale with lookahead scheduling

## Development Tools
- **Local server**: `servidor.js` (Node.js static server)
- **Batch script**: `executar.bat` for easy local testing
- **No build system**: Files loaded directly via script tags
- **No package manager**: All dependencies vendored

## Common Commands

### Development
```bash
# Run local server (Node.js required)
node servidor.js

# Open game with automatic browser launch
executar.bat

# Direct file access (no server needed)
open index.html  # Opens in default browser
```

### Testing
- **No automated tests**: Manual testing only
- **Cross-browser testing**: Chrome, Firefox, Safari (desktop/mobile)
- **Mobile testing**: Use local network IP from server output

### Deployment
- **GitHub Pages**: Repository configured for GitHub Pages hosting
- **No build step**: Simply push to repository
- **Static hosting**: Works on any static file server

## Browser Requirements
- Modern browsers with Canvas and Web Audio API support
- Mobile browsers with touch support
- JavaScript enabled (required)
- No Internet required (all files local)

## Code Style
- **Portuguese comments**: All documentation/comments in Brazilian Portuguese
- **Vanilla JS**: No ES6 modules, uses classic script loading
- **Semicolons**: Always used
- **Single quotes**: Preferred for strings
- **'use strict'**: Applied in all IIFEs
- **Camel case**: Function and variable names
- **UPPER_CASE**: Constants