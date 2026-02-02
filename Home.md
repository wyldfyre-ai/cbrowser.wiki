# CBrowser

**The only browser automation that asks: "Can a real user complete this safely?"**

Most AI automation tools ask if a task *can* be completed. CBrowser asks if an **elderly first-timer on mobile** can complete it—and whether the automation should even be allowed to try.

---

## Why CBrowser?

| What Others Do | What CBrowser Does |
|----------------|-------------------|
| Test if buttons click | Test if **real humans** can use your site |
| Execute any command blindly | **Constitutional safety** prevents dangerous actions |
| Generic automation | **Claude-native** MCP integration |

---

## Quick Navigation

### Core Concepts
- [[Getting Started]] - Installation and first steps
- [[Constitutional Safety]] - Understanding action zones
- [[Persona Testing]] - User perspective testing

### Features (v6.x)
- [[Natural Language Tests]] - Write tests in plain English (v6.1.0)
- [[AI Test Repair]] - Automatically fix broken tests (v6.2.0)
- [[Flaky Test Detection]] - Find unreliable tests (v6.3.0)
- [[Multi-Persona Comparison]] - Compare user experiences (v6.0.0)

### Reference
- [[CLI Reference]] - All commands
- [[API Reference]] - Programmatic usage
- [[MCP Server]] - Claude Desktop integration

### Resources
- [[Examples]] - Code samples
- [[FAQ]] - Common questions
- [[Troubleshooting]] - Solving problems

---

## Feature Comparison

| Feature | CBrowser | Skyvern | Browser-Use | Testim |
|---------|:--------:|:-------:|:-----------:|:------:|
| Self-healing selectors | ✅ | ✅ | ✅ | ✅ |
| Natural language | ✅ | ✅ | ✅ | ⚠️ |
| **Constitutional safety zones** | ✅ | ❌ | ❌ | ❌ |
| **Multi-persona comparison** | ✅ | ❌ | ❌ | ❌ |
| **Human behavior simulation** | ✅ | ❌ | ❌ | ❌ |
| **Claude MCP server** | ✅ | ❌ | ❌ | ❌ |
| Flaky test detection | ✅ | ❌ | ❌ | ✅ |
| AI test repair | ✅ | ❌ | ❌ | ⚠️ |

---

## Installation

```bash
npm install cbrowser
npx playwright install chromium
```

## Quick Example

```bash
# Test if a real user can complete checkout
npx cbrowser compare-personas \
  --start "https://your-site.com" \
  --goal "Complete checkout" \
  --personas power-user,elderly-user,mobile-user
```

---

## Links

- [npm Package](https://www.npmjs.com/package/cbrowser)
- [GitHub Repository](https://github.com/alexandriashai/cbrowser)
- [Issue Tracker](https://github.com/alexandriashai/cbrowser/issues)
