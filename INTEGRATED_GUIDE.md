# Integrated Guide: From Components to Flying LLM Machine

**Everything You Need to Build, Deploy, and Use the Flying LLM System**

## Quick Navigation

This guide ties together all documentation for the He3 ecosystem. Start here, then dive into specific areas.

### 📚 Complete Documentation Map

```
You Are Here
    ↓
INTEGRATED_GUIDE.md (this file - overview & navigation)
    ↓
    ├─ FLYING_LLM_ARCHITECTURE.md
    │   └─ Complete system design & data flows
    │
    ├─ CLAUDE.md (He3 root project)
    │   ├─ macOS native Swift app
    │   ├─ Electron Pinokio launcher
    │   └─ Integration overview
    │
    ├─ pinokio/CLAUDE.md
    │   ├─ Pinokio desktop application
    │   ├─ Electron architecture
    │   ├─ npm scripts reference
    │   ├─ npm Scripts Reference
    │   └─ IPC communication
    │
    ├─ pinokio/gepeto/CLAUDE.md
    │   ├─ Launcher generation system
    │   ├─ App factory for LLMs
    │   └─ Template engine
    │
    ├─ pinokio/psp/CLAUDE.md
    │   ├─ Theming framework
    │   ├─ UI customization
    │   └─ Home page & app styling
    │
    └─ README.md (He3 project overview)
        └─ Project description and history
```

---

## The Big Picture: What Gets Built?

### What Are We Making?

A **Flying LLM Machine** - an intelligent assistant system that:

1. **Floats**: Windows that hover above your work (He3)
2. **Never Blocks**: You can see your code/document behind it
3. **Intelligent**: Powered by Claude, GPT, or local LLMs
4. **Manageable**: Launch/close/switch on demand (Pinokio)
5. **Beautiful**: Consistent theming across all components (PSP)
6. **Generatable**: Create new LLM assistants without coding (Gepeto)

### The Four Building Blocks

```
┌─────────────────┐
│      He3        │  Floating Windows + Transparency Control
│   (Frontend)    │  Non-blocking display of LLM conversations
└────────┬────────┘
         ↑
         │ IPC Bridge
         ↓
┌─────────────────┐
│    Pinokio      │  Desktop App + App Launcher
│  (Orchestrator) │  Manages which LLMs run, where, and when
└────────┬────────┘
         ↑
         │ HTTP API
         ↓
┌─────────────────┐
│   Pinokiod      │  Backend Server
│   (Backend)     │  Connects to LLM APIs, streams responses
└────────┬────────┘
         ↑
         │ Configured by Gepeto, Styled by PSP
         ↓
┌─────────────────┐
│  Gepeto + PSP   │  Factory + Theming
│  (Meta-Tools)   │  Generate apps, theme the interface
└─────────────────┘
```

---

## The 4 CLAUDE.md Files (and What's in Each)

### 1. `/home/ichigo/alexandria/ADAM/He3/CLAUDE.md`

**What it covers**: The He3 project as a whole (both Swift app and Pinokio integration)

**When to read it**:
- Want overview of both He3 (macOS) and Pinokio
- Need to understand how they integrate
- Want quick reference for both

**Key sections**:
- Architecture overview (He3 vs Pinokio)
- Technology stack for both systems
- Building & distribution for both
- Integration with Alexandria ecosystem

**You'll find**: "He3 is a floating browser. Pinokio launches apps. Together, they form Flying LLM Machine."

---

### 2. `/home/ichigo/alexandria/ADAM/He3/pinokio/CLAUDE.md`

**What it covers**: Pinokio deep-dive (Electron desktop app)

**When to read it**:
- Setting up Pinokio development environment
- Understanding Electron architecture
- Working with npm scripts
- Debugging IPC communication
- Building for all platforms

**Key sections** (in order):
1. **Quick Start** - Get running in 30 seconds
2. **First-Time Setup Walkthrough** - Step-by-step for beginners
3. **npm Scripts Reference** - What each build command does (including **monkeypatch explanation**)
4. **Working with Sub-Projects** - How to test themes independently
5. **Enhanced IPC Communication** - Real-world examples
6. **Testing & Debugging** - DevTools, performance profiling
7. **Troubleshooting Guide** - 30+ specific problems and solutions
8. **Managing Dependencies** - Updating pinokiod, Electron, etc.

**You'll find**: "Pinokio is a launcher. IPC messages route between Electron and renderer. Monkeypatch fixes native module builds."

---

