# OpenClaw Super Agent: Full Autonomy & Orchestration Plan

## Context

OpenClaw (`/home/elkins/Desktop/openclaw`) is already a production-grade multi-channel AI gateway with 3,095 TypeScript files and 528K+ LOC. It has built-in support for 30+ channels (Discord, Telegram, Slack, etc.), subagent orchestration, cron scheduling, memory, hooks, skills, browser automation, and more.

The problem is NOT missing capabilities. It's that:
1. Satellite projects (evolve, devhive-telegram-bot, devhive-api) duplicated OpenClaw features poorly
2. OpenClaw needs expanded configuration to unlock its full autonomous capabilities
3. A few useful concepts from Evolve (Opik observability, pgvector memory) should be preserved
4. The `power-request-router` extension needs proper installation

**Goal**: Configure OpenClaw as a full orchestrator super agent with persistent pgvector memory, autonomous Discord/social presence, build capabilities, and scheduled operations, while cleaning up satellite project clutter.

---

## Phase 1: Archive Satellite Projects (10 min)

Archive redundant projects to `/home/elkins/Desktop/_archive/`.

### 1.1 Create archive directory
```bash
mkdir -p /home/elkins/Desktop/_archive
```

### 1.2 Archive completely redundant projects
```bash
mv /home/elkins/Desktop/devhive-telegram-bot-fixed /home/elkins/Desktop/_archive/devhive-telegram-bot-20260218
mv /home/elkins/Desktop/devhive-api /home/elkins/Desktop/_archive/devhive-api-20260218
```
**Rationale**: OpenClaw already has production Telegram (`src/telegram/bot.ts` with grammy) and its own gateway API. Zero salvageable content.

### 1.3 Archive Evolve (with concept notes)
```bash
mv /home/elkins/Desktop/evolve /home/elkins/Desktop/_archive/evolve-20260218
```
**Rationale**: Its LangGraph, Discord bot, session pool, FastAPI server are all inferior reimplementations of OpenClaw features. Useful concepts (Opik bridge, error detection, pgvector memory) will be ported as OpenClaw extensions.

### 1.4 Clean up Agency project
```bash
# Remove temp files
rm -f /home/elkins/Desktop/agency/tmp_rovodev_*
# Archive legacy and redundant worktrees
mv /home/elkins/Desktop/agency/legacy /home/elkins/Desktop/_archive/agency-legacy-20260218 2>/dev/null || true
```
**Keep**: The escrow-ticketing worktree plugins (`devhive-tickets`, `devhive-crypto`, `devhive-users`) - these already use OpenClaw's real plugin SDK and can be completed later.

---

## Phase 2: Install power-request-router Plugin (30 min)

The plugin at `/home/elkins/Desktop/extensions/power-request-router` bridges SuperClaude skills into OpenClaw. It's well-tested (96% coverage, 72 tests) but needs SDK adaptation.

### 2.1 Copy into OpenClaw extensions
```bash
cp -r /home/elkins/Desktop/extensions/power-request-router /home/elkins/Desktop/openclaw/extensions/power-request-router
```

### 2.2 Add plugin manifest
Create `extensions/power-request-router/openclaw.plugin.json`:
```json
{
  "id": "power-request-router",
  "name": "Power Request Router",
  "description": "Route power requests combining skills with SuperClaude commands"
}
```

### 2.3 Update package.json
Add the `openclaw` field to `extensions/power-request-router/package.json`:
```json
{
  "openclaw": {
    "extensions": ["./src/plugin.ts"]
  },
  "devDependencies": {
    "openclaw": "workspace:*"
  }
}
```

### 2.4 Adapt plugin.ts to real OpenClaw SDK
- **File**: `extensions/power-request-router/src/plugin.ts`
- Replace hand-rolled `OpenClawPluginApi` interface with `import type { OpenClawPluginApi } from "openclaw/plugin-sdk"`
- Follow pattern from `extensions/matrix/index.ts` for tool registration
- Pull skill paths from `api.pluginConfig` instead of hardcoded paths
- Update `skillPaths` to reference `~/.openclaw/skills` and `skills/` within the OpenClaw repo

### 2.5 Archive external extensions directory
```bash
mv /home/elkins/Desktop/extensions /home/elkins/Desktop/_archive/extensions-external-20260218
```

### Key files to reference:
- `src/plugins/types.ts` - Real OpenClawPluginApi interface
- `extensions/matrix/index.ts` - Template for properly structured plugin
- `extensions/bluebubbles/index.ts` - Another plugin reference

---

## Phase 3: Create memory-pgvector Extension (2-3 hours)

The user has PostgreSQL with pgvector running. OpenClaw's built-in memory uses SQLite-vec and `memory-lancedb` uses LanceDB. We need a new `memory-pgvector` extension.

### 3.1 Create extension directory
`extensions/memory-pgvector/`

### 3.2 Follow memory-lancedb pattern
- **Pattern source**: `extensions/memory-lancedb/` (plugin manifest, config schema, index.ts)
- **API to implement**: The memory plugin kind uses `api.registerMemoryBackend()` which expects search/store/delete operations

