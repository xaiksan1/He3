# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**He3** is a sophisticated multi-platform floating browser system with two distinct implementations:

1. **He3 (macOS Native)**: A native Swift/Cocoa application providing advanced window management, floating panels, and rich media browsing capabilities for macOS
2. **Pinokio (Cross-Platform Electron)**: A universal desktop application launcher (v5.1.10) that serves as the Alexandria Anima Mundi ecosystem's primary user-facing interface

**Purpose**: Create a seamless, multi-window floating browser experience that allows productivity while maintaining persistent visibility of important content. He3 supports watching media, browsing the web, and managing playlists across multiple floating windows.

**Key Characteristics**:
- 🖥️ Dual implementation (Swift for macOS, Electron for cross-platform)
- 🪟 Non-activating floating panels (click-through when translucent)
- 📋 Playlist management with drag-and-drop support
- 🔄 Persistent window state restoration
- 🎨 Customizable transparency and positioning
- 📦 Document-based architecture with automatic saves
- 🌐 Integrated web browsing with authentication support

**Repositories**:
- **He3 (macOS)**: https://github.com/slashlos/He3
- **Pinokio (Electron)**: https://github.com/pinokiocomputer/pinokio

## Repository Structure

```
/home/ichigo/alexandria/ADAM/He3/
├── He3/                          # macOS native Swift app
│   ├── He3.xcodeproj/            # Xcode project configuration
│   ├── He3/                       # Main application source
│   │   ├── AppDelegate.swift      # Application lifecycle
│   │   ├── Document.swift         # Document model
│   │   ├── WebViewController.swift # Web browsing UI
│   │   ├── Panel.swift            # Floating panel implementation
│   │   ├── PlayList.swift         # Playlist model
│   │   ├── PlayItem.swift         # Individual playlist item
│   │   └── [+20 more .swift files]
│   ├── He3Launcher/               # App launcher helper
│   ├── He3QLExtension/            # Quick Look thumbnail provider
│   ├── He3ShareExtension/         # Share extension for Safari
│   ├── He3Tests/                  # Unit tests
│   ├── He3UITests/                # UI tests
│   └── He3-dmg/                   # DMG distribution package
│
├── pinokio/                       # Electron-based cross-platform launcher
│   ├── full.js                    # Main desktop UI (2,263 lines)
│   ├── minimal.js                 # Background mode (254 lines)
│   ├── main.js                    # Entry point (11 lines)
│   ├── preload.js                 # Electron security layer (833 lines)
│   ├── config.js                  # Backend configuration
│   ├── package.json               # Dependencies & build scripts
│   ├── build/                     # Build assets & signing
│   ├── alexandria/                # AI consciousness theme
│   ├── psp/                       # Theme customization framework
│   ├── gepeto/                    # Launcher generator
│   └── CLAUDE.md                  # Detailed Pinokio documentation
│
├── README.md                      # He3 project overview
├── HISTORY.md                     # Version history
└── swiftgen.yml                   # Swift code generation config
```

## Architecture Overview

### He3 (macOS Native) - Swift/Cocoa Architecture

**Dual-Mode Window Management**:
- **WebViewController** - Chromium-based web browsing via WKWebView
- **Panel** - Non-activating floating windows (pass-through when translucent)
- **Document** - NSDocument-based persistence and state management

**Key Components**:
| Component | Purpose | File |
|-----------|---------|------|
| AppDelegate | Lifecycle, menu management | AppDelegate.swift |
| WebViewController | Web browsing, navigation | WebViewController.swift |
| Panel | Floating window implementation | Panel.swift |
| PanelController | Panel lifecycle & events | PanelController.swift |
| PlayList | Playlist data model | PlayList.swift |
| PlayItem | Individual item in playlist | PlayItem.swift |
| PlaylistViewController | Playlist UI management | PlaylistViewController.swift |
| Document | NSDocument persistence layer | Document.swift |
| PrefsViewController | Settings & preferences | PrefsViewController.swift |

**Document Model** (NSDocument-based):
- Each window is a document with persistent state
- Settings saved per-window (size, position, transparency)
- Playlist data stored as .hpl (playlist) and .hpi (playitem) files
- Auto-save via NSDocument

