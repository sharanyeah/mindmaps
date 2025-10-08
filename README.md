<h1 align="center">MindEditor</h1>

<img src="https://entagir.ru/img/mind.png">


<h2 align="center"><a  href="https://mind.entagir.ru">mind.entagir.ru</a></h2>

## Description
MindEditor is a simple web-based mind map editor. Use it for creating and editing of your mind maps.
It supports loading and saving diagramms, as well as exporting them in .png.

The project is developed in pure javascript and uses HTML5 Canvas for rendering.
# MindEditor - Technical Documentation

## Overview
MindEditor is a professional mind mapping tool built with vanilla JavaScript that allows users to create, edit, and share interactive mind maps. The application supports both local storage and remote collaboration features.

## Tech Stack

### Frontend
- **Core Technologies:**
  - JavaScript (ES6+)
  - HTML5
  - CSS3
  
- **Build Tools:**
  - Webpack 5.x - Module bundler
  - Babel - JavaScript transpiler
  - webpack-dev-server - Development server

- **Key Libraries:**
  - UUID v10.x - Unique identifier generation
  - Canvas API - Graphics rendering

### Development Environment
- **Platform:** Replit
- **Runtime:** Node.js 20
- **Package Manager:** npm

## Project Structure

```
mindeditor/
├── app/                          # Application source code
│   ├── src/                      # JavaScript source files
│   │   ├── MindMap/             # Mind map core logic
│   │   │   ├── Events.js        # Event system for tracking changes
│   │   │   ├── MindMap.js       # Core mind map data structure
│   │   │   └── Utils.js         # Utility functions for node manipulation
│   │   ├── UI/                  # User interface components
│   │   │   ├── Loader.js        # Loading animation component
│   │   │   └── Tlaloc.js        # UI framework (menus, tabs, dialogs)
│   │   ├── Config.json          # Configuration settings
│   │   ├── Net.js               # Network communication & WebSocket
│   │   ├── Render.js            # Canvas rendering engine
│   │   ├── Utils.js             # Global utility functions
│   │   └── index.js             # Application entry point
│   ├── static/                  # Static assets
│   │   ├── samples/             # Sample mind maps
│   │   │   ├── MindEditor.json  # Demo mind map
│   │   │   └── Palms.json       # Sample data
│   │   └── system/              # System files
│   │       ├── Help.json        # Help documentation
│   │       └── Menu.json        # Menu structure
│   ├── style/                   # Stylesheets
│   │   ├── main.css            # Main application styles
│   │   └── ui.css              # UI component styles
│   ├── favicon.ico             # Application icon
│   └── index.html              # HTML entry point
├── dist/                        # Production build output (generated)
├── .github/                     # GitHub Actions workflows
│   └── workflows/
│       └── deploy.yml          # Deployment configuration
├── .gitignore                  # Git ignore rules
├── .replit                     # Replit configuration
├── LICENSE                     # GPL-3.0 license
├── package.json               # npm dependencies
├── package-lock.json          # Locked dependency versions
└── webpack.config.js          # Webpack build configuration
```

## Detailed Component Documentation

### Core Modules

#### 1. **index.js** (Application Entry Point)
**Purpose:** Main application controller and event handler
**Key Functions:**
- `init()` - Initialize application, load UI and temporary data
- `saveTempMaps()` - Save mind maps to localStorage on page unload
- `loadTempMaps()` - Restore mind maps from localStorage
- `canvasClickHandler()` - Handle canvas click events
- `canvasMouseMoveHandler()` - Track mouse movement and hover states
- `canvasWhellHandler()` - Zoom in/out with mouse wheel

**Global Variables:**
- `mindFiles` - Array of all open mind map files
- `mindFileCur` - Currently active mind map
- `canvas` - HTML5 canvas element for rendering
- `colors` - Color scheme configuration

#### 2. **MindMap/MindMap.js**
**Purpose:** Core data structure for mind maps
**Classes:**
- `MindFile` - Represents a mind map file with metadata
  - Methods: `load()`, `getMap()`
