# CBrowser

**The browser automation built for AI agents, not human developers.**

Most browser automation tools are built for humans writing scripts. CBrowser is built from the ground up as an MCP server for AI agents—natural language is the primary interface, not an afterthought.

---

## The AI-Native Difference

| Traditional Tools | CBrowser (AI-Native) |
|-------------------|----------------------|
| Scripts written by humans | Natural language as primary interface |
| Stateless between calls | **Session persistence across calls** |
| Manual test maintenance | **Self-healing selectors + AI repair** |
| Only does what you script | **Autonomous discovery (hunt_bugs)** |
| Single execution path | **Persona-based testing for real users** |
| Fails silently | **Built-in chaos engineering** |
| Developer perspective | **Constitutional safety for AI autonomy** |

---

## Try It Now

### PAI Skill (Claude Code) ⭐ NEW in v7.4.7

For [Claude Code](https://claude.ai/claude-code) users with [PAI (Personal AI Infrastructure)](https://github.com/danielmiessler/Personal_AI_Infrastructure):

```bash
curl -fsSL https://raw.githubusercontent.com/alexandriashai/cbrowser/main/scripts/install-skill.sh | bash
npm install -g cbrowser && npx playwright install
```

Then add to `~/.claude/skills/skill-index.json`:
```json
{"CBrowser": "~/.claude/skills/CBrowser/SKILL.md"}
```

See [[PAI Skill Installation]] for full guide.

### Remote MCP (claude.ai) ⭐

Use CBrowser in claude.ai with zero installation:

**Demo Server (rate limited):**
1. Go to **claude.ai → Settings → Integrations → Custom MCP**
2. Add: `https://cbrowser-mcp-demo.wyldfyre.ai/mcp`
3. Rate limit: 5 requests/minute (for evaluation)

**Authenticated Server (full access):**
1. Go to **claude.ai → Settings → Integrations → Custom MCP**
2. Add: `https://cbrowser-mcp.wyldfyre.ai/mcp`
3. Complete Auth0 OAuth login when prompted
4. You now have 31 browser automation tools!

See [[Remote MCP Server]] for deploying your own.

### Local MCP (Claude Desktop)

```bash
npm install cbrowser
npx playwright install
```

See [[MCP Server]] for Claude Desktop setup.

---

## Quick Navigation

### Core Concepts
- [[Getting Started]] - Installation and first steps
- [[PAI Skill Installation]] - Install as PAI skill ⭐
- [[Constitutional Safety]] - Understanding action zones
- [[Persona Testing]] - User perspective testing

### Integration ⭐
- [[Remote MCP Server]] - Deploy for claude.ai (NEW)
- [[MCP Server]] - Claude Desktop integration

### Features (v8.x) - NEW
- **[[Cognitive User Simulation]]** - AI simulates realistic users with cognitive traits (v8.3.0) ⭐
- **Vision Mode** - Send screenshots to Claude for visual understanding (v8.4.0) ⭐
- **Hover-Before-Click** - Automatic dropdown menu navigation (v8.4.0)
- **Daemon Mode** - Persistent browser sessions between CLI commands (v8.4.0)
- **Abandonment Detection** - Know when simulated users would give up
- **7 Cognitive Traits** - patience, riskTolerance, comprehension, and more

### Features (v7.x)
- **PAI Skill System** - Install as PAI skill for Claude Code (v7.4.7)
- **AI Visual Regression** - Semantic screenshot comparison (v7.0.0)
- **Cross-Browser Testing** - Chrome, Firefox, Safari comparison (v7.1.0)
- **Responsive Testing** - Mobile, tablet, desktop viewports (v7.2.0)
- **A/B Comparison** - Compare staging vs production (v7.3.0)
- **Auth0 OAuth** - Secure claude.ai integration (v7.4.6)

### Features (v6.x)
- [[Natural Language Tests]] - Write tests in plain English (v6.1.0)
- [[AI Test Repair]] - Automatically fix broken tests (v6.2.0)
- [[Flaky Test Detection]] - Find unreliable tests (v6.3.0)
- [[Multi-Persona Comparison]] - Compare user experiences (v6.0.0)

### Reference
- [[CLI Reference]] - All commands
- [[API Reference]] - Programmatic usage
- [[Examples]] - Code samples
- [[FAQ]] - Common questions
- [[Troubleshooting]] - Solving problems

---

## 8 Things Only CBrowser Does

| Capability | Description |
|------------|-------------|
| **AI-Native Architecture** | Built as MCP server for AI agents |
| **Remote MCP** | Connect claude.ai directly |
| **Session Persistence** | State persists across calls |
| **Autonomous Discovery** | hunt_bugs finds issues you didn't know to look for |
| **Chaos Engineering** | chaos_test injects failures |
| **Constitutional Safety** | Action zones prevent dangerous operations |
| **Multi-Persona Testing** | Test as elderly, mobile, first-timer users |
| **AI Test Repair** | Automatically fix broken tests |

---

## Feature Comparison

### AI-Native Capabilities (Only CBrowser)

| Capability | CBrowser | Skyvern | Browser-Use | Playwright |
|------------|:--------:|:-------:|:-----------:|:----------:|
| **Built as MCP Server** | ✅ Native | ❌ | ❌ | ❌ |
| **Remote MCP (claude.ai)** | ✅ | ❌ | ❌ | ❌ |
| **Session persistence** | ✅ | ❌ | ❌ | Manual |
| **Autonomous bug hunting** | ✅ | ❌ | ❌ | ❌ |
| **Chaos engineering** | ✅ | ❌ | ❌ | ❌ |
| **Constitutional safety** | ✅ | ❌ | ❌ | ❌ |
| **Multi-persona testing** | ✅ | ❌ | ❌ | ❌ |
| **AI test repair** | ✅ | ❌ | ❌ | ❌ |

---

## Links

- [npm Package](https://www.npmjs.com/package/cbrowser)
- [GitHub Repository](https://github.com/alexandriashai/cbrowser)
- [Issue Tracker](https://github.com/alexandriashai/cbrowser/issues)
- [Remote MCP Demo](https://cbrowser-mcp.wyldfyre.ai/health)
