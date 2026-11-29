# Project Structure

## Root Directory
```
AngryBirdsCopilotDeepSeekV4/
├── index.html           # Main HTML page
├── README.md           # Comprehensive documentation (Portuguese)
├── executar.bat        # Windows batch script to launch server+browser
├── servidor.js         # Node.js static file server
├── .gitignore          # Git ignore rules
├── .nojekyll           # Disable Jekyll processing for GitHub Pages
├── .kiro/              # Kiro configuration (this directory)
└── .playwright-mcp/    # Playwright configuration
```

## Source Code Organization

### `/js` - JavaScript Modules
```
js/
├── audio.js            # Web Audio API synthesis (all game sounds)
├── entities.js         # Material definitions, bird types, factories, drawing
├── levels.js           # 5 game level definitions
├── game.js             # Core game engine: physics, damage, abilities, camera
└── main.js             # Interface, controls, and render loop
```

### `/css` - Styling
```
css/
└── style.css          # HUD, overlays, buttons, responsive design
```

### `/vendor` - Third-party Libraries
```
vendor/
└── matter.min.js      # Matter.js physics engine (0.19.0)
```

### `/docs` - Documentation Assets
```
docs/
├── 01-mira.png        # Screenshot: aim preview
├── 02-fisica.png      # Screenshot: physics in action
├── 03-castelo.png     # Screenshot: final castle level
├── 04-vitoria.png     # Screenshot: victory screen
└── 05-celular.png     # Screenshot: mobile gameplay
```

## File Loading Order
1. `vendor/matter.min.js` - Physics engine (must load first)
2. `js/audio.js` - Audio system initialization
3. `js/entities.js` - Game entity definitions
4. `js/levels.js` - Level data
5. `js/game.js` - Core game logic
6. `js/main.js` - UI and entry point

## Namespace Structure
- `AB` - Global namespace for all game components
- `AB.Audio` - Audio synthesis system
- `AB.Entities` - Material and entity definitions
- `AB.Levels` - Level data and management
- `AB.Game` - Main game engine class

## Data Flow
1. **Initialization**: `main.js` creates `AB.Game` instance
2. **Rendering**: Custom Canvas 2D renderer (not Matter.js default)
3. **Physics**: Matter.js handles collisions and motion
4. **Audio**: Web Audio API generates sounds based on physics events
5. **UI**: DOM manipulation for HUD and overlays

## Key Architecture Patterns

### Module Pattern
```javascript
(function() {
  'use strict';
  // Module code
  window.AB = window.AB || {};
  AB.ModuleName = {
    // Public API
  };
})();
```

### Game State Management
- **Fixed-step simulation**: Consistent physics across frame rates
- **Deferred actions**: Queue for physics events to avoid reentrancy
- **Camera system**: Follows bird in flight, returns to slingshot
- **Responsive design**: Adapts to screen size and orientation

### File Conventions
- **Portuguese comments**: All documentation in Brazilian Portuguese
- **Self-contained files**: Each file has a clear single responsibility
- **No external dependencies**: Beyond vendored Matter.js
- **Mobile-first CSS**: `touch` class added based on device detection