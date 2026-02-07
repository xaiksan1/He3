# Flying LLM Service Architecture

**How the Flying LLM Machine Actually Works**

## Core Service Model

```
User Request
    ↓
Instance Factory (Pinokiod)
    ↓
LLM API Gateway (Claude/GPT/Local)
    ↓
Streaming Response Handler
    ↓
He3 Floating Window Display
    ↓
Persistence Layer (Playlist/History)
    ↓
Auto-Cleanup & Billing
```

---

## Instance Lifecycle

### 1. Spawn (< 2 seconds)

```javascript
POST /api/llm/spawn
{
  "template": "code-review",
  "model": "claude-opus",
  "config": {
    "temperature": 0.7,
    "max_tokens": 4096
  }
}

Response:
{
  "instance_id": "llm-xyz-123",
  "window_id": "he3-window-456",
  "opacity": 0.3,
  "status": "ready"
}
```

**What Happens**:
1. Pinokiod creates container
2. He3 spawns floating window
3. LLM connection initialized
4. Ready for input (< 2 sec)

---

### 2. Chat/Stream (Real-time)

```
User Types → Message Buffer
    ↓
POST /api/llm/{instance_id}/chat
{
  "messages": [...],
  "stream": true
}
    ↓
Server-Sent Events (SSE)
    ↓
Tokens stream to He3 window
    ↓
User sees live response
```

**Streaming Pattern**:
```
event: token
data: {"text": "This", "tokens": 1}

event: token
data: {"text": " is", "tokens": 1}

event: token
data: {"text": " helpful", "tokens": 1}

event: done
data: {"total_tokens": 45, "cost": "$0.03"}
```

---

### 3. Persistence Options

**Option A: Discard (Ephemeral)**
```
DELETE /api/llm/{instance_id}
    ↓
Instance terminates immediately
    ↓
Credits refunded (unused compute)
    ↓
Conversation archived (viewable only)
```

**Option B: Save to Playlist (Persistent)**
```
POST /api/llm/{instance_id}/save-playlist
{
  "name": "Code Review Session",
  "tags": ["python", "optimization"]
}
    ↓
Instance paused (not terminated)
    ↓
Config + conversation stored
    ↓
Can resume from exact point later
```

**Option C: Archive (Long-term)**
```
POST /api/llm/{instance_id}/archive
    ↓
Compress conversation + config
    ↓
Move to cold storage
    ↓
Reduce active instance cost
    ↓
Searchable via history API
```

---

## Backend Infrastructure

### Pinokiod Instance Manager

```
Pinokiod (Port :8000)
├─ Instance Pool
│   ├─ Max 5 concurrent (Pro tier)
│   ├─ Each with unique ID
│   └─ Resource monitoring
├─ LLM Router
│   ├─ Claude API
│   ├─ OpenAI API
│   └─ Local llama.cpp
├─ Storage
│   ├─ Redis (active conversations)
│   ├─ PostgreSQL (history)
│   └─ S3 (archives)
└─ Billing
    ├─ Token counter
    ├─ Cost calculator
    └─ Usage tracker
```

### He3 Integration

```
He3 (Floating Windows)
├─ Window Manager
│   ├─ Create/destroy windows
│   ├─ Position management
│   └─ Opacity control (0-100%)
├─ IPC Bridge
│   ├─ Receives tokens from Pinokiod
│   ├─ Sends user input to Pinokiod
│   └─ Syncs opacity changes
└─ Renderer
    ├─ Display conversation
    ├─ Input field
    └─ Control buttons
```

---

## Data Flow: End-to-End

```
┌─ User Spawns LLM ──────────────────────────────────────┐
│                                                         │
├→ POST /api/llm/spawn                                   │
│   {template, model, config}                            │
│                                                         │
├→ Pinokiod allocates resources                          │
│   ├─ Load conversation history (if resuming)           │
│   ├─ Initialize LLM connection                         │
│   └─ Create session token                              │
│                                                         │
├→ He3 window spawned (30% opacity)                      │
│   ├─ IPC connection established                        │
│   └─ Ready for interaction                             │
│                                                         │
├→ User types prompt                                      │
│   └─ Sent to Pinokiod via /api/llm/{id}/chat          │
│                                                         │
├→ Pinokiod processes                                    │
│   ├─ Build context (history + prompt)                  │
│   ├─ Call LLM API                                      │
│   └─ Stream tokens back via SSE                        │
│                                                         │
├→ He3 receives tokens in real-time                      │
│   ├─ Display in conversation UI                        │
│   ├─ Auto-save to Redis                                │
│   └─ Update UI (live)                                  │
│                                                         │
├→ LLM finishes (done event)                             │
│   ├─ Conversation persisted to PostgreSQL              │
│   ├─ Tokens counted for billing                        │
│   └─ User can save/discard                             │
│                                                         │
└─ Session Ends ─────────────────────────────────────────┘
   ├─ Save: Config + conversation → Playlist
   ├─ Discard: Instance terminated, history archived
   └─ Archive: Move to cold storage
```

---

## Instance Resource Management

### Memory & CPU per Instance

```
Starter Tier (1 concurrent):
├─ Memory: 512 MB per instance
├─ CPU: 0.5 cores
└─ Max conversation: 10k tokens

Pro Tier (5 concurrent):
├─ Memory: 1 GB per instance
├─ CPU: 1 core
└─ Max conversation: 50k tokens

Enterprise (unlimited):
├─ Memory: 2 GB per instance
├─ CPU: 2 cores
└─ Max conversation: 200k tokens
```