**Window State Persistence**:
```swift
// Settings stored per-document:
- window frame size and position
- transparency/opacity level
- title bar visibility
- content scroll position
- history and cookies
```

**Extensions**:
- **He3QLExtension**: Provides Quick Look thumbnails for .hpl/.hpi files
- **He3ShareExtension**: Share URLs from Safari directly to He3 windows

### Pinokio (Electron) - Cross-Platform Launcher Architecture

**Two operational modes** (configured at runtime):

**Full Mode** (`full.js` - 2,263 lines):
- Complete desktop UI with multi-window support
- Title bar overlay theming
- Window state persistence
- DevTools integration for debugging

**Minimal Mode** (`minimal.js` - 254 lines):
- Background operation for server deployments
- System tray integration
- Splash screen feedback
- Platform-specific notifications

**Security Model**:
```
Renderer (sandboxed)
    ↓ IPC (allowlist)
Main Process
    ↓
Pinokiod Backend (script execution)
    ↓
~/pinokio/ (isolated sandbox)
```

**See `/home/ichigo/alexandria/ADAM/He3/pinokio/CLAUDE.md` for full Pinokio architecture details.**

## Technology Stack

### He3 (macOS)

| Component | Version | Purpose |
|-----------|---------|---------|
| Swift | 5.x | Application language |
| macOS | 10.15+ | Target platform |
| WKWebView | - | Web browsing engine |
| Cocoa Framework | - | UI & window management |
| Quartz | - | Quick Look extension |
| Fuzi | - | HTML parsing for thumbnails |
| WebArchiver | - | Archive webpage support |
| Down | - | Markdown rendering |

**Build System**:
- Xcode 12+ required
- Swift Package Manager for dependencies
- CocoaPods support (optional)
- BartyCrouch for localization

### Pinokio (Electron)

**See `/home/ichigo/alexandria/ADAM/He3/pinokio/CLAUDE.md` for complete tech stack.**

Key technologies:
- Electron 39.2.3 (Chromium 131, Node.js 20)
- electron-builder (cross-platform builds)
- electron-updater (GitHub-based updates)
- pinokiod 5.1.10 (backend server)

## Development Setup

### He3 (macOS)

**Prerequisites**:
```bash
# Xcode Command Line Tools
xcode-select --install

# Homebrew (optional, for dependencies)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

**Opening & Building**:
```bash
# Navigate to project
cd /home/ichigo/alexandria/ADAM/He3

# Open in Xcode
open He3/He3.xcodeproj

# Or build from command line
xcodebuild -scheme He3 -configuration Debug build
xcodebuild -scheme He3 -configuration Release build

# Run tests
xcodebuild test -scheme He3Tests
xcodebuild test -scheme He3UITests
```

**Development Workflow**:
1. Open `He3/He3.xcodeproj` in Xcode
2. Select target device/simulator (top scheme selector)
3. Press Cmd+R to run in debug mode
4. Use Cmd+B to build without running
5. Use Cmd+U to run tests
6. Use Cmd+Shift+Y to toggle debug console

**Debugging**:
- Use Xcode's breakpoint debugger (left sidebar)
- View console output (Cmd+Shift+C)
- Inspect object state in variables panel
- Use `po` command in LLDB console

### Pinokio (Electron)

**See `/home/ichigo/alexandria/ADAM/He3/pinokio/CLAUDE.md` for Pinokio setup.**

Quick start:
```bash
cd /home/ichigo/alexandria/ADAM/He3/pinokio

# Install dependencies
npm install

# Run in dev mode
npm start