- `MindMap` - Main mind map data structure
  - Methods: `addNode()`, `deleteNode()`, `getStruct()`, `importFromStruct()`
- `Node` - Individual mind map node
  - Properties: id, x, y, name, parent, childs, color

#### 3. **MindMap/Utils.js**
**Purpose:** Utility functions for node manipulation
**Key Functions:**
- `addNode()` - Create new node with automatic color assignment
- `moveNode()` - Move node and all children
- `setColorNode()` - Change node color
- `transplantNode()` - Move node to different parent
- `calculateNodeCoords()` - Auto-position new nodes
- `isOverNode()` - Collision detection for node interaction
- `distance()` - Calculate distance between nodes

#### 4. **MindMap/Events.js**
**Purpose:** Event tracking and synchronization system
**Event Types:**
- `load` - Mind map loaded
- `add` - Node added
- `move` - Node moved
- `rename` - Node renamed
- `remove` - Node deleted
- `color` - Node color changed
- `transplant` - Node parent changed
- `file_rename` - File renamed

#### 5. **UI/Tlaloc.js**
**Purpose:** Custom UI framework for menus, dialogs, and tabs
**Components:**
- `Menu` - Dropdown menu system
- `ContextMenu` - Right-click context menus
- `Tabs` - Tab management
- `Dialog` - Modal dialogs

**Key Methods:**
- `addItem()` - Add menu item
- `addSeparator()` - Add menu divider
- `setCheck()` - Toggle checkbox state
- `setEnabled()` - Enable/disable menu item

#### 6. **UI/Loader.js**
**Purpose:** Loading animation component
**Methods:**
- `start()` - Show loader
- `stop()` - Hide loader
- `abort()` - Force hide loader

#### 7. **Render.js**
**Purpose:** Canvas rendering engine
**Key Functions:**
- `draw()` - Main render function
- `drawRootNode()` - Render root node
- `drawNode()` - Render child node
- `drawEdge()` - Draw connection between nodes
- `drawConnector()` - Draw node connector circles
- `drawDottedGrid()` - Background grid pattern
- `checkBounds()` - Calculate mind map boundaries

#### 8. **Net.js**
**Purpose:** Network communication and WebSocket handling
**Key Functions:**
- `insertRemoteFile()` - Create new remote file
- `updateRemoteFile()` - Update remote file
- `getRemoteFile()` - Fetch remote file
- `deleteRemoteFile()` - Delete remote file
- `subscribeToRemoteFile()` - Real-time updates via WebSocket
- `login()` - User authentication
- `register()` - User registration

**WebSocket Events:**
- `update` - File content updated
- `event` - Node event occurred
- `event-done` - Event processed
- `users` - User list updated

#### 9. **Utils.js**
**Purpose:** Global utility functions
**Functions:**
- `openLink()` - Open external URL
- `darkColor()` - Generate darker shade
- `opacityColor()` - Add transparency
- `parseColor()` - Parse color string
- `showNotification()` - Display notification
- `tsToDateTime()` - Format timestamp
- `$()` - DOM query selector shorthand

### Styling System

#### main.css
**Purpose:** Core application styles
**Key Sections:**
- CSS Variables - Color scheme and sizing
- Layout - Flexbox-based responsive layout
- Header - Top navigation bar
- Sidebar - Collapsible menu
- Canvas - Mind map rendering area
- Dialogs - Modal overlays
- Footer - Bottom information bar

#### ui.css
**Purpose:** UI component styles
**Components:**
- Menu system - Dropdown and context menus
- Tabs - Tab navigation
- Dialogs - Modal windows with draggable headers
- Buttons - Interactive elements

### Configuration Files

#### webpack.config.js
**Purpose:** Build configuration
**Features:**
- Entry point: `app/src/index.js`
- Output: `dist/` directory
- Loaders: CSS, file, babel
- Plugins: HTML, CSS extract, clean, copy
- Dev server: Port 5000, hot reload

