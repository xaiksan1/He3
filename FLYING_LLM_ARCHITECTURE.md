# Flying LLM Machine Architecture

**A System for Intelligent Assistance That Never Gets in Your Way**

This document describes the integrated architecture that combines He3, Pinokio, PSP, and Gepeto to create a "Flying LLM Machine" - an ecosystem of floating AI assistants that provide context-aware intelligence while maintaining complete visibility of your work.

## Vision

Imagine having multiple specialized AI assistants that:
- Float above your browser and applications in transparent/opaque windows
- Can be summoned instantly or left permanent
- Provide real-time assistance without blocking your view
- Scale from fully transparent (barely visible) to fully opaque (commanding attention)
- Are deployed on-demand or persist across sessions
- Can be themed to match your preferences
- Work across all your applications

This is the **Flying LLM Machine**.

## System Architecture

### Layer 1: Launcher & Deployment (Pinokio)

**Purpose**: Manage LLM instance lifecycle and discovery

```
Pinokio (Electron Desktop App)
├── App Registry
│   └── Discover all installed LLM apps
├── Launcher Interface
│   └── Start/stop LLM instances
├── Script Execution
│   └── Run LLM initialization scripts
└── IPC Bridge
    └── Communicate with floating windows
```

**Role in Flying LLM**:
- Serves as the **control center** for all LLM instances
- Manages which LLMs are running
- Handles lifecycle (install → start → stop → uninstall)
- Provides API for spawning windows

**Example**: User opens Pinokio, sees "Claude Assist", "Code Review", "Writing Helper" as available apps. Clicks to launch any of them.

---

### Layer 2: Launcher Generation (Gepeto)

**Purpose**: Rapidly generate LLM app definitions without boilerplate

```
Gepeto (Pinokio App Factory)
├── Template Engine
│   ├── Claude-based LLM template
│   ├── Multi-turn conversation template
│   ├── Specialized function templates (code, writing, analysis)
│   └── Custom domain-specific templates
├── Configuration Builder
│   ├── Model selection (gpt-4, claude-opus, etc.)
│   ├── System prompt customization
│   ├── Behavior parameters
│   └── Context settings
└── Code Generator
    └── Generates ready-to-run pinokio.js + backend scripts
```

**Role in Flying LLM**:
- **Factory for LLM apps**: Create new LLM instances without coding
- **Template library**: Pre-built for common use cases
- **One-click deployment**: Generated apps are instantly launchable

**Example Workflow**:
```
1. Open Gepeto → "Create LLM App"
2. Choose template: "Code Assistant"
3. Configure: Model=Claude, Temperature=0.7
4. Generate → App appears in Pinokio
5. Click launch → Floating window opens
```

---

### Layer 3: Theming & Branding (PSP)

**Purpose**: Customize appearance of all LLM instances

```
PSP (Pinokio System Programming)
├── Home Page Customization (EJS)
│   ├── Layout for LLM discovery
│   ├── Visual categorization (Code, Writing, Analysis)
│   └── Running status indicators
├── App Page Styling (CSS)
│   ├── Conversation interface themes
│   ├── Message bubble styling
│   ├── Input area customization
│   └── Status indicators
├── Terminal Theming
│   └── LLM streaming output colors
└── Title Bar Customization
    └── Window header branding
```

**Role in Flying LLM**:
- **Visual consistency**: All LLM windows match design language
- **Accessibility**: Dark/light modes, high contrast options
- **Branding**: Custom themes for different organizations
- **Transparency control**: Visual hints for window opacity level

**Example**:
```
Default theme: Dark mode, cyan accents
Code Assistant theme: Blue header, monospace fonts
Writing Helper theme: Warm tones, serif fonts
```

---

### Layer 4: Floating Windows (He3)

**Purpose**: Display LLM windows as non-blocking floating panels

```
He3 (Floating Window Manager)
├── Multi-Window Support
│   ├── Create floating window per LLM
│   ├── Window positioning (auto or manual)
│   └── Persistent window state
├── Non-Activating Panels
│   ├── Click-through when translucent
│   ├── SHIFT+hover to interact
│   ├── CMD+drag to move
│   └── Prevent accidental activation
├── Transparency Control
│   ├── Dimmer slider (0-100% opacity)
│   ├── Real-time adjustment
│   ├── Per-window settings
│   └── Persistent preferences
└── Integration with Pinokio
    └── Receive window commands via IPC
```

