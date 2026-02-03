# Getting Started

Get up and running with CBrowser in under 5 minutes.

---

## Quickest Start: Remote MCP (No Installation)

Try CBrowser instantly in claude.ai with zero installation:

1. Go to [claude.ai](https://claude.ai)
2. Open **Settings → Integrations → Custom MCP Servers**
3. Add: `https://cbrowser-mcp-demo.wyldfyre.ai/mcp`
4. You now have 31 browser automation tools available!

> **Note:** Demo server has rate limits (5 req/min). For full access, use the authenticated server with Auth0 OAuth.

---

## Installation

### Option A: PAI Skill (Claude Code Users)

If you use [Claude Code](https://claude.ai/claude-code) with PAI (Personal AI Infrastructure), install CBrowser as a skill for the best experience:

```bash
# One-line installation
curl -fsSL https://raw.githubusercontent.com/alexandriashai/cbrowser/main/scripts/install-skill.sh | bash

# Or via npm CLI
npx cbrowser install-skill
```

This creates the full skill structure at `~/.claude/skills/CBrowser/`:

| File/Directory | Purpose |
|----------------|---------|
| `SKILL.md` | Main skill file with triggers, routing, CLI reference |
| `Philosophy.md` | Constitutional safety principles |
| `AIVision.md` | AI selector documentation |
| `Personas.md` | Built-in and custom persona system |
| `Workflows/*.md` | Navigate, Interact, Extract, Test, Journey workflows |
| `Tools/CBrowser.ts` | CLI wrapper for PAI |
| `.memory/` | Persistent storage (sessions, selectors, personas) |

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

See [[PAI-Skill-Installation]] for detailed guide.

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
# cbrowser v7.4.8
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