#### package.json
**Dependencies:**
- uuid - Unique ID generation
**Dev Dependencies:**
- Webpack ecosystem
- Babel transpiler
- CSS/file loaders

#### .replit
**Purpose:** Replit platform configuration
**Workflows:**
- Server - npm start (webpack-dev-server)
- Port forwarding: 5000 → 80/443

## Features

### Basic Features
1. **Node Management**
   - Create root nodes (double-click canvas)
   - Add child nodes (click node)
   - Delete nodes (Ctrl+click)
   - Rename nodes (click text)

2. **Visual Customization**
   - Auto-color assignment
   - Custom color picker
   - Drag and drop positioning
   - Auto-layout algorithm

3. **File Operations**
   - Save/load local files (.json)
   - Export as image (PNG)
   - Multiple mind maps (tabs)

### Advanced Features
1. **Real-time Collaboration**
   - WebSocket synchronization
   - Multi-user editing
   - Conflict resolution
   - User presence indicators

2. **Local Storage**
   - Auto-save on page unload
   - Restore on page load
   - Session persistence

3. **Keyboard Shortcuts**
   - Ctrl+0 - Reset zoom
   - Ctrl++ - Zoom in
   - Ctrl+- - Zoom out
   - Shift+Drag - Transplant node
   - Ctrl+Click - Delete node

4. **Mouse Controls**
   - Left-click - Select/create
   - Right-click - Context menu
   - Wheel - Zoom
   - Shift+Wheel - Horizontal scroll
   - Drag - Move workspace/node

## Data Flow

### Local Operation
1. User interaction → Event handler (index.js)
2. Update MindMap data structure
3. Call Render.draw() to update canvas
4. Save to localStorage (on unload)

### Remote Collaboration
1. User action → Generate event (Events.js)
2. Send via WebSocket (Net.js)
3. Server broadcasts to all users
4. Receive event → Update MindMap
5. Re-render canvas

## Installation & Development

### Prerequisites
- Node.js 20+
- npm 9+

### Setup
```bash
# Install dependencies
npm install

# Start development server
npm start

# Build for production
npm run build
```

### Development Server
- URL: http://localhost:5000
- Hot reload: Enabled
- Port forwarding: 5000 → 80/443 (production)

## Deployment

### Via Replit
1. Click "Run" button
2. Application builds and starts automatically
3. Access via Replit webview

### Via GitHub Actions
1. Push to main branch
2. Workflow builds project
3. Deploys to configured server via rsync
4. See `.github/workflows/deploy.yml`

## API Configuration

Edit `app/src/Config.json`:
```json
{
    "scheme": "http",
    "host": "localhost:8182",
    "wsSheme": "ws"
}
```

**Production settings:**
- scheme: "https"
- host: "your-domain.com"
- wsSheme: "wss"

## Browser Compatibility
- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Mobile browsers (responsive design)

## License
GPL-3.0-or-later

## Contributing
1. Fork repository
2. Create feature branch
3. Make changes
4. Test thoroughly
5. Submit pull request

## Troubleshooting

### Common Issues

**Mind map not saving:**
- Check localStorage availability
- Verify JSON structure

**WebSocket connection fails:**
- Check Config.json settings
- Verify server is running
- Check network/firewall

**Canvas rendering issues:**
- Clear browser cache
- Check console for errors
- Verify browser compatibility

## Performance Optimization

### Current Optimizations
- Canvas rendering batching
- Event throttling on mouse move
- Lazy loading of system files
- LocalStorage caching

### Best Practices
- Keep mind maps under 1000 nodes
- Use tabs for multiple maps
- Clear old localStorage data periodically

## Security Considerations
- All data stored locally by default
- Remote storage requires authentication
- WebSocket uses session tokens
- No sensitive data in localStorage

## Future Enhancements
- Export to multiple formats
- Import from other mind map tools
- Advanced styling options
- Presentation mode
- Mobile app version
