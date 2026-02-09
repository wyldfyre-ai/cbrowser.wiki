# API Reference

Programmatic usage of CBrowser in TypeScript/JavaScript.

---

## Installation

```bash
npm install cbrowser
```

---

## Quick Start

```typescript
import { CBrowser } from 'cbrowser';

const browser = new CBrowser({
  headless: true,
  persistent: true,
});

await browser.navigate('https://example.com');
await browser.smartClick('Login');
await browser.fill('email', 'user@example.com');
await browser.close();
```

---

## CBrowser Class

### Constructor

```typescript
const browser = new CBrowser(options?: CBrowserOptions);
```

**Options:**

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `headless` | `boolean` | `true` | Run without visible browser |
| `persistent` | `boolean` | `false` | Keep context between calls |
| `browser` | `string` | `'chromium'` | Browser engine |
| `timeout` | `number` | `30000` | Default timeout (ms) |
| `viewport` | `object` | - | `{ width, height }` |
| `device` | `string` | - | Device to emulate |

### navigate(url)

```typescript
const result = await browser.navigate(url: string): Promise<NavigationResult>;
```

**Returns:**
```typescript
interface NavigationResult {
  url: string;
  title: string;
  screenshot: string;  // Base64 or file path
  loadTime: number;
  errors: string[];
  warnings: string[];
}
```

### smartClick(selector, options?)

```typescript
const result = await browser.smartClick(
  selector: string,
  options?: SmartClickOptions
): Promise<ClickResult>;
```

**Options:**
```typescript
interface SmartClickOptions {
  maxRetries?: number;  // Default: 3
  force?: boolean;      // Bypass safety
}
```

**Returns:**
```typescript
interface ClickResult {
  success: boolean;
  finalSelector: string;  // The selector that worked
  attempts: Array<{
    selector: string;
    success: boolean;
    error?: string;
  }>;
  aiSuggestion?: string;  // If all attempts failed
}
```

### fill(selector, value)

```typescript
await browser.fill(selector: string, value: string): Promise<void>;
```

### assert(assertion)

```typescript
const result = await browser.assert(assertion: string): Promise<AssertionResult>;
```

**Returns:**
```typescript
interface AssertionResult {
  passed: boolean;
  message: string;
  expected: string;
  actual: string;
}
```

### screenshot(options?)

```typescript
const result = await browser.screenshot(options?: ScreenshotOptions): Promise<string>;
```

**Options:**
```typescript
interface ScreenshotOptions {
  path?: string;      // File path
  fullPage?: boolean; // Capture full page
  element?: string;   // Capture element only
}
```

### extract(what)

```typescript
const result = await browser.extract(what: string): Promise<ExtractResult>;
```

**Returns:**
```typescript
interface ExtractResult {
  data: unknown;
  screenshot: string;
}
```

### close()

```typescript
await browser.close(): Promise<void>;
```

---

## Test Suite Functions

### parseNLTestSuite(content, name)

Parse natural language test content.

```typescript
import { parseNLTestSuite } from 'cbrowser';

const suite = parseNLTestSuite(
  content: string,
  name: string
): NLTestSuite;
```

**Returns:**
```typescript
interface NLTestSuite {
  name: string;
  tests: NLTestCase[];
}

interface NLTestCase {
  name: string;
  steps: NLTestStep[];
}

interface NLTestStep {
  instruction: string;
  type: 'navigate' | 'click' | 'fill' | 'assert' | 'wait' | 'screenshot';
  args: Record<string, string>;
}
```

### runNLTestSuite(suite, options?)

```typescript
import { runNLTestSuite } from 'cbrowser';

const result = await runNLTestSuite(
  suite: NLTestSuite,
  options?: NLTestOptions
): Promise<NLTestSuiteResult>;
```

**Options:**
```typescript
interface NLTestOptions {
  continueOnFailure?: boolean;
  screenshotOnFailure?: boolean;
  headless?: boolean;
  timeout?: number;
}
```

**Returns:**
```typescript
interface NLTestSuiteResult {
  suiteName: string;
  timestamp: string;
  duration: number;
  summary: {
    total: number;
    passed: number;
    failed: number;
    passRate: number;
  };
  testResults: NLTestResult[];
}
```

### formatNLTestReport(result)

```typescript
import { formatNLTestReport } from 'cbrowser';

const report = formatNLTestReport(result: NLTestSuiteResult): string;
```

---

## Test Repair Functions

### repairTestSuite(suite, options?)

```typescript
import { repairTestSuite } from 'cbrowser';

const result = await repairTestSuite(
  suite: NLTestSuite,
  options?: RepairOptions
): Promise<RepairResult>;
```

**Options:**
```typescript
interface RepairOptions {
  autoApply?: boolean;
  verifyRepairs?: boolean;
  headless?: boolean;
}
```

**Returns:**
```typescript
interface RepairResult {
  testResults: TestRepairResult[];
  summary: {
    totalFailed: number;
    repaired: number;
    repairSuccessRate: number;
  };
}
```

