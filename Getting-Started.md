# Getting Started

Get up and running with CBrowser in under 5 minutes.

---

## Quickest Start: Remote MCP (No Installation)

Try CBrowser instantly in claude.ai with zero installation:

1. Go to [claude.ai](https://claude.ai)
2. Open **Settings → Integrations → Custom MCP Servers**
3. Add: `https://cbrowser-mcp-demo.wyldfyre.ai/mcp`
4. You now have 43 browser automation tools available!

> **Note:** Demo server has rate limits (5 req/min). For full access, use the authenticated server with Auth0 OAuth.

---

## Installation

### Option A: Claude Skill (Claude Code Users)

If you use [Claude Code](https://claude.ai/claude-code), install CBrowser as a skill for the best experience:

```bash
# One-line installation
curl -fsSL https://raw.githubusercontent.com/alexandriashai/cbrowser/main/scripts/install-skill.sh | bash

# Or via npm CLI
npx cbrowser install-skill
```

This creates the full skill structure at `~/.claude/skills/CBrowser/`:

```
~/.claude/skills/CBrowser/
├── SKILL.md              # Entry point: triggers, routing, CLI reference
├── Philosophy.md         # Constitutional safety (Green/Yellow/Red/Black zones)
├── AIVision.md           # AI selector modes (NL, visual, ARIA, semantic)
├── Personas.md           # Built-in + custom personas with cognitive traits
├── SessionManagement.md  # Session persistence (cookies, localStorage)
├── Credentials.md        # Encrypted credential vault with 2FA
├── Workflows/
│   ├── Navigate.md       # Smart navigation with AI wait detection
│   ├── Interact.md       # AI-guided click, fill, submit
│   ├── Extract.md        # Intelligent data extraction
│   ├── Authenticate.md   # Login handling with credential vault
│   ├── Test.md           # Test scenarios and assertions
│   └── Journey.md        # Autonomous persona exploration
├── Tools/
│   └── CBrowser.ts       # TypeScript CLI wrapper
└── .memory/              # Persistent storage (survives sessions)
    ├── sessions/         # Saved browser sessions
    ├── selectors/        # Self-healing selector cache
    └── personas/         # Custom persona definitions
```

See [[Claude-Skill-Installation]] for detailed architecture diagrams.

**After installation:**

1. Add to `~/.claude/skills/skill-index.json`:
```json
{
  "CBrowser": "~/.claude/skills/CBrowser/SKILL.md"
}
```

2. Install dependencies:
```bash
npm install -g cbrowser
npx playwright install
```

See [[Claude-Skill-Installation]] for detailed guide.

---

### Option B: npm (Standard)

```bash
npm install cbrowser
```

### bun

```bash
bun add cbrowser
```

### yarn

```bash
yarn add cbrowser
```

### Install Browsers

CBrowser uses Playwright under the hood. Install all browsers for cross-browser testing:

```bash
# Recommended: Install all browsers
npx playwright install

# Or just specific browsers
npx playwright install chromium
npx playwright install firefox
npx playwright install webkit
```

---

## Verify Installation

```bash
npx cbrowser --version
# cbrowser v10.0.0
```

---

## Your First Automation

### 1. Navigate to a Page

```bash
npx cbrowser navigate "https://example.com"
```

This will:
- Open the page in headless Chromium
- Take a screenshot
- Report the page title and load time

### 2. Click Something

```bash
npx cbrowser smart-click "More information" --url "https://example.com"
```

The `smart-click` command uses AI to find the element, with automatic retry and self-healing if the selector fails.

### 3. Make an Assertion

```bash
npx cbrowser assert "page contains 'Example Domain'" --url "https://example.com"
```

Natural language assertions let you verify page state without writing selectors.

---

## Your First Test Suite

Create a file called `my-tests.txt`:

```txt
# Test: Homepage Loads
go to https://example.com
verify title contains "Example"
take screenshot

# Test: Link Works
go to https://example.com
click "More information"
verify url contains "iana.org"
```

Run it:

```bash
npx cbrowser test-suite my-tests.txt
```

---

## Your First Persona Test

See how different users experience your site:

```bash
npx cbrowser compare-personas \
  --start "https://your-site.com" \
  --goal "Find the contact page" \
  --personas power-user,first-timer,elderly-user
```

You'll see a comparison showing:
- Success rate per persona
- Time taken
- Friction points encountered
- Specific issues (small buttons, confusing CTAs, etc.)

---

## Configuration

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `CBROWSER_HEADLESS` | `true` | Run without visible browser |
| `CBROWSER_BROWSER` | `chromium` | Browser engine |
| `CBROWSER_TIMEOUT` | `30000` | Default timeout (ms) |
| `CBROWSER_DATA_DIR` | `~/.cbrowser` | Data storage location |

### Config File

Create `.cbrowserrc.json` in your project:

```json
{
  "headless": true,
  "timeout": 60000,
  "persistent": true,
  "viewport": {
    "width": 1920,
    "height": 1080
  }
}
```

---

## Next Steps

- [[Constitutional Safety]] - Understand action zones
- [[Persona Testing]] - Deep dive into user perspective testing
- [[CLI Reference]] - All available commands
- [[Examples]] - More code samples

---

> **Copyright**: (c) 2026 WF Media (Alexandria Eden). All rights reserved.
>
> **License**: [Business Source License 1.1](https://github.com/alexandriashai/cbrowser/blob/main/LICENSE) - Converts to Apache 2.0 on February 5, 2030.