**Role in Flying LLM**:
- **Non-blocking assistance**: Help that doesn't hide your work
- **Always available**: LLMs visible at all times (even if you're working on something else)
- **Seamless experience**: Can click behind floating window to your application
- **Visual hierarchy**: Transparency makes it clear what's background vs. assistance

**Example Interaction**:
```
1. User working in IDE (100% visible)
2. Code Review LLM window floats at 30% opacity (barely visible)
3. User codes, occasional glances at LLM suggestions
4. When ready to focus on suggestions: SHIFT+hover over LLM window
5. Window becomes opaque (100% opacity) and interactive
6. User reviews feedback, SHIFT away to return to IDE
```

---

### Layer 5: Backend Services (Pinokiod + LLM APIs)

**Purpose**: Execute LLM requests and stream responses

```
Pinokiod (Backend Server)
├── API Endpoints
│   ├── /api/llm/chat - Submit prompts
│   ├── /api/llm/stream - Stream responses
│   ├── /api/status - Check LLM health
│   └── /api/config - LLM settings
├── LLM Integration
│   ├── Anthropic Claude API
│   ├── OpenAI API
│   ├── Local LLM support (llama.cpp)
│   └── Custom backends
├── Request Management
│   ├── Queue long-running requests
│   ├── Timeout handling
│   ├── Error recovery
│   └── Token counting
└── Context Management
    ├── Conversation history
    ├── Context window optimization
    └── Memory persistence
```

**Role in Flying LLM**:
- **Execution engine**: Handles all LLM API calls
- **Streaming**: Real-time token-by-token responses
- **Resilience**: Handles API errors, retries, timeouts
- **Optimization**: Manages context windows, reduces token waste

---

## Data Flow Architecture

### Complete Request-Response Cycle

```
┌─────────────────────────────────────────────────────────────────┐
│                    USER INTERACTION LAYER                        │
│                      (He3 Floating Window)                       │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  Transparent/Opaque Window (adjustable 0-100%)          │    │
│  │  ┌──────────────────────────────────────────────────┐   │    │
│  │  │  LLM Conversation Interface                      │   │    │
│  │  │  ┌────────────────────────────────────────────┐  │   │    │
│  │  │  │ Assistant: Here's my analysis...          │  │   │    │
│  │  │  │ [streaming tokens...]                     │  │   │    │
│  │  │  ├────────────────────────────────────────────┤  │   │    │
│  │  │  │ User input: [text field]                  │  │   │    │
│  │  │  │ [Send Button] [Copy] [Regenerate]        │  │   │    │
│  │  │  └────────────────────────────────────────────┘  │   │    │
│  │  └──────────────────────────────────────────────────┘   │    │
│  │                                                          │    │
│  │  Opacity Control: [0%]═══●═══[100%]                   │    │
│  │  ✓ Click behind to access background app             │    │
│  │  ✓ SHIFT+hover to interact with LLM                  │    │
│  └─────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
                              │
                    IPC (Inter-Process)
                              │
┌─────────────────────────────────────────────────────────────────┐
│                  ORCHESTRATION LAYER                             │
│                    (Pinokio Main Process)                        │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ IPC Message Router                                      │    │
│  │ ┌ User submits prompt → Route to Pinokiod API         │    │
│  │ ┌ Streaming response → Forward tokens to window        │    │
│  │ ┌ Opacity change → Update He3 window                   │    │
│  │ ┌ LLM selection → Switch active backend                │    │
│  └─────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
                              │
                     HTTP REST API
                              │
┌─────────────────────────────────────────────────────────────────┐
│                   BACKEND LAYER                                  │
│                 (Pinokiod Server on :8000)                      │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  LLM Integration Module                                 │    │
│  │  ┌──────────────────────────────────────────────────┐   │    │
│  │  │ Request Handler                                 │   │    │
│  │  │ ├─ Parse user input                            │   │    │
│  │  │ ├─ Build system prompt                         │   │    │
│  │  │ ├─ Manage conversation history                 │   │    │
│  │  │ └─ Check token limits                          │   │    │
│  │  └──────────────────────────────────────────────────┘   │    │
│  │  ┌──────────────────────────────────────────────────┐   │    │
│  │  │ Streaming Response Handler                      │   │    │
│  │  │ ├─ Receive tokens from LLM API                 │   │    │
│  │  │ ├─ Stream to client via SSE or WebSocket       │   │    │
│  │  │ ├─ Track token count                           │   │    │
│  │  │ └─ Handle completion/errors                    │   │    │
│  │  └──────────────────────────────────────────────────┘   │    │
│  │  ┌──────────────────────────────────────────────────┐   │    │
│  │  │ Memory & Context Management                     │   │    │
│  │  │ ├─ Store conversation history                  │   │    │
│  │  │ ├─ Summarize old context                       │   │    │
│  │  │ ├─ Build sliding window of context             │   │    │
│  │  │ └─ Persist to ~/pinokio/api/{llm-name}/        │   │    │
│  │  └──────────────────────────────────────────────────┘   │    │
│  └─────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
                              │
                       External APIs
                              │
┌─────────────────────────────────────────────────────────────────┐
│              LLM SERVICE PROVIDERS                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐           │
│  │ Anthropic    │  │ OpenAI       │  │ Local llama  │           │
│  │ Claude API   │  │ GPT API      │  │ .cpp         │           │
│  └──────────────┘  └──────────────┘  └──────────────┘           │
└─────────────────────────────────────────────────────────────────┘
```

### Request Sequence Diagram

```
User              He3 Window          Pinokio Main        Pinokiod           LLM API
│                      │                    │                 │                 │
├─ Types prompt ─────→ │                    │                 │                 │
│                      │                    │                 │                 │
│                      ├─ Send prompt IPC ─→ │                 │                 │
│                      │                    │                 │                 │
│                      │                    ├─ POST /chat ────→ │                 │
│                      │                    │                 │                 │
│                      │                    │                 ├─ Call API ──────→ │
│                      │                    │                 │                 │
│ ◄─ Stream updates ◄─ │ ◄─ Stream IPC ◄─ │ ◄─ SSE stream ◄─ │ ◄─ Stream ◄──── │
│  (tokens appear)     │                    │                 │                 │
│                      │                    │                 │                 │
│ ◄─ Complete ◄─────── │ ◄─ Done IPC ◄──── │ ◄─ Complete ◄─── │ ◄─ Done ◄────── │
│                      │                    │                 │                 │
```

---

## Component Integration Map

```
He3 (Frontend/Window Management)
├─ Floating Window Display
├─ Conversation UI (web page)
├─ Opacity/Transparency Control
└─ IPC Communication with Pinokio

    ↕ IPC Messages (event-based)

Pinokio (Desktop App & Orchestration)
├─ Window Management (He3 integration)
├─ App Registry (which LLMs installed)
├─ Launcher Interface
├─ IPC Router (bridge between UI and backend)
└─ HTTP Client (calls Pinokiod)

    ↕ HTTP Requests (:8000)

Pinokiod (Backend Server)
├─ LLM API Integration (Claude, GPT, etc.)
├─ Streaming Response Handler
├─ Context/History Management
├─ Request Queueing & Rate Limiting
└─ Conversation Persistence

    ↕ Generated by Gepeto

Gepeto (App Factory)
├─ LLM Template Engine
├─ Configuration Builder
├─ pinokio.js Generator
└─ Ready-to-run LLM apps

    ↕ Styled by PSP

PSP (Theming)
├─ Home Page Customization (EJS templates)
├─ App Page Styling (CSS)
├─ Terminal Theming
└─ Global Configuration (colors, fonts, etc.)
```

---

## Deployment Architecture

### Single User Setup (Developer)

```
Developer's Machine
├── He3 (macOS native app)
│   └── Can open Pinokio windows as floating panels
│
├── Pinokio (Electron desktop app running)
│   ├── App registry for 3-5 custom LLMs
│   ├── Control interface
│   └── Starts/stops Pinokiod server
│
└── Pinokiod (Node.js backend server on localhost:8000)
    ├── Handles LLM API calls (Claude, GPT, local)
    └── Manages conversation context
```

**Installation**: One-click install via Pinokio/He3

**Resource Usage**: ~200MB RAM for Pinokio + LLM processes

---

### Team Setup (Shared Infrastructure)

```
Central Server
├── Pinokiod (backend, handles 10+ concurrent LLM requests)
│   ├── Manages shared API keys
│   ├── Rate limiting per user
│   └── Conversation history storage
│
└── Gepeto Templates (shared library)
    └── Pre-configured LLM templates for team

Developer Machines (Multiple)
├── Pinokio (points to Central Server)
│   ├── Displays team's available LLMs
│   └── Authentication with central server
│
└── He3 (displays floating windows)
    └── Each developer can have 3-5 LLM windows open
```

**Scalability**: Central server can handle 50+ users, each with 3-5 floating LLM windows

---

### Multi-LLM Setup (Specialized Assistants)

```
Single User, Multiple LLM Instances

Pinokio (Control Center)
├── "Code Review" (Claude Opus, specialized prompts)
├── "Writing Helper" (Claude 3.5, creative)
├── "Data Analyst" (GPT-4, SQL/Python)
├── "Documentation" (Local llama2)
└── "Quick QA" (Claude Haiku, fast responses)

Each Running in He3 Floating Window
├── Window 1: Code Review (full opacity, bottom-right)
├── Window 2: Writing Helper (50% opacity, left side)
├── Window 3: Data Analyst (30% opacity, background)
├── Window 4: Documentation (hidden, on-demand)
└── Window 5: Quick QA (70% opacity, top-right)
```

**Use Case**: Complex development work where different aspects benefit from specialized AI assistance

---

## Key Features Enabled by Architecture

### 1. Non-Blocking Assistance

**Problem**: Traditional chat interfaces block your view
**Solution**: He3's floating windows + transparency

```
User's IDE (100% visible)
└─→ [Code Review LLM at 30% opacity - visible but not intrusive]
```

Shift + hover to focus, Shift away to refocus on work.

### 2. Multi-LLM Collaboration

**Problem**: Switching between multiple AI tools is tedious
**Solution**: Multiple floating windows, each with specialized purpose

```
Writing Task
├─ Writing Helper: "Your tone is too formal"
├─ Grammar Check: "Fix: 'data is' → 'data are'"
├─ Style Optimizer: "Try simpler words: 'utilize' → 'use'"
└─ You: Assimilate advice, write better
```

### 3. Persistent Intelligence

**Problem**: AI context is lost when you switch tasks
**Solution**: Conversation persistence in Pinokiod + He3 window persistence

```
Session 1: Work on feature → LLM learns context
Session 2: Resume work → LLM remembers feature details
Session 3: Month later → LLM can reference patterns from Session 1
```

### 4. On-Demand Intelligence

**Problem**: Sometimes you want no assistance, other times you need it urgently
**Solution**: Gepeto instant deployment + Pinokio one-click launch

```
"I need a code reviewer NOW"
→ Gepeto generates one (30 seconds)
→ Pinokio launches it (5 seconds)
→ He3 opens floating window (1 second)
→ LLM is analyzing your code (1 second)
Total: 37 seconds from "I need it" to "assistance ready"
```

### 5. Intelligent Opacity Control

**Problem**: Floating windows can become invisible or too prominent
**Solution**: He3's opacity slider + PSP theming makes intent clear

```
Opacity 0%   [████░░░░░░░░░░░░░░] 100%

 0% = Barely visible (background context)
30% = Subtle hints (glance occasionally)
70% = Prominent suggestions (pay attention)
100% = Focused assistance (actively use)
```

---

## Implementation Workflow

### For Users: Create Custom LLM Assistant (10 minutes)

```bash
# 1. Open Pinokio
# 2. Find Gepeto
# 3. Fill in:
#    - Name: "My Code Reviewer"
#    - Model: Claude Opus
#    - System Prompt: "You review code for bugs and suggest improvements"
#    - Temperature: 0.7
# 4. Click "Generate"
# 5. App appears in Pinokio
# 6. Click "Launch"
# 7. He3 opens floating window
# 8. Adjust opacity slider (He3 window)
# 9. Done! Your custom LLM is ready
```

### For Developers: Extend Architecture (1-2 days)

```bash
# Add support for new LLM provider
cd /home/ichigo/alexandria/ADAM/He3/pinokio

# 1. Create new template in Gepeto
# 2. Add backend support in Pinokiod config
# 3. Create PSP theme variant
# 4. Test with multiple floating windows
# 5. Deploy to team
```

---

## File Structure

```
/home/ichigo/alexandria/ADAM/He3/
├── He3/
│   ├── He3.xcodeproj/          # Floating window engine
│   ├── He3/WebViewController.swift  # Web content display
│   ├── He3/Panel.swift         # Non-blocking window impl
│   └── CLAUDE.md               # He3 development guide
│
├── pinokio/
│   ├── main.js                 # Pinokio entry point
│   ├── full.js                 # Desktop UI & IPC router
│   ├── preload.js              # Security sandbox
│   │
│   ├── gepeto/                 # LLM app factory
│   │   ├── index.html          # Generator UI
│   │   ├── start.js            # Generator backend
│   │   ├── pinokio.js          # Menu definition
│   │   └── CLAUDE.md           # Gepeto guide
│   │
│   ├── psp/                    # Theming framework
│   │   ├── web/views/          # Home page templates
│   │   ├── web/public/         # CSS, icons
│   │   ├── web/config.json     # Colors, fonts
│   │   └── CLAUDE.md           # PSP guide
│   │
│   ├── alexandria/             # AI consciousness theme
│   │   └── web/                # Alexandria-specific styling
│   │
│   └── CLAUDE.md               # Pinokio development guide
│
├── FLYING_LLM_ARCHITECTURE.md  # This file
└── CLAUDE.md                   # He3 project guide
```

---

## Development Priorities (MVP → Production)

### Phase 1: MVP (Weeks 1-2)

- [ ] Single LLM instance via Gepeto (Claude)
- [ ] Basic floating window in He3
- [ ] Opacity slider in He3
- [ ] Simple conversation persistence
- [ ] Dark theme via PSP

### Phase 2: Enhancement (Weeks 3-4)

- [ ] Multiple LLM instances
- [ ] Context window optimization
- [ ] Conversation history UI
- [ ] Model selection dropdown
- [ ] Temperature control

### Phase 3: Production (Weeks 5-8)

- [ ] Multi-provider LLM support (OpenAI, local)
- [ ] Team collaboration features
- [ ] Advanced theming templates
- [ ] Performance optimization
- [ ] Error recovery & resilience

### Phase 4: Advanced (Future)

- [ ] Real-time collaboration (multiple users, shared LLM context)
- [ ] Tool use & function calling (LLMs can trigger Pinokio apps)
- [ ] Visual context (screenshots of your work → LLM input)
- [ ] Memory persistence (long-term learning from your interactions)
- [ ] Custom domains (specialized LLM models for different tasks)

---

## Troubleshooting & Support

### Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| LLM window appears but won't respond | Pinokiod not running | Check Pinokio console, restart backend |
| Window becomes stuck at 100% opacity | SHIFT+hover interaction bug | Click elsewhere then try again |
| LLM API errors | Invalid API key | Check `~/.pinokio/config.json` |
| Memory leaks with multiple windows | Context growing unbounded | Implement conversation summarization |
| Slow responses | Context window too large | Reduce history or summarize old messages |

---

## References & Architecture Guides

- **He3 Development**: `/home/ichigo/alexandria/ADAM/He3/CLAUDE.md`
- **Pinokio Development**: `/home/ichigo/alexandria/ADAM/He3/pinokio/CLAUDE.md`
- **Gepeto Development**: `/home/ichigo/alexandria/ADAM/He3/pinokio/gepeto/CLAUDE.md`
- **PSP Development**: `/home/ichigo/alexandria/ADAM/He3/pinokio/psp/CLAUDE.md`
- **Alexandria Ecosystem**: `/home/ichigo/alexandria/CLAUDE.md`

---

## Vision Statement

> **Flying LLM Machine**: A system where artificial intelligence becomes a non-intrusive copilot, always ready to help, never in the way. Like a helpful colleague floating at the edge of your vision, available when needed, invisible when not. The ultimate expression of human-AI collaboration in the workspace.

**The machine that you control, not the other way around.**

---

**Last Updated**: February 2026
**Status**: Architecture Defined, MVP Phase Upcoming
**Maintainers**: Alexandria Development Team
**License**: Open Source (Alexandria Ecosystem)