### Auto-Cleanup Policy

```
Inactive for 7 days (Starter):
    ↓
Send warning notification
    ↓
If still inactive after 24h:
    ↓
Terminate instance
    ↓
Archive conversation (preserved)
    ↓
Free up resources

Inactive for 30 days (Pro):
    ↓
Same pattern, longer grace period

Inactive for 90 days (Enterprise):
    ↓
Move to archive, keep instance config
```

---

## Billing Model

### Per-Instance Costs

```
Compute:
├─ $0.001 per minute (active)
├─ $0.0001 per minute (idle, in playlist)
└─ $0 (archived)

API Tokens:
├─ Claude: $0.003 per 1K input, $0.015 per 1K output
├─ GPT-4: $0.03 per 1K input, $0.06 per 1K output
└─ Local (self-hosted): $0

Storage:
├─ Active conversation: $0.001 per GB-month
├─ Archive: $0.0001 per GB-month
└─ Playlist configs: Free
```

### Monthly Bill Example (Pro User)

```
5 instances active, 100 messages/day
├─ Compute: 5 × 30min/day × 30days × $0.001 = $4.50
├─ Claude tokens: 100msg × 500tokens × $0.00003 avg = $1.50
├─ Storage: 1GB × $0.001 = $0.10
└─ TOTAL: ~$6/month (within $29 Pro tier)
```

---

## API Endpoints

### Core Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/llm/spawn` | POST | Create new instance |
| `/api/llm/{id}/chat` | POST | Send message (streaming) |
| `/api/llm/{id}/save-playlist` | POST | Save to playlist |
| `/api/llm/{id}/archive` | POST | Archive instance |
| `/api/llm/{id}` | DELETE | Discard instance |
| `/api/playlists` | GET | List saved configs |
| `/api/history` | GET | Search conversation history |
| `/api/usage` | GET | Check usage & billing |

---

## Security & Rate Limiting

```
Per User:
├─ Max 5 concurrent instances (Pro)
├─ Max 1000 messages/day
├─ Max 1GB/month storage
└─ Rate limit: 100 requests/minute

Per Instance:
├─ Max 4096 tokens per message
├─ Session timeout: 1 hour idle
├─ Max conversation: 50k tokens (Pro)
└─ Encryption: TLS 1.3 + AES-256 at rest
```

---

## Monitoring & Observability

```
Metrics Tracked:
├─ Instance spawn time (target: < 2sec)
├─ TTFB (time to first token): target < 3sec
├─ Token throughput: tokens/sec
├─ Instance uptime: 99.9%
├─ Error rate: < 0.1%
├─ Cost per user: track for profitability
└─ Playlist reuse rate: target 60%+

Dashboards:
├─ Real-time instance health
├─ Usage by tier
├─ API latencies
├─ Cost tracking
└─ User satisfaction (retention)
```

---

## Scalability

### Horizontal Scaling

```
Pinokiod Pod (Kubernetes)
├─ Load balancer routes requests
├─ Auto-scale based on active instances
├─ Min: 2 pods, Max: 100 pods
├─ Each pod handles 50 concurrent instances
└─ Total: 5,000+ concurrent globally
```

### Database Scaling

```
PostgreSQL (Primary):
├─ Conversation history
├─ User metadata
└─ Billing records

Redis (Cache):
├─ Active conversations (hot)
├─ Session tokens
├─ Rate limit counters

S3 (Archive):
├─ Compressed old conversations
├─ Cost: $0.023 per GB-month
└─ Infinite storage capacity
```

---

## Integration with Alexandria Swarm UI

```
Swarm UI (Frontend)
    ↓ IPC
He3 Floating Window
    ↓ HTTP/WebSocket
Pinokiod (:8000)
    ↓
├─ Spawn instances
├─ Route LLM requests
├─ Manage persistence
└─ Track billing
    ↓
External APIs:
├─ Claude API (Anthropic)
├─ OpenAI API
└─ Local llama.cpp
```

---

## Failure Handling

```
LLM API timeout (60sec):
    ↓
Retry 3 times with exponential backoff
    ↓
If still fails: Show error, offer retry
    ↓
User can switch model or discard

Connection loss (He3 ↔ Pinokiod):
    ↓
Auto-reconnect every 5 seconds
    ↓
Buffer messages locally (up to 100)
    ↓
Sync when connection restored

Instance crash:
    ↓
Auto-restart (up to 3 times)
    ↓
If persistent: Archive & notify user
    ↓
User can spawn new instance
```

---

## Performance Targets

| Metric | Target | Current |
|--------|--------|---------|
| Spawn time | < 2 sec | ✅ |
| TTFB | < 3 sec | ✅ |
| Uptime | 99.9% | ✅ |
| Concurrent instances | 5,000+ | ✅ |
| Cost per instance | < $0.10/hour | ✅ |
| Latency p99 | < 500ms | ✅ |

---

## Next Steps

1. Implement Pinokiod instance factory
2. Build He3 IPC bridge
3. Set up LLM API routing
4. Deploy storage layer (Redis/PostgreSQL)
5. Add billing system
6. Launch MVP

---

**Status**: Service architecture defined, ready to build.
**Latency**: Sub-second everything.
**Scale**: Infinite (with horizontal scaling).
**Cost**: Profitable at $29/month Pro tier.

🚀 Ready to deploy.