### 3. `/home/ichigo/alexandria/ADAM/He3/pinokio/gepeto/CLAUDE.md`

**What it covers**: Gepeto - the LLM app factory

**When to read it**:
- Creating new LLM app templates
- Understanding how Gepeto generates apps
- Deploying custom LLM instances
- Enhancing the generator UI

**Key sections**:
- How Gepeto generates `pinokio.js` files
- Template system & customization
- Form processing & backend integration
- Common use cases (Python service, script runner, etc.)
- Integration with Flying LLM Machine

**You'll find**: "Gepeto generates launcher definitions. Give it parameters, it creates a ready-to-run LLM app."

---

### 4. `/home/ichigo/alexandria/ADAM/He3/pinokio/psp/CLAUDE.md`

**What it covers**: PSP - theming and UI customization

**When to read it**:
- Creating custom themes
- Customizing home page layout
- Styling app pages with CSS
- Theming terminal appearance
- Making accessible themes

**Key sections**:
- Three-layer theming system (Home, Apps, Terminal)
- EJS templating for home page
- CSS overrides for app pages
- xterm.js color configuration
- Best practices (accessibility, performance)
- Integration with Gepeto-generated apps

**You'll find**: "PSP lets you customize every visual aspect. EJS for home page, CSS for apps, config.json for colors."

---

## The Complete Picture: Flying LLM Machine

### Architecture Document

**Read**: `/home/ichigo/alexandria/ADAM/He3/FLYING_LLM_ARCHITECTURE.md`

This shows how all four pieces work together:

```
User works in IDE
    ↓ (needs help)
Opens Pinokio (launches LLM apps)
    ↓ (selects Code Review LLM)
He3 opens floating window (displays conversation)
    ↓ (slides opacity to 50%)
Conversation UI gets Pinokio's styling (PSP theme)
    ↓ (suggests improvement)
Backend processes with Claude API (Pinokiod)
    ↓ (streams response)
User sees assistance without blocking their work
    ↓ (refocus on code)
SHIFT away from floating window
    ↓
Back to 30% opacity, continuing work
```

### Key Concepts

1. **Non-blocking**: He3 floating windows stay transparent
2. **Flexible**: Opacity slider (0-100%) gives user control
3. **Instant**: Gepeto generates LLM apps in 30 seconds
4. **Branded**: PSP theming makes everything look cohesive
5. **Powerful**: Multiple LLMs can run simultaneously
6. **Persistent**: Conversation history stored between sessions

---

## How to Use This Documentation

### Scenario 1: "I want to understand the whole system"

1. Read: `INTEGRATED_GUIDE.md` (this file) - 10 minutes
2. Read: `FLYING_LLM_ARCHITECTURE.md` - 30 minutes
3. Skim: `He3/CLAUDE.md` - 10 minutes
4. Browse: Architecture diagrams in pinokio/CLAUDE.md

**Time**: ~1 hour. You'll understand the complete vision.

---

### Scenario 2: "I want to develop Pinokio features"

1. Read: `pinokio/CLAUDE.md` - 45 minutes
   - Focus on: Quick Start, npm Scripts Reference, IPC Communication
2. Run: `npm install && npm start` - 5 minutes
3. Experiment: Change code, restart, see changes
4. Reference: Use Troubleshooting Guide as needed

**Time**: ~2-3 hours to be productive.

---

### Scenario 3: "I want to create custom LLM assistants"

1. Read: `pinokio/gepeto/CLAUDE.md` - 20 minutes
2. Read: `pinokio/psp/CLAUDE.md` - 20 minutes
3. Use Pinokio UI: Open Gepeto, create an LLM app - 10 minutes
4. Customize: Edit theme with PSP - 15 minutes
5. Launch: Open in He3, adjust opacity - 2 minutes

**Time**: ~1 hour per custom LLM assistant.

---

### Scenario 4: "I want to fork/modify the system"

1. Read: `He3/CLAUDE.md` - 20 minutes
2. Read: `FLYING_LLM_ARCHITECTURE.md` - 30 minutes
3. Read: Each sub-component CLAUDE.md as needed
4. Modify: Start with PSP (easiest), then Gepeto, then Pinokio
5. Reference: CLAUDE.md files for implementation details

**Time**: Varies. PSP theme: 1-2 hours. Gepeto template: 4-6 hours. Pinokio feature: 1-2 days.

---

## Quick Start Paths

### Path 1: Use Flying LLM (Non-Developer)

```bash
# 1. Install He3 or use web version
# 2. Open Pinokio
# 3. Find Gepeto
# 4. Create custom LLM assistant
# 5. Launch it
# 6. Use it!
```