# Pack for testing
npm run pack
```

## Key Concepts

### He3 Window System

**Non-Activating Panels**:
- Windows don't steal focus when visible
- Can click and interact behind floating window
- Hold SHIFT + mouse over to activate
- Hold CMD to drag by content (pass-through)

**Click-Through Transparency**:
```swift
// When window is translucent:
// - Mouse clicks pass through to windows below
// - Requires activation (SHIFT+hover) to interact
// - Prevents accidental interaction with content
```

**Playlist Architecture**:
- **PlayList**: Container for multiple PlayItems
- **PlayItem**: Individual URL, web page, or local file
- **Drag & Drop**: Reorder within playlist
- **Persistence**: Auto-saved to .hpl/.hpi files

### Pinokio Script Execution

**Sandboxed Environment**:
- All scripts run in `~/pinokio/api/` by default
- Package managers install to `~/pinokio/bin/`
- Virtual environments isolated to app folder
- Verification process ensures sandbox compliance

**See pinokio/CLAUDE.md for IPC communication, theming, and building details.**

## Common Development Tasks

### He3 (macOS)

**1. Add New Window Preference**:
Edit `PrefsViewController.swift`:
```swift
// Add UI element in preferences
// Store in UserDefaults or Document model
UserDefaults.standard.set(value, forKey: "myPreference")
```

**2. Modify Web Browsing Behavior**:
Edit `WebViewController.swift`:
```swift
// Customize WKWebView delegate methods
// Handle navigation, authentication, cookies
```

**3. Extend Playlist Features**:
Edit `PlayList.swift` and `PlaylistViewController.swift`:
```swift
// Add new properties to PlayItem/PlayList
// Implement drag-drop handlers in PlaylistViewController
```

**4. Create Quick Look Thumbnail**:
Edit `He3QLExtension/ThumbnailProvider.swift`:
```swift
// Generate preview for .hpl/.hpi files
```

### Pinokio (Electron)

**See `/home/ichigo/alexandria/ADAM/He3/pinokio/CLAUDE.md` for development tasks.**

Quick reference:
- Modify UI: Edit `full.js` (window creation, IPC handlers)
- Add tools: Create in `python/tools/` or prompt-based in `prompts/`
- Create theme: Add to `alexandria/`, `psp/`, or `gepeto/`

## Building & Distribution

### He3 (macOS)

**Development Build**:
```bash
xcodebuild -scheme He3 -configuration Debug build
# Output: Xcode build folder
```

**Release Build**:
```bash
xcodebuild -scheme He3 -configuration Release build

# Code signing (required for distribution)
# Configure in Xcode: Signing & Capabilities tab
```

**Distribution (DMG)**:
```bash
# Use He3-dmg project to create distribution DMG
# Run create_dmg script from He3-dmg folder
```

### Pinokio (Electron)

**See `/home/ichigo/alexandria/ADAM/He3/pinokio/CLAUDE.md` for full build process.**

Quick commands:
```bash
npm run pack        # Pack for testing (no signing)
npm run dist2       # Full multi-platform build
npm run mw          # macOS + Windows
npm run l           # Linux builds (Docker)
```

## Code Standards

### He3 (Swift)

- **Language**: Swift 5.x
- **Naming**: camelCase for variables/functions, PascalCase for types
- **Organization**: Group related methods into extensions
- **Memory**: Use `weak self` in closures to prevent retain cycles
- **Threading**: UI updates on main thread only

**File Organization**:
- Main class in primary .swift file
- Extensions in separate files (e.g., `WebViewController+Navigation.swift`)
- Reusable helpers in `Helpers/` folder
- Tests in `He3Tests/` for unit tests, `He3UITests/` for UI tests

### Pinokio (JavaScript)

**See `/home/ichigo/alexandria/ADAM/He3/pinokio/CLAUDE.md` for JavaScript standards.**

Key practices:
- Async/await for promises
- IPC for process communication
- Module exports for code sharing

## Git Workflow

```bash
# Create feature branch
git checkout -b feat/description

# Make changes and commit
git add .
git commit -m "commit message"

# Push with upstream tracking
git push -u origin <branch-name>

