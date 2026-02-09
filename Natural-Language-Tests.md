# Natural Language Tests

**Write tests in plain English. CBrowser parses and executes them.** (v6.1.0)

---

## Why Natural Language?

Traditional test code:

```typescript
await page.goto('https://example.com');
await page.locator('[data-testid="login-btn"]').click();
await page.locator('#email').fill('user@example.com');
await expect(page).toHaveURL(/dashboard/);
```

Natural language equivalent:

```txt
go to https://example.com
click the login button
type "user@example.com" in email field
verify url contains "dashboard"
```

Benefits:
- **Readable by non-developers** - QA, PMs, stakeholders can write tests
- **Self-documenting** - The test IS the documentation
- **Portable** - Not tied to any framework's syntax
- **AI-friendly** - Easy for AI to generate and modify

---

## Test File Format

Create a `.txt` file with your tests:

```txt
# Test: Login Flow
go to https://example.com
click the login button
type "user@example.com" in email field
type "password123" in password field
click submit
verify url contains "/dashboard"
verify page contains "Welcome back"

# Test: Search Functionality
go to https://example.com/search
type "test query" in search box
click search button
verify page contains "results"
take screenshot
```

### Syntax Rules

- Lines starting with `#` are comments or test names
- `# Test: Name` starts a new test case
- Empty lines are ignored
- One instruction per line

---

## Supported Instructions

### Navigation

| Instruction | Examples |
|-------------|----------|
| Go to URL | `go to https://example.com` |
| Navigate | `navigate to https://example.com/page` |
| Open | `open https://example.com` |

### Clicking

| Instruction | Examples |
|-------------|----------|
| Click by text | `click the login button` |
| Click by description | `click submit` |
| Click specific | `click "Sign Up"` |
| Press key | `press Enter` |

### Filling Forms

| Instruction | Examples |
|-------------|----------|
| Type in field | `type "user@example.com" in email field` |
| Fill field | `fill username with "john"` |
| Enter value | `enter "password123" in password input` |

### Selecting

| Instruction | Examples |
|-------------|----------|
| Select option | `select "Option A" from dropdown` |
| Choose | `choose "California" from state selector` |

### Scrolling

| Instruction | Examples |
|-------------|----------|
| Scroll down | `scroll down` |
| Scroll up | `scroll up` |
| Scroll multiple | `scroll down 5 times` |

### Waiting

| Instruction | Examples |
|-------------|----------|
| Wait seconds | `wait 2 seconds` |
| Wait for element | `wait for "Loading" to disappear` |
| Wait for text | `wait for "Success" to appear` |

### Assertions

| Instruction | Examples |
|-------------|----------|
| Verify content | `verify page contains "Welcome"` |
| Verify URL | `verify url contains "/dashboard"` |
| Verify title | `verify title is "Home Page"` |
| Verify element | `verify "Submit" button exists` |

### Screenshots

| Instruction | Examples |
|-------------|----------|
| Take screenshot | `take screenshot` |
| Screenshot named | `take screenshot "after-login"` |

---

## Running Tests

### From File

```bash
npx cbrowser test-suite tests.txt
```

### Inline Tests

```bash
npx cbrowser test-suite --inline "go to https://example.com ; click login ; verify url contains /dashboard"
```

### Options

```bash
# Continue after failures
npx cbrowser test-suite tests.txt --continue-on-failure

# Save JSON report
npx cbrowser test-suite tests.txt --output results.json

# Generate HTML report
npx cbrowser test-suite tests.txt --html

# Run headless (default) or with visible browser
npx cbrowser test-suite tests.txt --no-headless
```

---

## Output

### Console Output

```
📋 Running Test Suite: My Tests

─────────────────────────────────────────────
TEST: Login Flow
─────────────────────────────────────────────
  ✓ go to https://example.com (1.2s)
  ✓ click the login button (0.3s)
  ✓ type "user@example.com" in email field (0.5s)
  ✓ type "password123" in password field (0.4s)
  ✓ click submit (0.2s)
  ✓ verify url contains "/dashboard" (0.1s)
  ✓ verify page contains "Welcome back" (0.1s)

  ✅ PASSED (2.8s)

─────────────────────────────────────────────
TEST: Search Functionality
─────────────────────────────────────────────
  ✓ go to https://example.com/search (0.9s)
  ✓ type "test query" in search box (0.4s)
  ✓ click search button (0.2s)
  ✗ verify page contains "results"
    Expected: page to contain "results"
    Actual: page contains "No matches found"

  ❌ FAILED (1.5s)

═════════════════════════════════════════════
SUMMARY
═════════════════════════════════════════════
  Total: 2 tests
  Passed: 1
  Failed: 1
  Pass Rate: 50%
  Duration: 4.3s
```

### JSON Report

```json
{
  "suiteName": "My Tests",
  "timestamp": "2025-01-30T12:00:00Z",
  "duration": 4300,
  "summary": {
    "total": 2,
    "passed": 1,
    "failed": 1,
    "passRate": 50
  },
  "tests": [
    {
      "name": "Login Flow",
      "passed": true,
      "duration": 2800,
      "steps": [...]
    }
  ]
}
```

---

## API Usage

```typescript
import { parseNLTestSuite, runNLTestSuite, formatNLTestReport } from 'cbrowser';

// Parse test file content
const suite = parseNLTestSuite(`
  # Test: Homepage
  go to https://example.com
  verify title contains "Example"
  click the about link
  verify url contains "/about"
`, "My Test Suite");

// Run the tests
const result = await runNLTestSuite(suite, {
  continueOnFailure: true,
  screenshotOnFailure: true,
  headless: true,
});

// Format output
console.log(formatNLTestReport(result));

// Access detailed results
for (const test of result.testResults) {
  console.log(`${test.name}: ${test.passed ? 'PASS' : 'FAIL'}`);
  for (const step of test.stepResults) {
    console.log(`  ${step.passed ? '✓' : '✗'} ${step.instruction}`);
  }
}
```

---

## Combining with Other Features

### With Flaky Detection

```bash
# Run tests multiple times to find unreliable ones
npx cbrowser flaky-check tests.txt --runs 10
```

### With AI Repair

```bash
# Automatically fix broken tests
npx cbrowser repair-tests tests.txt --auto-apply
```

### With Personas

```bash
# Run natural language tests as different personas
npx cbrowser test-suite tests.txt --persona elderly-user
```

---

## Best Practices

1. **One assertion per test** - Makes failures easy to diagnose
2. **Use descriptive test names** - `# Test: User can reset password`
3. **Add waits after navigation** - Pages need time to load
4. **Take screenshots at key points** - Helps debug failures
5. **Keep tests independent** - Don't rely on previous test state

---

## Related

- [[AI Test Repair]] - Fix broken tests automatically
- [[Flaky Test Detection]] - Find unreliable tests
- [[CLI Reference]] - All test-suite options

---

> **Copyright**: (c) 2026 WF Media (Alexandria Eden). All rights reserved.
>
> **License**: [Business Source License 1.1](https://github.com/alexandriashai/cbrowser/blob/main/LICENSE) - Converts to Apache 2.0 on February 5, 2030.