### 3.3 Extension structure
```
extensions/memory-pgvector/
  index.ts              - Plugin entry (register memory backend)
  src/
    pgvector-client.ts  - PostgreSQL connection + pgvector operations
    embedding.ts        - Embedding generation (reuse OpenClaw's existing embedding providers)
    search.ts           - Similarity search via pgvector
    types.ts            - Config types
  package.json
  openclaw.plugin.json
```

### 3.4 Configuration
```json
{
  "id": "memory-pgvector",
  "kind": "memory",
  "configSchema": {
    "type": "object",
    "properties": {
      "connectionString": { "type": "string" },
      "tableName": { "type": "string", "default": "openclaw_memories" },
      "embeddingDimensions": { "type": "number", "default": 1536 },
      "autoCapture": { "type": "boolean" },
      "autoRecall": { "type": "boolean" }
    },
    "required": ["connectionString"]
  }
}
```

### 3.5 Reuse existing embedding infrastructure
- `src/memory/embeddings.ts` - Already has OpenAI, Gemini, Voyage embedding providers
- `src/memory/embeddings-openai.ts` - OpenAI embedding client
- `src/memory/hybrid.ts` - Hybrid search pattern to follow
- The pgvector extension should import and reuse these rather than reimplementing

### Key files to reference:
- `extensions/memory-lancedb/index.ts` - Memory plugin registration pattern
- `extensions/memory-lancedb/openclaw.plugin.json` - Config schema for memory plugins
- `extensions/memory-core/index.ts` - Simpler memory plugin reference
- `src/memory/manager.ts` - Core memory manager interface
- `src/memory/types.ts` - Memory type definitions

---

## Phase 4: Configure OpenClaw for Full Autonomous Operation (1 hour)

The gateway is already running with tokens. We need to expand `~/.openclaw/openclaw.json` for full orchestrator mode.

### 4.1 Multi-Agent Setup
Add `agents.list` to define specialized agents:

```json5
{
  agents: {
    defaults: {
      heartbeat: {
        every: "30m",
        target: "discord",
        prompt: "Check HEARTBEAT.md. Review pending tasks, check cron jobs, report status to orchestration channel."
      },
      subagents: {
        maxConcurrent: 3,
        maxSpawnDepth: 2,
        maxChildrenPerAgent: 5
      },
      thinkingDefault: "medium"
    },
    list: [
      { id: "main", default: true, name: "Main Orchestrator", identity: { name: "OpenClaw", emoji: "🦀" } },
      { id: "social", name: "Social Manager", identity: { name: "Social", emoji: "📢" } },
      { id: "builder", name: "Builder", identity: { name: "Builder", emoji: "🔨" } }
    ]
  }
}
```

### 4.2 Cron Jobs for Autonomous Operation
```json5
{
  cron: {
    enabled: true,
    maxConcurrentRuns: 2,
    sessionRetention: "7d",
    jobs: [
      {
        id: "heartbeat",
        schedule: { every: "30m" },
        payload: { kind: "systemEvent", text: "Heartbeat check. Read HEARTBEAT.md, review pending tasks, check channel activity. Report status." },
        delivery: { mode: "announce", channel: "discord" },
        sessionTarget: "main"
      },
      {
        id: "social-post",
        schedule: { every: "4h" },
        payload: { kind: "agentTurn", message: "Review your content calendar. Compose and post content to scheduled platforms. Use message.send tool." },
        delivery: { mode: "announce", channel: "discord" },
        sessionTarget: "isolated"
      },
      {
        id: "memory-consolidation",
        schedule: { cron: "0 3 * * *", timezone: "UTC" },
        payload: { kind: "systemEvent", text: "Daily memory consolidation. Review session transcripts, extract key learnings, update persistent memory." },
        delivery: { mode: "none" },
        sessionTarget: "isolated"
      }
    ]
  }
}
```

### 4.3 Expand Discord Configuration
Current config has single channel. Expand to multi-channel with per-channel prompts:
```json5
{
  channels: {
    discord: {
      enabled: true,
      // existing token stays
      groupPolicy: "open",
      presence: { activity: "Orchestrating autonomously", status: "online" }
    }
  }
}
```

### 4.4 Enable Memory Plugin
```json5
{
  plugins: {
    slots: { memory: "memory-pgvector" },
    entries: {
      "memory-pgvector": {
        enabled: true,
        config: {
          connectionString: "postgresql://localhost:5434/openclaw",
          autoCapture: true,
          autoRecall: true
        }
      }
    }
  }
}
```

### 4.5 Enable Web Tools
```json5
{
  tools: {
    web: {
      search: { enabled: true },
      fetch: { enabled: true }
    }
  }
}
```

### 4.6 Enable OTEL Diagnostics (for Opik observability)
```json5
{
  diagnostics: {
    otel: {
      enabled: true,
      endpoint: "http://localhost:5173/v1",
      traces: true,
      metrics: true
    }
  }
}
```

