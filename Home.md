# CBrowser

**The browser automation that thinks like your users.**

Most tools test if buttons click. CBrowser tests if **real humans** can use your site — simulating patience, frustration, confusion, and the moment users give up. The only browser automation with cognitive user simulation, abandonment detection, and constitutional safety for autonomous AI.

**Built for AI agents. Trusted by humans.** Sites that pass CBrowser's cognitive tests are easier for both humans **and** AI agents to navigate. The same principles that reduce user friction—clear structure, predictable patterns, accessible design—make sites more reliable for autonomous AI.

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

### Claude Skill (Claude Code)

For [Claude Code](https://claude.ai/claude-code) users:

```bash
curl -fsSL https://raw.githubusercontent.com/alexandriashai/cbrowser/main/scripts/install-skill.sh | bash
npm install -g cbrowser && npx playwright install
```

Then add to `~/.claude/skills/skill-index.json`:
```json
{"CBrowser": "~/.claude/skills/CBrowser/SKILL.md"}
```

See [[Claude-Skill-Installation]] for full guide.

### Remote MCP (claude.ai)

Use CBrowser in claude.ai with zero installation:

**Demo Server (rate limited):**
1. Go to **claude.ai → Settings → Integrations → Custom MCP**
2. Add: `https://cbrowser-mcp-demo.wyldfyre.ai/mcp`
3. Rate limit: 5 requests/minute (for evaluation)

**Authenticated Server (full access):**

See [[Remote-MCP-Server]] to deploy your own authenticated server with Auth0 OAuth.

### Local MCP (Claude Desktop)

```bash
npm install cbrowser
npx playwright install
```

See [[MCP-Server]] for Claude Desktop setup.

---

## Quick Navigation

### Core Concepts
- [[Getting-Started]] - Installation and first steps
- [[Claude-Skill-Installation]] - Install as Claude skill
- [[Constitutional-Safety]] - Understanding action zones
- [[Persona-Testing]] - User perspective testing

### Integration
- [[Remote-MCP-Server]] - Deploy for claude.ai
- [[MCP-Server]] - Claude Desktop integration

### Cognitive Documentation (v17.x)
- **[[Trait Index|Trait-Index]]** - All 25 cognitive traits with research citations
- **[[Persona Index|Persona-Index]]** - 9 pre-configured user personas
- **[[Values Index|Values-Index]]** - Schwartz's 10 universal values
- **[[Bibliography]]** - 60+ peer-reviewed academic sources
- **[[Research Methodology|Research-Methodology]]** - How traits were selected and validated
- **[[Values Framework|Values-Framework]]** - Academic foundations for values system

### Features (v16.x)
- **[[Persona-Questionnaire]]** - Research-backed custom persona creation (v16.6.0)
- **25 Cognitive Traits** - Expanded from 12 to 25 research-backed traits (v16.6.0)
- **Trait Reference Matrix** - 5 behavioral levels per trait with research citations
- **Trait Correlations** - Automatic adjustment of related traits (e.g., low self-efficacy → high internal attribution)
- **68 MCP Tools** - Full Claude integration with cognitive, persona, and analysis tools
- **AskUserQuestion Integration** - Create personas via Claude's structured question format

### Features (v11.x)
- **Self-Efficacy Trait** - Bandura (1977) belief in problem-solving ability (v11.5.0)
- **Satisficing Trait** - Simon (1956) "good enough" vs. optimal decisions (v11.5.0)
- **Trust Calibration** - Fogg (2003) website trust with 8 signal types (v11.5.0)
- **Interrupt Recovery** - Mark (2005) task resumption after interruption (v11.5.0)
- **12 Core Cognitive Traits** - Research-backed state systems for realistic simulation
- **Resilience Trait** - Smith (2008) emotional recovery from setbacks (v10.7.0)

### Features (v10.x)
- **Persona Aliases** - Short names for empathy audit: `motor-tremor`, `low-vision`, `adhd` (v10.4.0)
- **Research-Grounded Scoring** - 13+ academic citations, WCAG severity levels (v10.3.0)
- **Banner Blindness** - Habituation simulation for repeated UI patterns (v10.2.0)
- **Tunnel Vision** - Stress-induced focus narrowing under frustration (v10.2.0)
- **WebGazer Saliency** - Gaze prediction based on visual attention research (v10.2.0)
- **Dual-Process Theory** - System 1/2 thinking simulation (v10.0.0)
- **GOMS/KLM Timing** - Realistic keystroke-level timing models (v10.0.0)

### Features (v9.x)
- **[[UX-Analysis-Suite]]** - Agent-Ready Audit, Competitive Benchmark, Accessibility Empathy Mode (v9.0.0)
- **Chrome Extension** - Hybrid LOCAL + REMOTE automation, journey recording (v9.1.0)
- **Deterministic Cognitive Journeys** - No random behavior, all AI-driven (v9.6.0)
- **Claude Code Session Detection** - Cognitive features without API key via MCP (v9.7.0)
- **API-Free Persona Comparison** - Session bridge tools for Claude-orchestrated comparisons (v9.8.0)

### Features (v8.x)
- **[[Cognitive-User-Simulation]]** - AI simulates realistic users with cognitive traits (v8.3.0)
- **Vision Mode** - Send screenshots to Claude for visual understanding (v8.4.0)
- **Hover-Before-Click** - Automatic dropdown menu navigation (v8.4.0)
- **Daemon Mode** - Persistent browser sessions between CLI commands (v8.4.0)
- **Abandonment Detection** - Know when simulated users would give up

### Enterprise Features
- **[[Marketing-Suite]]** - Influence effectiveness research with 8 marketing personas
- **Constitutional Stealth** - Authorized testing with full stealth measures
- **Enterprise MCP Server** - All base tools + 8 marketing MCP tools

### Features (v7.x)
- **Claude Skill System** - Install as Claude Code skill (v7.4.7)
- **AI Visual Regression** - Semantic screenshot comparison (v7.0.0)
- **Cross-Browser Testing** - Chrome, Firefox, Safari comparison (v7.1.0)
- **Responsive Testing** - Mobile, tablet, desktop viewports (v7.2.0)
- **A/B Comparison** - Compare staging vs production (v7.3.0)
- **Auth0 OAuth** - Secure claude.ai integration (v7.4.6)

### Features (v6.x)
- [[Natural-Language-Tests]] - Write tests in plain English (v6.1.0)
- [[AI-Test-Repair]] - Automatically fix broken tests (v6.2.0)
- [[Flaky-Test-Detection]] - Find unreliable tests (v6.3.0)
- [[Multi-Persona-Comparison]] - Compare user experiences (v6.0.0)

### Reference
- [[CLI-Reference]] - All commands
- [[API-Reference]] - Programmatic usage
- [[Examples]] - Code samples
- [[FAQ]] - Common questions
- [[Troubleshooting]] - Solving problems

---

## What ONLY CBrowser Does

No other browser automation tool has these capabilities:

| Capability | What It Does | Why It Matters |
|------------|--------------|----------------|
| **Cognitive User Simulation** | AI simulates how users THINK — patience, frustration, confusion | Test if real humans can use your site, not just if buttons click |
| **Abandonment Detection** | Automatically detects when users would give up | Find UX friction before losing customers |
| **Constitutional Safety** | Risk zones (Green/Yellow/Red/Black) prevent destructive actions | Safe to run AI agents unsupervised |
| **Chaos Engineering** | Inject failures — network slowdown, timeouts, failed assets | Verify error handling before production incidents |
| **Autonomous Bug Hunting** | AI explores your site and reports issues without being told what to test | Finds bugs you didn't know to look for |
| **[[25 Cognitive Traits|Trait-Index]]** | patience, riskTolerance, selfEfficacy, satisficing, trustCalibration, interruptRecovery + 19 more | Model realistic user behavior with research-backed correlations |
| **Persona Questionnaire** | Build custom personas via behavioral questions with 5-level trait mapping | No more 0.5 defaults — differentiated profiles with proper research grounding |

---

## Feature Comparison (Updated February 2026)

### TRUE Differentiators (Only CBrowser)

| Capability | CBrowser | Skyvern | Browser-Use | Browserbase | Playwright MCP |
|------------|:--------:|:-------:|:-----------:|:-----------:|:--------------:|
| **Cognitive User Simulation** | ✅ | ❌ | ❌ | ❌ | ❌ |
| **Abandonment Detection** | ✅ | ❌ | ❌ | ❌ | ❌ |
| **Constitutional Safety** | ✅ | ❌ | ❌ | Partial | ❌ |
| **Chaos Engineering** | ✅ | ❌ | ❌ | ❌ | ❌ |
| **Multi-Persona Testing** | ✅ | ❌ | ❌ | ❌ | ❌ |

### Industry Standard (All Tools Have)

| Capability | CBrowser | Skyvern | Browser-Use | Browserbase | Playwright MCP |
|------------|:--------:|:-------:|:-----------:|:-----------:|:--------------:|
| **MCP Server** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Session Persistence** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Natural Language** | ✅ | ✅ | Partial | Partial | ✅ |
| **Self-Healing Selectors** | ✅ | Partial | ❌ | ❌ | ✅ |

---

## Links

- [npm Package](https://www.npmjs.com/package/cbrowser)
- [GitHub Repository](https://github.com/alexandriashai/cbrowser)
- [Issue Tracker](https://github.com/alexandriashai/cbrowser/issues)
- [Remote MCP Demo](https://cbrowser-mcp-demo.wyldfyre.ai/health)

---

> **Copyright**: (c) 2026 WF Media (Alexandria Eden). All rights reserved.
>
> **License**: [Business Source License 1.1](https://github.com/alexandriashai/cbrowser/blob/main/LICENSE) - Converts to Apache 2.0 on February 5, 2030.
