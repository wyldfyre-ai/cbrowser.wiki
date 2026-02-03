# PAI Skill Installation

CBrowser is available as a [PAI (Personal AI Infrastructure)](https://github.com/danielmiessler/Personal_AI_Infrastructure) skill for Claude Code users.

---

## What is PAI?

[PAI (Personal AI Infrastructure)](https://github.com/danielmiessler/Personal_AI_Infrastructure) is a system for magnifying human capabilities through AI. It provides:

- **Skills** - Modular, domain-specific capabilities
- **Workflows** - Trigger-based task routing
- **Memory** - Persistent state across sessions
- **Tools** - CLI and API integrations

CBrowser integrates as a PAI skill, giving Claude Code access to browser automation with constitutional safety, AI visual regression, persona testing, and more.

---

## Installation Methods

### Method 1: curl Script (Recommended)

One-line installation that downloads all skill files:

```bash
curl -fsSL https://raw.githubusercontent.com/alexandriashai/cbrowser/main/scripts/install-skill.sh | bash
```

### Method 2: npx Command

If you already have npm installed:

```bash
npx cbrowser install-skill
```

### Method 3: Manual Installation

Clone the repo and copy the skill directory:

```bash
git clone https://github.com/alexandriashai/cbrowser.git /tmp/cbrowser
cp -r /tmp/cbrowser/skill ~/.claude/skills/CBrowser
```

---

## Post-Installation Setup

### 1. Register the Skill

Add CBrowser to your skill index at `~/.claude/skills/skill-index.json`:

```json
{
  "CBrowser": "~/.claude/skills/CBrowser/SKILL.md"
}
```

If the file doesn't exist, create it:

```bash
mkdir -p ~/.claude/skills
echo '{"CBrowser": "~/.claude/skills/CBrowser/SKILL.md"}' > ~/.claude/skills/skill-index.json
```

### 2. Install npm Package

The skill requires the cbrowser npm package:

```bash
npm install -g cbrowser
```

### 3. Install Playwright Browsers

```bash
# Install all browsers (recommended for cross-browser testing)
npx playwright install

# Or just Chromium
npx playwright install chromium
```

---

## Skill Structure

After installation, `~/.claude/skills/CBrowser/` contains:

```
CBrowser/
├── SKILL.md                    # Main skill file (entry point)
├── Philosophy.md               # Constitutional safety principles
├── AIVision.md                 # AI selector documentation
├── SessionManagement.md        # Session persistence
├── Credentials.md              # Credential vault
├── Personas.md                 # Persona framework
├── Workflows/
│   ├── Navigate.md             # Smart navigation
│   ├── Interact.md             # AI-guided interactions
│   ├── Extract.md              # Data extraction
│   ├── Authenticate.md         # Login handling
│   ├── Test.md                 # Test scenarios
│   └── Journey.md              # Autonomous journeys
├── Tools/
│   └── CBrowser.ts             # CLI wrapper
└── .memory/                    # Persistent storage
    ├── sessions/               # Saved browser sessions
    ├── selectors/              # Learned selector mappings
    ├── personas/               # Custom personas
    ├── scenarios/              # Test scenarios
    └── audit/                  # Action audit logs
```

---

## Using CBrowser as a PAI Skill

Once installed, you can use CBrowser in Claude Code with natural language:

### Workflow Triggers

| Trigger Phrase | Workflow | Action |
|----------------|----------|--------|
| "navigate to", "go to", "open" | Navigate | Smart navigation with AI wait detection |
| "extract", "scrape", "get content" | Extract | Intelligent data extraction |
| "click", "fill", "submit" | Interact | AI-guided interactions |
| "login", "authenticate", "sign in" | Authenticate | Handle login flows |
| "test", "run test", "validate" | Test | Run test scenarios |
| "journey", "run as", "simulate" | Journey | Autonomous persona exploration |

### Examples

```
User: "Navigate to example.com and click the login button"
→ CBrowser Navigate workflow → Interact workflow

User: "Test the checkout flow as an elderly user"
→ CBrowser Journey workflow with elderly-user persona

User: "Compare the staging and production sites visually"
→ CBrowser A/B comparison workflow
```

---

## Updating the Skill

To update to the latest version:

```bash
# Re-run the installer (it will ask to update)
curl -fsSL https://raw.githubusercontent.com/alexandriashai/cbrowser/main/scripts/install-skill.sh | bash

# Update the npm package
npm update -g cbrowser
```

---

## Troubleshooting

### Skill Not Recognized

Check that the skill index is correct:

```bash
cat ~/.claude/skills/skill-index.json
```

Should contain:
```json
{"CBrowser": "~/.claude/skills/CBrowser/SKILL.md"}
```

### CLI Commands Not Working

Verify the npm package is installed globally:

```bash
which cbrowser
# Should output a path, e.g., /usr/local/bin/cbrowser

npx cbrowser --version
# Should output: cbrowser v7.4.7
```

### Browser Not Starting

Install Playwright browsers:

```bash
npx playwright install
```

### Permission Issues

The skill directory should be owned by your user:

```bash
ls -la ~/.claude/skills/CBrowser/
# Should show your user, not root

# Fix if needed:
sudo chown -R $(whoami) ~/.claude/skills/CBrowser/
```

---

## See Also

- [[Getting-Started]] - General quickstart
- [[Constitutional-Safety]] - Safety principles
- [[Persona-Testing]] - User perspective testing
- [PAI Documentation](https://github.com/danielmiessler/Personal_AI_Infrastructure)