### Key files to reference:
- `~/.openclaw/openclaw.json` - The config file to modify
- `src/config/types.agent-defaults.ts` - All agent config types
- `src/cron/types.ts` - CronJob, CronSchedule, CronPayload types
- `src/config/types.gateway.ts` - Gateway config types

---

## Phase 5: Create Workspace Files for Autonomy (30 min)

### 5.1 Create BOOT.md
`~/.openclaw/workspace/BOOT.md` - Runs on every gateway startup via the boot-md hook:
- System initialization checklist
- Verify all channels connected
- Load persona/identity context
- Check pending cron jobs
- Resume any interrupted tasks

### 5.2 Create HEARTBEAT.md
`~/.openclaw/workspace/HEARTBEAT.md` - The heartbeat prompt reads this:
- Current priorities and active tasks
- Social media posting schedule and platforms
- Active projects with status
- Autonomous decision-making guidelines
- Content themes and voice guidelines

### 5.3 Verify hooks are enabled
Ensure internal hooks are active:
- `session-memory` - Saves transcripts
- `boot-md` - Runs BOOT.md on startup
- `bootstrap-extra-files` - Loads workspace context

### Key files to reference:
- `src/hooks/bundled/boot-md/handler.ts` - Boot hook implementation
- `src/agents/bootstrap-files.ts` - Bootstrap file loading
- `src/agents/workspace.ts` - Workspace management

---

## Phase 6: Optional Enhancements (2-4 hours each, as needed)

### 6.1 Error Detection / Self-Healing Hook
Port concept from Evolve's `autonomous/detector_service.py`:
- New hook at `src/hooks/bundled/error-recovery/`
- Watches `after_tool_call` and `agent_end` events for errors
- Maintains error pattern dictionary
- Auto-triggers recovery (model fallback, cron wake, restart)
- ~200 LOC

### 6.2 Opik Bridge Extension
Port concept from Evolve's `observability/openclaw_bridge.py`:
- New plugin at `extensions/opik-bridge/`
- Listens to OpenClaw diagnostic events
- Forwards to Opik REST API
- Uses existing OTEL infrastructure as base
- Follow `extensions/diagnostics-otel/src/service.ts` pattern

### 6.3 Social Media Scheduler Skill
Not code - a SKILL.md + cron configuration:
- Content calendar management
- Platform-specific formatting
- Engagement tracking
- Uses existing `message.send` tool for posting

---

## Verification Plan

### After Phase 1 (Archive):
```bash
ls /home/elkins/Desktop/_archive/  # Should show archived projects
ls /home/elkins/Desktop/  # Should be cleaner
```

### After Phase 2 (Plugin):
```bash
cd /home/elkins/Desktop/openclaw && pnpm install
openclaw plugins status  # Should show power-request-router
```

### After Phase 3 (Memory):
```bash
openclaw plugins status  # Should show memory-pgvector
openclaw memory search "test query"  # Should return results
```

### After Phase 4 (Config):
```bash
openclaw channels status --probe  # All channels connected
openclaw cron list  # Shows heartbeat, social-post, memory-consolidation
openclaw agent --message "What's your status?" --thinking low  # Agent responds
```

### After Phase 5 (Workspace):
```bash
# Restart gateway and verify boot hook runs
openclaw gateway run --verbose
# Check logs for BOOT.md execution
```

### End-to-end test:
1. Send a message in Discord -> agent responds autonomously
2. Wait for heartbeat cron -> agent posts status update
3. Ask agent to spawn a subagent -> verifies orchestration
4. Ask agent to remember something -> verifies pgvector memory
5. Ask agent to recall something -> verifies memory search

---

## Summary of What's Already Built-In (NO code needed)

| Capability | OpenClaw Location | Just Needs Config |
|---|---|---|
| Discord bot | `src/discord/`, `extensions/discord/` | Yes |
| Telegram bot | `src/telegram/` | Yes |
| Subagent spawning | `src/agents/tools/sessions-spawn-tool.ts` | Yes |
| Cron scheduling | `src/cron/service.ts` | Yes |
| Heartbeat | `agents.defaults.heartbeat` config | Yes |
| Browser automation | `src/browser/` (80+ files) | Ready |
| Canvas/web serving | `src/canvas-host/` | Yes |
| Web search/fetch | Agent tools | Yes |
| Skills system | `src/agents/skills/` (300+ skills) | Ready |
| TTS | `src/tts/` | Ready |
| OTEL observability | `extensions/diagnostics-otel/` | Yes |
| LLM task orchestration | `extensions/llm-task/` | Ready |
| Lobster workflows | `extensions/lobster/` | Yes |

## What Needs Code

| Item | Effort | Priority |
|---|---|---|
| `extensions/memory-pgvector/` - pgvector memory backend | 2-3 hours | HIGH |
| power-request-router SDK adaptation | 30 min | MEDIUM |
| Error recovery hook (optional) | 2 hours | LOW |
| Opik bridge extension (optional) | 3 hours | LOW |
