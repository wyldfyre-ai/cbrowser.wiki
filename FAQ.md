# FAQ

Frequently asked questions about CBrowser.

---

## General

### What is CBrowser?

CBrowser is an AI-powered browser automation tool built on Playwright. It's unique in three ways:
1. **Constitutional Safety** - Built-in ethical boundaries prevent dangerous actions
2. **User Perspective Testing** - Tests how real humans (not just code) experience your site
3. **Claude Integration** - Native MCP server for Claude Desktop

### How is CBrowser different from Playwright?

Playwright is the foundation—CBrowser adds intelligence on top:

| Playwright | CBrowser |
|-----------|----------|
| Requires exact selectors | AI finds elements from descriptions |
| Tests fail when UI changes | Self-healing adapts automatically |
| No safety guardrails | Constitutional safety zones |
| No user simulation | Realistic persona behavior |
| Separate tool | Integrated with Claude via MCP |

### Is CBrowser free?

Yes, CBrowser is MIT licensed and free to use. It uses Playwright (also free) under the hood.

### What browsers does CBrowser support?

- Chromium (default, recommended)
- Firefox
- WebKit (Safari)

---

## Installation

### What are the system requirements?

- Node.js 18.0.0 or higher
- One of: Linux, macOS, Windows
- About 500MB disk space for browsers

### Why do I need to install Playwright browsers separately?

CBrowser uses Playwright's browser binaries. They're large (~200MB each) and you may only need one. Install what you need:

```bash
npx playwright install chromium  # Just Chromium
npx playwright install           # All browsers
```

### Can I use CBrowser with Bun?

Yes! CBrowser works with Bun:

```bash
bun add cbrowser
bunx cbrowser --version
```

---

## Safety

### What are Constitutional Safety Zones?

CBrowser classifies every action by risk:

- 🟢 **Green**: Safe (navigate, read, screenshot)
- 🟡 **Yellow**: Interactive (click, fill)
- 🔴 **Red**: Potentially destructive (submit, delete, purchase)
- ⬛ **Black**: Never allowed (bypass auth, inject scripts)

Red zone actions require confirmation. Black zone actions are blocked entirely.

### Can I disable safety checks?

For testing environments, yes:

```bash
npx cbrowser click "Delete All" --force
```

Or via environment variable:

```bash
CBROWSER_UNSAFE=true npx cbrowser ...
```

**Warning**: This removes all safety checks. Use only in isolated test environments.

### Does CBrowser respect robots.txt?

Yes. CBrowser follows the "politeness" constitutional principle:
- Respects robots.txt
- Adds delays between requests
- Identifies itself as automation

---

## Personas

### What personas are built-in?

| Persona | Description |
|---------|-------------|
| `power-user` | Tech expert, fast and efficient |
| `first-timer` | New user, slow and exploratory |
| `mobile-user` | Smartphone, touch interface |
| `elderly-user` | Older adult, vision/motor limitations |
| `screen-reader-user` | Blind, keyboard-only navigation |
| `impatient-user` | Quick to abandon |

### How realistic are persona simulations?

Very. Each persona has detailed parameters:
- **Timing**: Reaction time, typing speed, reading speed
- **Errors**: Misclicks, typos, accidental double-clicks
- **Mouse**: Movement speed, jitter, overshoot
- **Attention**: Reading patterns, focus areas, distraction rate

The `elderly-user` persona, for example, has slower reactions, higher misclick rates, and careful reading patterns.

### Can I create custom personas?

Yes, two ways:

```bash
# From description (AI generates parameters)
npx cbrowser persona create "anxious parent checking kids' school portal" --name worried-parent

# Manually (full control)
npx cbrowser persona create-manual --name custom-user
```

---

## Testing

### What test formats does CBrowser support?

CBrowser uses natural language tests in `.txt` files:

```txt
# Test: Login
go to https://example.com
click "Login"
verify url contains "/dashboard"
```

It can also generate Playwright test code:

```bash
npx cbrowser generate-tests "https://example.com" --format playwright
```

### How does flaky test detection work?

CBrowser runs each test multiple times (default: 5) and tracks:
- Pass/fail results per run
- Which specific steps are inconsistent
- Duration variance

Tests with inconsistent results are flagged as flaky.

### Can CBrowser fix my broken tests?

Yes! The AI Test Repair feature:
1. Runs your tests
2. Analyzes failures
3. Suggests fixes (with confidence scores)
4. Optionally applies them automatically
5. Verifies repairs work

```bash
npx cbrowser repair-tests tests.txt --auto-apply --verify
```

---

## Sessions

### How does session persistence work?

CBrowser can save and restore browser state:
- Cookies
- localStorage
- sessionStorage
- Current URL

This lets you save an authenticated session and reuse it later without logging in again.

### Where are sessions stored?

By default: `~/.cbrowser/sessions/`

You can change this with the `CBROWSER_DATA_DIR` environment variable.

### Are saved credentials secure?

Session data is stored locally on your machine. Credentials in sessions are not encrypted—treat session files like password managers treat their vaults.

For sensitive automation, consider using environment variables for credentials rather than saving sessions.

---

## MCP Integration

### What is MCP?

MCP (Model Context Protocol) is Anthropic's protocol for connecting AI assistants to external tools. CBrowser's MCP server lets Claude use browser automation directly.

### How do I set up Claude Desktop integration?

1. Install CBrowser globally: `npm install -g cbrowser`
2. Edit Claude Desktop config (see [[MCP Server]] for paths)
3. Add CBrowser as an MCP server
4. Restart Claude Desktop

### Can I use CBrowser with other AI assistants?

The MCP server is designed for Claude, but the CLI and API work anywhere. You could call CBrowser from any system that can run shell commands or Node.js.

---

## Performance

### Is CBrowser slow?

CBrowser is optimized for speed:
- Fast browser startup (~1 second)
- Persistent context option to keep browser open
- Selector cache to avoid repeated AI calls

For bulk operations, use the `--persistent` flag.

### How can I speed up tests?

1. Use `--headless` (default) instead of visible browser
2. Enable persistent mode: `--persistent`
3. Reduce unnecessary screenshots
4. Parallelize independent tests

### Does CBrowser work in CI/CD?

Yes. CBrowser runs headless by default, which works in CI environments. See [[Examples]] for GitHub Actions configuration.

---

## Troubleshooting

### Browser won't start

```bash
# Reinstall browsers
npx playwright install --force

# Check installation
npx playwright install --dry-run
```

### "Display not found" on Linux

Run headless:

```bash
CBROWSER_HEADLESS=true npx cbrowser ...
```

Or install Xvfb for virtual display.

### Self-healing not working

Check cache status:

```bash
npx cbrowser heal-stats
```

Clear if corrupted:

```bash
npx cbrowser heal-clear
```

### Tests timeout

Increase timeout:

```bash
npx cbrowser test-suite tests.txt --timeout 60000
```

Or add explicit waits in your tests:

```txt
click "Load More"
wait 3 seconds
verify page contains "Results"
```

---

## Related

- [[Troubleshooting]] - Detailed problem solving
- [[Getting Started]] - Installation guide
- [[CLI Reference]] - All commands

---

> **Copyright**: (c) 2026 WF Media (Alexandria Eden). All rights reserved.
>
> **License**: [Business Source License 1.1](https://github.com/alexandriashai/cbrowser/blob/main/LICENSE) - Converts to Apache 2.0 on February 5, 2030.
