# Persona Testing

**Test how real humans experience your site, not just whether buttons work.**

---

## The Problem

Traditional automation tests one thing: "Does this work?"

But that's the wrong question. The right questions are:
- Does this work **for a first-time user**?
- Does this work **for someone on mobile**?
- Does this work **for an elderly user with motor limitations**?

A checkout flow that works perfectly for developers might be impossible for 40% of real users.

---

## Built-in Personas

CBrowser includes 6 realistic personas:

| Persona | Description | Behavior |
|---------|-------------|----------|
| `power-user` | Tech-savvy expert | Fast reactions, no errors, efficient navigation |
| `first-timer` | New to your site | Slow, exploratory, reads everything |
| `mobile-user` | Smartphone user | Touch interface, small screen, scroll-heavy |
| `elderly-user` | Older adult | Vision limitations, slower motor control, careful reading |
| `screen-reader-user` | Blind user | Relies on ARIA, keyboard navigation only |
| `impatient-user` | Short attention span | Quick to abandon, skips content |

---

## How It Works

Each persona has detailed human behavior parameters:

### Timing Parameters

```typescript
timing: {
  reactionTime: { min: 500, max: 2000 },  // MS before first action
  clickDelay: { min: 200, max: 800 },      // MS between clicks
  typeSpeed: { min: 50, max: 150 },        // MS per keystroke
  readingSpeed: 200,                        // Words per minute
  scrollPauseTime: { min: 500, max: 1500 } // MS after scrolling
}
```

### Error Parameters

```typescript
errors: {
  misClickRate: 0.05,        // 5% chance of missing target
  doubleClickAccidental: 0.02, // 2% accidental double-clicks
  typoRate: 0.03,            // 3% typo rate per character
  backtrackRate: 0.1         // 10% chance of going back
}
```

### Mouse Behavior

```typescript
mouse: {
  curvature: 0.3,    // How curved mouse paths are
  jitter: 5,         // Pixels of random movement
  overshoot: 0.1,    // 10% chance of overshooting
  speed: "normal"    // slow | normal | fast
}
```

### Attention Patterns

```typescript
attention: {
  pattern: "f-pattern",        // How they scan pages
  scrollBehavior: "chunked",   // continuous | chunked | jump
  focusAreas: ["cta", "prices"], // What they notice first
  distractionRate: 0.05        // 5% chance of getting distracted
}
```

---

## Single Persona Journey

Run a journey as a specific persona:

```bash
npx cbrowser journey "first-timer" \
  --start "https://your-site.com" \
  --goal "Complete signup and reach dashboard"
```

Output:
```
🎭 Persona: first-timer (New user exploring for the first time)

📍 Journey Start: https://your-site.com
🎯 Goal: Complete signup and reach dashboard

Step 1: [2.3s] Scrolled down to explore page
Step 2: [4.1s] Read hero section (slower reading speed)
Step 3: [1.8s] Clicked "Sign Up" button
Step 4: [12.5s] Filled registration form (with 2 typos corrected)
Step 5: [0.8s] Clicked "Create Account"
Step 6: [3.2s] Waited for confirmation...

✅ Goal Achieved!
⏱️  Total Time: 45.2s
🔴 Friction Points: 2
   - Form validation error was confusing
   - Password requirements not visible until error
```

---

## Multi-Persona Comparison

The real power: compare how different users experience the same flow:

```bash
npx cbrowser compare-personas \
  --start "https://your-site.com" \
  --goal "Complete checkout" \
  --personas power-user,first-timer,elderly-user,mobile-user
```

Output:
```
┌─────────────────┬──────────┬──────────┬──────────┬─────────────────────────┐
│ Persona         │ Success  │ Time     │ Friction │ Key Issues              │
├─────────────────┼──────────┼──────────┼──────────┼─────────────────────────┤
│ power-user      │ ✓        │ 12.5s    │ 0        │ -                       │
│ first-timer     │ ✓        │ 45.2s    │ 2        │ Confusing CTA           │
│ elderly-user    │ ✗        │ 120.3s   │ 5        │ Small buttons, tiny text│
│ mobile-user     │ ✓        │ 28.1s    │ 1        │ Horizontal scroll issue │
└─────────────────┴──────────┴──────────┴──────────┴─────────────────────────┘

📊 Recommendations:
• elderly-user failed - increase button sizes, use larger fonts
• first-timer took 3.6x longer than power-user - add more guidance
• mobile-user experienced horizontal scroll - fix responsive layout
```

---

## Creating Custom Personas

### From Natural Language

Describe the user, CBrowser generates the parameters:

```bash
npx cbrowser persona create "impatient developer who hates slow UIs" --name speed-demon
```

Generated:
```json
{
  "name": "speed-demon",
  "description": "Impatient developer who hates slow UIs",
  "timing": {
    "reactionTime": { "min": 100, "max": 300 },
    "clickDelay": { "min": 50, "max": 150 }
  },
  "errors": {
    "misClickRate": 0.02,
    "backtrackRate": 0.01
  },
  "attention": {
    "pattern": "skim",
    "distractionRate": 0.15
  }
}
```

### Manually

```bash
npx cbrowser persona create-manual --name "careful-reader"
```

Then edit `~/.cbrowser/personas/careful-reader.json`.

### List All Personas

```bash
npx cbrowser persona list
```

### Export/Import

```bash
# Share personas with your team
npx cbrowser persona export elderly-user > elderly-user.json
npx cbrowser persona import teammate-persona.json
```

---

## Generating Reports

### JSON Report

```bash
npx cbrowser compare-personas \
  --start "https://..." \
  --goal "..." \
  --personas power-user,elderly-user \
  --output report.json
```

### HTML Report

```bash
npx cbrowser compare-personas \
  --start "https://..." \
  --goal "..." \
  --personas power-user,elderly-user \
  --html
```

Generates a visual dashboard with:
- Success/failure per persona
- Time comparisons
- Friction point heatmaps
- Screenshot comparisons
- Actionable recommendations

---

## API Usage

```typescript
import { CBrowser, runPersonaJourney, comparePersonas } from 'cbrowser';

// Single journey
const result = await runPersonaJourney({
  persona: 'elderly-user',
  startUrl: 'https://your-site.com',
  goal: 'Find contact information',
});

console.log(result.success);      // true/false
console.log(result.frictionPoints); // Array of issues
console.log(result.totalTime);    // Duration in ms

// Multi-persona comparison
const comparison = await comparePersonas({
  startUrl: 'https://your-site.com',
  goal: 'Complete checkout',
  personas: ['power-user', 'first-timer', 'elderly-user'],
});

for (const result of comparison.results) {
  console.log(`${result.persona}: ${result.success ? 'PASS' : 'FAIL'}`);
}
```

---

## Best Practices

1. **Always test with `elderly-user`** - If it works for them, it works for everyone
2. **Compare against `power-user`** - Shows the gap between expert and novice
3. **Test mobile separately** - Touch interfaces have different challenges
4. **Run before every deploy** - Catch UX regressions early
5. **Create personas for your actual users** - Generic personas are a starting point

---

## Related

- [[Constitutional Safety]] - Another unique CBrowser feature
- [[Multi-Persona Comparison]] - Detailed comparison docs
- [[Examples]] - More persona testing examples

---

> **Copyright**: (c) 2026 WF Media (Alexandria Eden). All rights reserved.
>
> **License**: [Business Source License 1.1](https://github.com/alexandriashai/cbrowser/blob/main/LICENSE) - Converts to Apache 2.0 on February 5, 2030.
