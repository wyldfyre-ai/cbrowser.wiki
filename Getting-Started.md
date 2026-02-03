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

### npm (recommended)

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

### Install Browser

CBrowser uses Playwright under the hood. Install the Chromium browser:

```bash
npx playwright install chromium
```

For other browsers:

```bash
npx playwright install firefox
npx playwright install webkit
```

---

## Verify Installation

```bash
npx cbrowser --version
# cbrowser v7.4.6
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