### formatRepairReport(result)

```typescript
import { formatRepairReport } from 'cbrowser';

const report = formatRepairReport(result: RepairResult): string;
```

### exportRepairedTest(testResult)

```typescript
import { exportRepairedTest } from 'cbrowser';

const testContent = exportRepairedTest(result: TestRepairResult): string;
```

---

## Flaky Detection Functions

### detectFlakyTests(suite, options?)

```typescript
import { detectFlakyTests } from 'cbrowser';

const result = await detectFlakyTests(
  suite: NLTestSuite,
  options?: FlakyTestOptions
): Promise<FlakyTestSuiteResult>;
```

**Options:**
```typescript
interface FlakyTestOptions {
  runs?: number;              // Default: 5
  flakinessThreshold?: number; // Default: 20
  delayBetweenRuns?: number;  // Default: 500
  headless?: boolean;
}
```

**Returns:**
```typescript
interface FlakyTestSuiteResult {
  suiteName: string;
  timestamp: string;
  duration: number;
  runsPerTest: number;
  testAnalyses: FlakyTestAnalysis[];
  summary: {
    totalTests: number;
    stablePassTests: number;
    stableFailTests: number;
    flakyTests: number;
    mostFlakyTest?: string;
    mostFlakyStep?: string;
    overallFlakinessScore: number;
  };
}

interface FlakyTestAnalysis {
  testName: string;
  totalRuns: number;
  passCount: number;
  failCount: number;
  flakinessScore: number;
  isFlaky: boolean;
  classification: 'stable_pass' | 'stable_fail' | 'flaky' | 'mostly_pass' | 'mostly_fail';
  stepAnalysis: FlakyStepAnalysis[];
  avgDuration: number;
  durationVariance: number;
}
```

### formatFlakyTestReport(result)

```typescript
import { formatFlakyTestReport } from 'cbrowser';

const report = formatFlakyTestReport(result: FlakyTestSuiteResult): string;
```

---

## Persona Functions

### runPersonaJourney(options)

```typescript
import { runPersonaJourney } from 'cbrowser';

const result = await runPersonaJourney(options: JourneyOptions): Promise<JourneyResult>;
```

**Options:**
```typescript
interface JourneyOptions {
  persona: string;
  startUrl: string;
  goal: string;
  maxSteps?: number;
  headless?: boolean;
}
```

### comparePersonas(options)

```typescript
import { comparePersonas } from 'cbrowser';

const result = await comparePersonas(options: CompareOptions): Promise<ComparisonResult>;
```

**Options:**
```typescript
interface CompareOptions {
  startUrl: string;
  goal: string;
  personas: string[];
  headless?: boolean;
}
```

---

## Session Functions

### saveSession(name, options?)

```typescript
await browser.saveSession(name: string, options?: SessionOptions): Promise<void>;
```

### loadSession(name)

```typescript
await browser.loadSession(name: string): Promise<void>;
```

### listSessions()

```typescript
const sessions = await browser.listSessions(): Promise<string[]>;
```

---

## Self-Healing Functions

### getSelectorCacheStats()

```typescript
const stats = browser.getSelectorCacheStats(): SelectorCacheStats;
```

**Returns:**
```typescript
interface SelectorCacheStats {
  totalEntries: number;
  totalSuccesses: number;
  topDomains: Array<{ domain: string; count: number }>;
}
```

### clearSelectorCache()

```typescript
browser.clearSelectorCache(): void;
```

---

## Complete Example

```typescript
import {
  CBrowser,
  parseNLTestSuite,
  runNLTestSuite,
  detectFlakyTests,
  repairTestSuite,
  formatNLTestReport,
  formatFlakyTestReport,
  formatRepairReport,
} from 'cbrowser';

// Run natural language tests
const suite = parseNLTestSuite(`
  # Test: Homepage
  go to https://example.com
  verify title contains "Example"
  click "More information"
  verify url contains "iana.org"
`, "My Tests");

const testResult = await runNLTestSuite(suite, {
  continueOnFailure: true,
  screenshotOnFailure: true,
});

console.log(formatNLTestReport(testResult));

// Check for flaky tests
const flakyResult = await detectFlakyTests(suite, {
  runs: 10,
  flakinessThreshold: 25,
});

console.log(formatFlakyTestReport(flakyResult));

// Repair any broken tests
if (testResult.summary.failed > 0) {
  const repairResult = await repairTestSuite(suite, {
    autoApply: true,
    verifyRepairs: true,
  });
  console.log(formatRepairReport(repairResult));
}
```

---

## Related

- [[CLI Reference]] - Command-line usage
- [[Natural Language Tests]] - Test file format
- [[Examples]] - More code samples

---

> **Copyright**: (c) 2026 WF Media (Alexandria Eden). All rights reserved.
>
> **License**: [Business Source License 1.1](https://github.com/alexandriashai/cbrowser/blob/main/LICENSE) - Converts to Apache 2.0 on February 5, 2030.