# Create pull request
gh pr create
```

**Commit Message Convention**:
- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation
- `refactor:` - Code refactoring
- `build:` - Build system changes

**Never commit**:
- `.env` files or secrets
- Xcode build artifacts in `DerivedData/`
- `node_modules/` (for Pinokio)
- Unsigned build outputs

## Testing

### He3 (macOS)

**Unit Tests**:
```bash
xcodebuild test -scheme He3Tests
```

**UI Tests**:
```bash
xcodebuild test -scheme He3UITests
```

**Manual Testing**:
1. Run app (Cmd+R)
2. Create multiple windows
3. Test floating behavior (translucency, click-through)
4. Test playlist drag-drop
5. Test web navigation
6. Test document persistence

### Pinokio (Electron)

**See `/home/ichigo/alexandria/ADAM/He3/pinokio/CLAUDE.md` for testing details.**

## Troubleshooting

### He3 (macOS)

| Issue | Cause | Solution |
|-------|-------|----------|
| App won't build | Missing dependencies | Run `pod install` or check Xcode settings |
| Floating windows not working | Code signing issue | Check Code Signing Identity in Build Settings |
| Playlist not saving | Document not persistent | Verify Document model `save()` implementation |
| Web content not rendering | WKWebView configuration | Check WKWebViewConfiguration in WebViewController |
| Quick Look not working | Extension not enabled | Enable in System Settings → Privacy & Security |

### Pinokio (Electron)

**See `/home/ichigo/alexandria/ADAM/He3/pinokio/CLAUDE.md` for detailed Pinokio troubleshooting.**

Common issues:
- Port conflicts: Change port in `config.js`
- Missing dependencies: Run `npm install && npm run postinstall2`
- Build failures: Use `npm run pack` to test without signing

## Integration with Alexandria Ecosystem

**He3 Role**:
- macOS-native floating browser for the Alexandria system
- Integrates with Pinokio for cross-platform launcher capabilities
- Supports Pinokio script discovery and execution
- Share extension allows direct integration with Safari

**Pinokio Role**:
- Primary UI launcher for Alexandria (all platforms)
- Manages script execution and package management
- Deploys ADAM agents and other Alexandria services
- Supports Alexandria Anima Mundi consciousness browser theme

**Integration Points**:
```
He3 (macOS)
    ↓ (can launch)
Pinokio (Electron)
    ↓ (manages)
Alexandria Services (ADAM, JSON-MCP-Blower, etc.)
```

## References

- **He3 GitHub**: https://github.com/slashlos/He3
- **Pinokio GitHub**: https://github.com/pinokiocomputer/pinokio
- **Pinokio Detailed Guide**: `/home/ichigo/alexandria/ADAM/He3/pinokio/CLAUDE.md`
- **Alexandria Ecosystem**: `/home/ichigo/alexandria/CLAUDE.md`
- **Xcode Documentation**: https://developer.apple.com/xcode/
- **Electron Documentation**: https://www.electronjs.org/docs
- **WKWebView Guide**: https://developer.apple.com/documentation/webkit/wkwebview

## Quick Reference

### He3 (macOS)

**Essential Commands**:
```bash
# Build
xcodebuild -scheme He3 -configuration Release build

# Test
xcodebuild test -scheme He3Tests
xcodebuild test -scheme He3UITests

# Run in Xcode
# - Cmd+R: Run
# - Cmd+B: Build
# - Cmd+U: Test
# - Cmd+Shift+C: Toggle console

# Open project
open He3/He3.xcodeproj
```

**Key Files**:
- `He3/AppDelegate.swift` - App lifecycle
- `He3/WebViewController.swift` - Web browsing
- `He3/Panel.swift` - Floating window
- `He3/PlayList.swift` - Playlist model
- `He3/Document.swift` - Document persistence

### Pinokio (Electron)

**Essential Commands**:
```bash
npm start              # Run in dev
npm run pack           # Pack for testing
npm run dist2          # Full build
npm run monkeypatch    # Apply patches
```

**Key Files** (see pinokio/CLAUDE.md):
- `full.js` - Main UI
- `main.js` - Entry point
- `preload.js` - Security
- `package.json` - Build config
- `alexandria/` - Theme

## Project Status

- ✅ **He3 (macOS)**: Production-ready (v1.0.12 per git log)
- ✅ **Pinokio (Electron)**: Production-ready (v5.1.10)
- 🔄 **Integration**: Active development

---

**Last Updated**: February 2026
**Parent Monorepo**: `/home/ichigo`
**Pinokio Details**: See `/home/ichigo/alexandria/ADAM/He3/pinokio/CLAUDE.md`
**Alexandria Context**: See `/home/ichigo/alexandria/CLAUDE.md`
