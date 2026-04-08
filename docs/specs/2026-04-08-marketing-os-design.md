# Marketing OS — Design Specification

**Date:** 2026-04-08
**Status:** Approved
**Owner:** Eric

---

## Overview

A personal Marketing Operating System (Marketing OS) operated entirely through the Claude Code CLI. A single CMO orchestrator agent delegates work to a team of 7 specialist marketing agents covering all core marketing functions. n8n (local community edition, localhost:5678) handles publishing and automation. Outputs are markdown files saved locally; n8n handles distribution.

---

## Architecture

### Approach
**CLAUDE.md Orchestrator + n8n Distribution Layer**

The orchestrator lives in `CLAUDE.md` and drives everything from the CLI. Specialist agents are Claude Code subagents invoked via the `Agent` tool, each with their own defined role, tools, and output conventions. n8n handles only the execution and publishing layer — triggered via MCP when content is ready to go live.

### Why This Approach
- Native to Claude Code CLI — full tool access per agent (web search, file ops, MCP)
- n8n already configured at localhost:5678
- Clean separation: Claude handles intelligence, n8n handles distribution
- Slash commands for repeatable work, natural language for complex work
- Easily extensible — adding a specialist is just adding a markdown file

---

## Directory Structure

```
C:\Users\ericl\marketing-os\
├── CLAUDE.md                        ← CMO orchestrator
├── .mcp.json                        ← n8n MCP (localhost:5678)
├── agents/
│   ├── creative/
│   │   ├── content-writer.md
│   │   └── ad-creative.md
│   ├── strategy/
│   │   ├── campaign-planner.md
│   │   └── researcher.md
│   ├── distribution/
│   │   ├── social-manager.md
│   │   └── seo-specialist.md
│   └── analytics/
│       └── analyst.md
├── memory/
│   ├── workspace.md                 ← Active projects and context
│   └── brands/                      ← Per-brand memory (future)
├── outputs/
│   ├── drafts/
│   ├── briefs/
│   ├── reports/
│   └── campaigns/
├── workflows/
│   └── n8n/                         ← n8n workflow JSONs
└── docs/
    └── specs/
        └── 2026-04-08-marketing-os-design.md
```

---

## Orchestrator Design

**Persona:** Chief Marketing Officer (CMO)

**Session start behaviour:** Read `memory/workspace.md`, greet with a brief status of what is in flight.

**Two dispatch modes:**

| Mode | Trigger | Behaviour |
|---|---|---|
| Plan-first | Complex or novel requests | Draft plan → present → await approval → execute |
| Direct dispatch | Slash commands | Invoke specialist immediately, no approval needed |

**Slash commands:**

| Command | Specialist | Output |
|---|---|---|
| `/brief [topic]` | campaign-planner | `outputs/briefs/` |
| `/content [type] [topic]` | content-writer | `outputs/drafts/` |
| `/research [topic]` | researcher | `outputs/reports/` |
| `/calendar [period]` | campaign-planner | `outputs/briefs/` |
| `/report [platform]` | analyst | `outputs/reports/` |
| `/seo [url/topic]` | seo-specialist | `outputs/reports/` |
| `/ad [platform] [topic]` | ad-creative | `outputs/drafts/` |
| `/campaign [name]` | all (plan-first) | `outputs/campaigns/[name]/` |
| `/publish [file] [platform]` | social-manager → n8n | n8n trigger |

---

## Specialist Agents

### Creative Team
- **content-writer** — Copy, captions, blog posts, email, scripts. Platform-tone aware. Produces 2-3 variations for open briefs.
- **ad-creative** — Ad hooks, headlines, CTAs, creative direction. Platform-specific (Meta, Google, TikTok, LinkedIn). Minimum 2 variations per request.

### Strategy Team
- **campaign-planner** — Campaign briefs (goal, audience, message, channels, timeline, deliverables) and content calendars (markdown table, 3+ posts/week).
- **researcher** — Web-search driven. Synthesises competitor intel, trends, and audience insights. Cites sources. Distinguishes facts from inferences.

### Distribution Team
- **social-manager** — Formats content to each platform's spec, confirms before publishing, triggers `social-publish` n8n workflow via MCP.
- **seo-specialist** — Keyword research tables, on-page audits, meta title/description rewrites. Actionable recommendations only.

### Analytics Team
- **analyst** — Accepts pasted metrics or file data. Produces performance summaries with what's working, what's not, and prioritised recommendations.

---

## Memory System

| File | Purpose | Updated by |
|---|---|---|
| `memory/workspace.md` | Active projects, priorities, running context | User instruction or orchestrator after significant jobs |
| `memory/brands/[brand].md` | Brand voice, guidelines, assets (future) | User |

Stateless for one-off tasks — no memory written, context passed inline.

---

## n8n Integration

**Connection:** localhost:5678 via existing MCP config

**Claude → n8n:**
`/publish` command → social-manager formats content → triggers `social-publish` workflow via MCP

**n8n → Claude (scheduled):**
```
n8n cron node → Execute Command: claude --print "/report all"
Output piped to outputs/reports/weekly-YYYY-MM-DD.md
```

**Core workflows (to be built and saved to `workflows/n8n/`):**

| Workflow | Trigger | Action |
|---|---|---|
| `social-publish` | MCP call | Read draft file → post to platform |
| `weekly-report` | Cron (Monday 9am) | Call Claude CLI → save report |
| `slack-notify` | MCP call (optional) | Post completion message to Slack |

---

## Verification

1. Open Claude Code from `C:\Users\ericl\marketing-os\`
2. `/brief "Q3 social media campaign"` → brief in `outputs/briefs/`
3. `/content caption instagram "new product launch"` → draft in `outputs/drafts/`
4. `/research "competitor analysis social media tools"` → report in `outputs/reports/`
5. Natural language: "create a full campaign plan for a winter sale" → orchestrator enters plan-first mode
6. `/publish outputs/drafts/[file] instagram` → n8n MCP call triggers successfully