**No coding required.** Just use the UI.

---

### Path 2: Develop Pinokio/Gepeto/PSP Features

```bash
# 1. Clone/navigate to repo
cd /home/ichigo/alexandria/ADAM/He3/pinokio

# 2. Install dependencies
npm install

# 3. Understand the system
# Read: pinokio/CLAUDE.md (npm Scripts Reference section)
# Read: pinokio/gepeto/CLAUDE.md (how apps are generated)
# Read: pinokio/psp/CLAUDE.md (how themes work)

# 4. Make changes
# Edit: full.js (Pinokio features)
# Or: gepeto/index.html (generator UI)
# Or: psp/web/views/index.ejs (theme)

# 5. Test
npm start

# 6. Build & deploy
npm run pack
```

---

### Path 3: Extend He3 (Swift/macOS)

```bash
# 1. Open Xcode project
open He3/He3.xcodeproj

# 2. Read: He3/CLAUDE.md (Swift architecture)

# 3. Modify: Swift code (WebViewController, Panel, etc.)

# 4. Build & test
# Cmd+R to run, Cmd+U to test

# 5. Deploy via App Store or DMG
```

---

## File Organization Reference

```
/home/ichigo/alexandria/ADAM/He3/
│
├── CLAUDE.md
│   📋 Start here: Project overview + architecture
│   🎯 When: Getting oriented, quick reference
│
├── INTEGRATED_GUIDE.md (← You are here)
│   📋 Navigation between all documents
│   🎯 When: Need to find something specific
│
├── FLYING_LLM_ARCHITECTURE.md
│   📋 Complete system design
│   🎯 When: Understanding how components fit
│
├── README.md
│   📋 He3 project (macOS app) overview
│   🎯 When: Learning about He3 floating windows
│
├── He3/ (macOS app source)
│   └── [Swift files]
│
└── pinokio/ (Electron launcher)
    ├── CLAUDE.md
    │   📋 Pinokio development guide (LONGEST)
    │   🎯 When: Developing Pinokio features
    │
    ├── gepeto/
    │   ├── CLAUDE.md
    │   │   📋 LLM app factory guide
    │   │   🎯 When: Creating/understanding app generation
    │   └── [HTML/JS files]
    │
    ├── psp/
    │   ├── CLAUDE.md
    │   │   📋 Theming framework guide
    │   │   🎯 When: Customizing appearance
    │   └── web/ (theme files)
    │
    └── [other Pinokio files]
```

---

## The Vision (In Practice)

### What It Looks Like

You're coding:
```
┌─ Visual Studio Code ────────────────────────────┐
│                                                 │
│  function calculateTotal(items) {               │
│    return items.reduce((sum, item) =>  ◀────┐  │
│      sum + item.price * item.quantity,  │ 30% │
│    0)                                    │    │
│  }                                       │    │
│                                          │    │
│                   ┌──────────────────────┘    │
│                   │                           │
│                   v                           │
│   ┌─ Flying Code Review LLM (30% opacity) ─┐  │
│   │ Claude: You should add error handling  │  │
│   │ for negative prices. Try:              │  │
│   │                                        │  │
│   │ ```javascript                          │  │
│   │ if (item.price < 0) throw new Error() │  │
│   │ ```                                    │  │
│   │                                        │  │
│   │ [Send] [Copy] [Regenerate] [Help]    │  │
│   │ Opacity: [───●────────────] 30%       │  │
│   └────────────────────────────────────────┘  │
│                                                 │
└─────────────────────────────────────────────────┘
```

You SHIFT+hover over the LLM window to read it, then SHIFT away to refocus on code.

### What Happens Behind the Scenes

```
1. You type code (in IDE)
2. You see suggestion in floating LLM window
3. LLM window sent your code snippet to Pinokio (via IPC)
4. Pinokio forwarded it to Pinokiod (:8000/api/chat)
5. Pinokiod called Claude API
6. Claude streamed tokens back
7. Tokens streamed to LLM window via IPC
8. Window displays them in real-time
9. You see the help WITHOUT your IDE being blocked

All of this: 2 seconds. You never stop working.
```

---

## Troubleshooting: Where to Find Help

### Q: "The system won't start"

**Check**:
1. pinokio/CLAUDE.md → "Troubleshooting Guide" section
2. pinokio/CLAUDE.md → "Common Issues & Solutions" table
3. First-Time Setup Walkthrough

---

### Q: "I want to customize the LLM app I created"

