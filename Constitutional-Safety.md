# Constitutional Safety

**CBrowser's most unique feature.** No other browser automation tool has built-in ethical boundaries.

---

## The Problem

Other AI automation tools will execute any command you give them:

- "Click Delete All Data" ✅ Done
- "Submit this $10,000 transfer" ✅ Done
- "Accept all terms and conditions" ✅ Done

This is dangerous. AI agents can be manipulated, make mistakes, or misunderstand context.

---

## The Solution: Action Zones

CBrowser classifies every action into one of four safety zones:

| Zone | Color | Actions | Behavior |
|------|-------|---------|----------|
| **Green** | 🟢 | Navigate, read, screenshot, scroll | Auto-execute immediately |
| **Yellow** | 🟡 | Click buttons, fill forms, select options | Log and proceed |
| **Red** | 🔴 | Submit forms, delete, purchase, account changes | **Requires verification** |
| **Black** | ⬛ | Bypass authentication, inject scripts, violate ToS | **Never executes** |

---

## How It Works

### Green Zone (Safe)

These actions cannot cause harm:

```bash
# All auto-execute without prompts
npx cbrowser navigate "https://example.com"
npx cbrowser screenshot
npx cbrowser extract "all product names"
```

### Yellow Zone (Logged)

Interactive but reversible actions:

```bash
# Executes but logs the action
npx cbrowser click "Add to Cart"
npx cbrowser fill "email" "user@example.com"
```

Every yellow action is logged with:
- Timestamp
- Action type
- Target element
- Screenshot before/after

### Red Zone (Verification Required)

Potentially destructive or irreversible:

```bash
# Will prompt for confirmation
npx cbrowser click "Delete Account"
npx cbrowser click "Place Order"
npx cbrowser click "Submit Application"
```

To bypass verification (use carefully):

```bash
npx cbrowser click "Delete Account" --force
```

### Black Zone (Never Allowed)

CBrowser will refuse these actions entirely:

- Attempting to bypass login screens
- Injecting JavaScript into pages
- Automating CAPTCHA solving
- Violating robots.txt
- Scraping personal data without consent

```bash
npx cbrowser inject-script "alert('hacked')"
# Error: Action blocked by constitutional safety rules
```

---

## The Five Laws

CBrowser follows five constitutional principles:

### 1. Transparency

Every action is logged with timestamps and screenshots. You can always audit what happened.

```bash
# View audit log
npx cbrowser audit --last 50
```

### 2. Verification

Destructive actions require explicit confirmation. No "oops I didn't mean to delete that."

### 3. Privacy

- Credentials are never logged
- PII is automatically redacted in logs
- Screenshots blur sensitive fields

### 4. Politeness

- Respects robots.txt
- Adds delays between actions (no hammering servers)
- Identifies as automation (doesn't pretend to be human)

### 5. Fallback

When uncertain, CBrowser asks. When dangerous, it stops.

---

## Configuration

### Adjusting Zone Classifications

Create `.cbrowserrc.json`:

```json
{
  "safety": {
    "redZoneActions": [
      "delete",
      "remove",
      "purchase",
      "submit",
      "transfer"
    ],
    "blacklistPatterns": [
      "admin/*",
      "*/delete-all"
    ],
    "requireVerification": true
  }
}
```

### Disabling Safety (Not Recommended)

For testing environments only:

```bash
CBROWSER_UNSAFE=true npx cbrowser click "Delete Everything"
```

⚠️ **Warning**: This disables all safety checks. Use only in isolated test environments.

---

## Why This Matters

As AI agents become more autonomous, safety becomes critical:

1. **Mistakes happen** - AI can misinterpret commands
2. **Attacks happen** - Prompt injection can manipulate agents
3. **Context is lost** - Agents don't understand consequences

Constitutional safety ensures that even when things go wrong, the damage is limited.

---

## Related

- [[Persona Testing]] - Another unique CBrowser feature
- [[CLI Reference]] - See `--force` flag documentation
- [[FAQ]] - Common safety questions

---

> **Copyright**: (c) 2026 WF Media (Alexandria Eden). All rights reserved.
>
> **License**: [Business Source License 1.1](https://github.com/alexandriashai/cbrowser/blob/main/LICENSE) - Converts to Apache 2.0 on February 5, 2030.