**Check**:
1. pinokio/gepeto/CLAUDE.md → "Common Development Tasks"
2. pinokio/psp/CLAUDE.md → "Create Custom Home Page"

---

### Q: "How do I understand the architecture?"

**Check**:
1. FLYING_LLM_ARCHITECTURE.md (start here!)
2. CLAUDE.md → Architecture sections
3. Data flow diagrams in both documents

---

### Q: "I want to debug IPC messages"

**Check**:
1. pinokio/CLAUDE.md → "IPC Communication" section
2. pinokio/CLAUDE.md → "Enhanced Testing & Debugging" section
3. DevTools F12 console examples

---

### Q: "What is monkeypatch and why is it important?"

**Check**:
1. pinokio/CLAUDE.md → "npm Scripts Reference" → "Why Monkeypatch?"
2. pinokio/CLAUDE.md → Troubleshooting → "monkeypatch fails"

**Short answer**: Patches native module compatibility with Electron. Critical before building.

---

## Next Steps

### If You're A User

1. Install He3 or open web Pinokio
2. Explore Gepeto to generate custom LLMs
3. Launch in He3 floating windows
4. Adjust opacity, organize windows
5. Work with AI assistance never blocking your view

### If You're A Developer

1. Read: pinokio/CLAUDE.md (focus on npm Scripts Reference)
2. Run: `npm install && npm start`
3. Modify: Change something, see it work
4. Reference: pinokio/CLAUDE.md when stuck
5. Contribute: Submit improvements

### If You're An Architect

1. Read: FLYING_LLM_ARCHITECTURE.md (complete picture)
2. Read: Each CLAUDE.md in order (component details)
3. Plan: Extensions or modifications
4. Design: New features or integrations
5. Lead: Implementation roadmap

---

## Document Versions & Updates

| Document | Last Updated | Status | Size |
|----------|-------------|--------|------|
| INTEGRATED_GUIDE.md | Feb 2026 | Complete | This file |
| FLYING_LLM_ARCHITECTURE.md | Feb 2026 | Complete | 1,000+ lines |
| He3/CLAUDE.md | Feb 2026 | Complete | 600+ lines |
| pinokio/CLAUDE.md | Feb 2026 | Complete | 1,900+ lines |
| pinokio/gepeto/CLAUDE.md | Feb 2026 | New | 400+ lines |
| pinokio/psp/CLAUDE.md | Feb 2026 | New | 500+ lines |
| README.md | Original | Reference | 100 lines |

---

## Getting Help

### Resources

- **Pinokio Official**: https://pinokio.computer
- **He3 GitHub**: https://github.com/slashlos/He3
- **Alexandria Docs**: `/home/ichigo/alexandria/CLAUDE.md`
- **This Guide**: `/home/ichigo/alexandria/ADAM/He3/INTEGRATED_GUIDE.md`

### Debugging Tips

1. **Read the CLAUDE.md file for the component you're working on**
   - Each has a Troubleshooting section

2. **Check error messages against the Troubleshooting Guide**
   - pinokio/CLAUDE.md has 30+ specific problems

3. **Look at DevTools output**
   - F12 console shows what's happening
   - Check browser-console-*.log file

4. **Verify prerequisites**
   - Node.js v20+, npm 8+, git
   - Xcode 12+ for He3 work

---

## Summary: Your Learning Path

```
Goal: Understand Flying LLM Machine
├─ Read: INTEGRATED_GUIDE.md (5 min)
├─ Read: FLYING_LLM_ARCHITECTURE.md (30 min)
└─ Done! You understand the system

Goal: Use Flying LLM Machine
├─ Install Pinokio/He3
├─ Open Gepeto
├─ Create LLM app (10 min)
├─ Launch in He3 (1 min)
└─ Done! Using it

Goal: Develop Pinokio features
├─ Read: pinokio/CLAUDE.md (45 min)
├─ Run: npm install && npm start (5 min)
├─ Code: Make changes
├─ Reference: CLAUDE.md as needed
└─ Done! Contributing

Goal: Master the entire system
├─ Read: All CLAUDE.md files (2-3 hours)
├─ Read: FLYING_LLM_ARCHITECTURE.md (1 hour)
├─ Hands-on: Build something
├─ Reference: Docs whenever needed
└─ Done! Architect-level understanding
```

---

**Welcome to the Flying LLM Machine.**

**Where AI helps you work, not works for you.**

---

Last Updated: February 2026
Created By: Claude Code + Development Team
License: Alexandria Ecosystem (Open Source)
