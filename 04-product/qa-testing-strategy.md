# QA & Testing Strategy

**Popcorn Media Platform - Comprehensive Quality Assurance Plan**

This document outlines the testing strategy, tools, processes, and quality standards for the Popcorn Media platform to ensure reliability, performance, and excellent user experience.

---

## Table of Contents

1. [Overview](#overview)
2. [Testing Pyramid](#testing-pyramid)
3. [Unit Testing](#unit-testing)
4. [Integration Testing](#integration-testing)
5. [End-to-End Testing](#end-to-end-testing)
6. [Performance Testing](#performance-testing)
7. [Accessibility Testing](#accessibility-testing)
8. [Security Testing](#security-testing)
9. [Browser & Device Compatibility](#browser--device-compatibility)
10. [Continuous Integration](#continuous-integration)
11. [Bug Reporting & Tracking](#bug-reporting--tracking)
12. [Release Process](#release-process)

---

## Overview

### Quality Goals

**Reliability:**
- 99.9% uptime SLA (less than 8.76 hours downtime per year)
- Zero critical bugs in production
- Mean time to resolution (MTTR) < 4 hours for P0 issues

**Performance:**
- Page load time < 2 seconds on 3G
- Lighthouse Performance score > 90
- API response time < 200ms (p95)

**User Experience:**
- Lighthouse Accessibility score > 95
- Net Promoter Score (NPS) > 50
- Customer satisfaction (CSAT) > 85%

---

## Testing Pyramid

Our testing strategy follows the testing pyramid model:

```
           /\
          /  \
         / E2E \      <-- 10% (Playwright)
        /______\
       /        \
      / Integr. \    <-- 30% (Jest + API tests)
     /__________\
    /            \
   / Unit Tests  \   <-- 60% (Jest + React Testing Library)
  /______________\
```

**Rationale:**
- **Unit Tests (60%):** Fast, isolated, easy to debug
- **Integration Tests (30%):** Test component/API interactions
- **E2E Tests (10%):** Test critical user flows, slow but high confidence

---

## Unit Testing

### Tools

- **Jest:** Test runner and assertion library
- **React Testing Library:** UI component testing
- **@testing-library/user-event:** Simulate user interactions

### What to Test

**Components:**
- Renders correctly with props
- Handles user interactions (click, type, submit)
- Displays error states
- Conditional rendering logic

**Utilities:**
- Pure functions (input → output)
- Data transformations
- Validation logic

**Example:**
```typescript
// lib/tenant.test.ts
import { getTenantUrl } from './tenant';

describe('getTenantUrl', () => {
  it('should generate path-based URL for standard tenant', () => {
    const tenant = { subdomain: 'cooleysbuds', customDomain: null };
    expect(getTenantUrl(tenant)).toBe('https://budstack.to/store/cooleysbuds');
  });
  
  it('should use custom domain if provided', () => {
    const tenant = { subdomain: 'cooleysbuds', customDomain: 'cooleysbuds.com' };
    expect(getTenantUrl(tenant)).toBe('https://cooleysbuds.com');
  });
});
```

### Coverage Goals

- **Overall Coverage:** > 80%
- **Critical Paths:** 100% (authentication, payment, order submission)
- **New Code:** 100% (enforced in CI)

**Run Tests:**
```bash
yarn test                  # Run all tests
yarn test --watch          # Watch mode
yarn test --coverage       # Generate coverage report
```

---

## Integration Testing

### API Route Testing

Test API endpoints with real database interactions (use test database).

**Setup:**
```typescript
// tests/setup.ts
import { PrismaClient } from '@prisma/client';

const prisma = new PrismaClient({
  datasources: { db: { url: process.env.TEST_DATABASE_URL } }
});

beforeAll(async () => {
  await prisma.$connect();
});

afterAll(async () => {
  await prisma.$disconnect();
});

beforeEach(async () => {
  await prisma.auditLog.deleteMany();
  await prisma.order.deleteMany();
  await prisma.user.deleteMany();
  await prisma.tenant.deleteMany();
});
```

**Example Test:**
```typescript
// app/api/onboarding/route.test.ts
import { POST } from './route';
import { NextRequest } from 'next/server';

describe('POST /api/onboarding', () => {
  it('should create new tenant and user', async () => {
    const request = new NextRequest('http://localhost:3000/api/onboarding', {
      method: 'POST',
      body: JSON.stringify({
        businessName: 'Test Dispensary',
        email: 'admin@test.com',
        password: 'SecurePass123!',
        subdomain: 'test',
        nftTokenId: '12345',
        country: 'Portugal'
      })
    });
    
    const response = await POST(request);
    const data = await response.json();
    
    expect(response.status).toBe(201);
    expect(data.success).toBe(true);
    expect(data.data.tenant.subdomain).toBe('test');
  });
  
  it('should return 409 if subdomain already exists', async () => {
    // Create tenant first
    await prisma.tenant.create({
      data: {
        businessName: 'Existing',
        subdomain: 'test',
        nftTokenId: '11111',
        country: 'Portugal'
      }
    });
    
    const request = new NextRequest('http://localhost:3000/api/onboarding', {
      method: 'POST',
      body: JSON.stringify({
        businessName: 'New Dispensary',
        email: 'admin@new.com',
        password: 'SecurePass123!',
        subdomain: 'test', // Duplicate
        nftTokenId: '22222',
        country: 'Portugal'
      })
    });
    
    const response = await POST(request);
    
    expect(response.status).toBe(409);
  });
});
```

---

## End-to-End Testing

### Tool: Playwright

Playwright provides cross-browser E2E testing with excellent debugging tools.

**Setup:**
```bash
yarn add -D @playwright/test
npx playwright install chromium firefox webkit
```

**Configuration:**
```typescript
// playwright.config.ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  testDir: './tests',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: 'html',
  use: {
    baseURL: 'http://localhost:3000',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure'
  },
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'firefox', use: { ...devices['Desktop Firefox'] } },
    { name: 'webkit', use: { ...devices['Desktop Safari'] } }
  ],
  webServer: {
    command: 'yarn dev',
    url: 'http://localhost:3000',
    reuseExistingServer: !process.env.CI
  }
});
```

### Critical User Flows

**1. Tenant Onboarding**
```typescript
// tests/onboarding.spec.ts
import { test, expect } from '@playwright/test';

test('should complete full onboarding flow', async ({ page }) => {
  await page.goto('/onboarding');
  
  // Step 1: Business Info
  await page.fill('input[name="businessName"]', 'Cooley\'s Buds');
  await page.fill('input[name="email"]', 'admin@cooleysbuds.com');
  await page.fill('input[name="password"]', 'SecurePass123!');
  await page.fill('input[name="subdomain"]', 'cooleysbuds');
  await page.fill('input[name="nftTokenId"]', '12345');
  await page.selectOption('select[name="country"]', 'Portugal');
  await page.click('button[type="submit"]');
  
  // Verify redirect to dashboard
  await expect(page).toHaveURL('/tenant-admin');
  await expect(page.locator('h1')).toContainText('Dashboard');
});
```

**2. Consultation Submission**
```typescript
// tests/consultation.spec.ts
test('should submit consultation form', async ({ page }) => {
  await page.goto('/store/cooleysbuds/consultation');
  
  // Step 1: Contact Details
  await page.fill('input[name="fullName"]', 'Jane Smith');
  await page.fill('input[name="email"]', 'jane@example.com');
  await page.fill('input[name="phone"]', '+351912345678');
  await page.fill('input[name="dateOfBirth"]', '1985-06-15');
  await page.click('button:has-text("Next")');
  
  // Step 2: Address
  await page.fill('input[name="street"]', 'Rua das Flores 123');
  await page.fill('input[name="city"]', 'Lisbon');
  await page.fill('input[name="postalCode"]', '1200-001');
  await page.selectOption('select[name="country"]', 'Portugal');
  await page.click('button:has-text("Next")');
  
  // Step 3: Medical Conditions
  await page.check('input[value="chronic_pain"]');
  await page.check('input[value="anxiety"]');
  await page.click('button:has-text("Next")');
  
  // Step 4: Medical History (Part 1)
  await page.fill('textarea[name="medications"]', 'Ibuprofen 200mg daily');
  await page.fill('textarea[name="allergies"]', 'Penicillin');
  await page.check('input[name="previousCannabisUse"]');
  await page.click('button:has-text("Next")');
  
  // Step 5: Medical History (Part 2)
  await page.fill('input[name="doctorName"]', 'Dr. Carlos Silva');
  await page.fill('input[name="doctorPhone"]', '+351213456789');
  await page.click('button:has-text("Submit")');
  
  // Verify success page
  await expect(page).toHaveURL('/store/cooleysbuds/consultation/success');
  await expect(page.locator('h1')).toContainText('Success');
});
```

**3. User Authentication**
```typescript
// tests/auth.spec.ts
test('should login successfully', async ({ page }) => {
  await page.goto('/auth/login');
  
  await page.fill('input[name="email"]', 'admin@cooleysbuds.com');
  await page.fill('input[name="password"]', 'admin123');
  await page.click('button[type="submit"]');
  
  // Verify redirect to dashboard
  await expect(page).toHaveURL('/tenant-admin');
});

test('should show error for invalid credentials', async ({ page }) => {
  await page.goto('/auth/login');
  
  await page.fill('input[name="email"]', 'admin@cooleysbuds.com');
  await page.fill('input[name="password"]', 'wrongpassword');
  await page.click('button[type="submit"]');
  
  // Verify error message
  await expect(page.locator('text=Invalid credentials')).toBeVisible();
});
```

**Run E2E Tests:**
```bash
npx playwright test                # Run all tests
npx playwright test --headed       # Run in headed mode (see browser)
npx playwright test --debug        # Debug mode (step through tests)
npx playwright show-report         # View HTML report
```

---

## Performance Testing

### Tools

- **Lighthouse CI:** Automated Lighthouse audits in CI/CD
- **k6:** Load testing tool for API stress testing
- **Vercel Analytics:** Real user monitoring (RUM)

### Lighthouse CI Setup

```bash
yarn add -D @lhci/cli

# .lighthouserc.json
{
  "ci": {
    "collect": {
      "url": ["http://localhost:3000", "http://localhost:3000/store/cooleysbuds"],
      "numberOfRuns": 3
    },
    "assert": {
      "assertions": {
        "performance": ["error", { "minScore": 0.9 }],
        "accessibility": ["error", { "minScore": 0.95 }],
        "best-practices": ["error", { "minScore": 0.9 }],
        "seo": ["error", { "minScore": 0.9 }]
      }
    },
    "upload": {
      "target": "temporary-public-storage"
    }
  }
}
```

**Run Lighthouse:**
```bash
yarn lhci autorun
```

---

### API Load Testing with k6

Test API endpoints under load to identify bottlenecks.

**Example:**
```javascript
// load-test.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export let options = {
  stages: [
    { duration: '2m', target: 100 }, // Ramp up to 100 users
    { duration: '5m', target: 100 }, // Stay at 100 users for 5 minutes
    { duration: '2m', target: 0 },   // Ramp down to 0 users
  ],
};

export default function () {
  let res = http.get('https://budstack.to/api/store/products?tenantId=cooleysbuds');
  
  check(res, {
    'status is 200': (r) => r.status === 200,
    'response time < 200ms': (r) => r.timings.duration < 200,
  });
  
  sleep(1);
}
```

**Run Load Test:**
```bash
k6 run load-test.js
```

**Performance Benchmarks:**
- **p50 (median):** < 100ms
- **p95:** < 200ms
- **p99:** < 500ms
- **Throughput:** > 100 requests/second

---

## Accessibility Testing

### Tools

- **axe DevTools:** Browser extension for manual testing
- **jest-axe:** Automated accessibility testing in Jest
- **WAVE:** Web accessibility evaluation tool

### Automated Testing with jest-axe

```typescript
// components/Button.test.tsx
import { render } from '@testing-library/react';
import { axe, toHaveNoViolations } from 'jest-axe';
import Button from './Button';

expect.extend(toHaveNoViolations);

test('Button should have no accessibility violations', async () => {
  const { container } = render(<Button>Click me</Button>);
  const results = await axe(container);
  expect(results).toHaveNoViolations();
});
```

### Manual Testing Checklist

- [ ] Keyboard navigation works (Tab, Enter, Escape keys)
- [ ] Focus indicators are visible
- [ ] Screen reader announces content correctly (test with NVDA or VoiceOver)
- [ ] Color contrast meets WCAG AA (4.5:1 for normal text)
- [ ] Images have descriptive alt text
- [ ] Form labels are associated with inputs
- [ ] Error messages are announced by screen readers

---

## Security Testing

### Tools

- **Snyk:** Dependency vulnerability scanning
- **npm audit:** Built-in vulnerability checker
- **OWASP ZAP:** Penetration testing

### Dependency Scanning

```bash
# Check for vulnerabilities
yarn audit

# Fix vulnerabilities automatically
yarn audit fix

# Snyk scan
npx snyk test
```

### Security Checklist

**Authentication:**
- [ ] Passwords hashed with bcrypt (10+ salt rounds)
- [ ] Session tokens are HttpOnly and Secure
- [ ] JWT tokens expire after 30 days
- [ ] No sensitive data in JWT payload

**API Security:**
- [ ] All admin routes require authentication
- [ ] Tenant isolation enforced (users can only access their own data)
- [ ] Input validation on all API endpoints (Zod schemas)
- [ ] Rate limiting to prevent abuse (100 req/min per IP)

**Data Protection:**
- [ ] HTTPS enforced (TLS 1.3)
- [ ] Database credentials stored in environment variables
- [ ] S3 buckets are private (no public read access)
- [ ] User PII is encrypted at rest

---

## Browser & Device Compatibility

### Supported Browsers

| Browser | Minimum Version | Market Share |
|---------|-----------------|--------------|
| Chrome | 90+ | 65% |
| Firefox | 88+ | 8% |
| Safari | 14+ | 20% |
| Edge | 90+ | 5% |

**Unsupported:** Internet Explorer (deprecated by Microsoft)

### Device Testing Matrix

**Desktop:**
- Windows 10/11 (Chrome, Firefox, Edge)
- macOS (Safari, Chrome)
- Linux (Chrome, Firefox)

**Mobile:**
- iOS 14+ (Safari, Chrome)
- Android 10+ (Chrome, Samsung Internet)

**Tablets:**
- iPad (Safari)
- Android tablets (Chrome)

### Testing Tools

- **BrowserStack:** Cross-browser testing platform
- **Percy:** Visual regression testing
- **Responsive Design Mode:** Built-in browser dev tools

---

## Continuous Integration

### GitHub Actions Workflow

```yaml
# .github/workflows/test.yml
name: Test

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      
      - name: Install dependencies
        run: yarn install
      
      - name: Run unit tests
        run: yarn test --coverage
      
      - name: Run E2E tests
        run: npx playwright test
      
      - name: Upload test results
        uses: actions/upload-artifact@v3
        if: always()
        with:
          name: playwright-report
          path: playwright-report/
      
      - name: Lighthouse CI
        run: |
          yarn lhci autorun
      
      - name: Security audit
        run: yarn audit
```

### Pre-Commit Hooks (Husky)

```json
// package.json
{
  "husky": {
    "hooks": {
      "pre-commit": "lint-staged",
      "pre-push": "yarn test"
    }
  },
  "lint-staged": {
    "*.{ts,tsx}": ["eslint --fix", "prettier --write"],
    "*.{css,md,json}": ["prettier --write"]
  }
}
```

---

## Bug Reporting & Tracking

### Bug Severity Levels

**P0 (Critical):**
- Production outage (site down, API unavailable)
- Data loss or corruption
- Security vulnerability
- **SLA:** Fix within 4 hours

**P1 (High):**
- Core feature broken (authentication, checkout, consultation submission)
- Significant performance degradation
- **SLA:** Fix within 24 hours

**P2 (Medium):**
- Non-critical feature broken (analytics chart, webhook delivery log)
- UI/UX issues
- **SLA:** Fix within 1 week

**P3 (Low):**
- Minor UI glitches
- Enhancement requests
- **SLA:** Fix in next sprint

### Bug Report Template

```markdown
### Description
Brief summary of the bug.

### Steps to Reproduce
1. Go to /onboarding
2. Fill out form
3. Click submit
4. See error

### Expected Behavior
What should happen?

### Actual Behavior
What actually happens?

### Environment
- Browser: Chrome 120
- OS: Windows 11
- Device: Desktop
- URL: https://budstack.to/onboarding

### Screenshots/Videos
Attach screenshots or Loom video.

### Severity
P1 - High
```

---

## Release Process

### Release Cadence

- **Major Releases (vX.0.0):** Quarterly (breaking changes, new templates)
- **Minor Releases (v1.X.0):** Monthly (new features, non-breaking)
- **Patch Releases (v1.0.X):** As needed (bug fixes, security patches)

### Pre-Release Checklist

- [ ] All tests passing (unit, integration, E2E)
- [ ] Lighthouse scores > 90 (performance, accessibility, SEO)
- [ ] No security vulnerabilities (`yarn audit`)
- [ ] Database migrations tested on staging
- [ ] Feature flags configured (if applicable)
- [ ] Release notes written
- [ ] Customer-facing docs updated

### Deployment Process

**1. Staging Deployment (Tuesday)**
```bash
git push origin develop
# Vercel auto-deploys to staging.budstack.to
```

**2. Smoke Testing (Tuesday afternoon)**
- Test critical flows (onboarding, consultation, branding update)
- Verify no regressions

**3. Production Deployment (Wednesday)**
```bash
git tag v1.2.0
git push origin main --tags
# Vercel auto-deploys to budstack.to
```

**4. Post-Deployment Monitoring (Wednesday-Thursday)**
- Monitor error rates (Sentry)
- Check API latency (Vercel Analytics)
- Review customer support tickets

**5. Rollback Plan**
If critical issues detected:
```bash
vercel rollback budstack.to
```

---

### Release Notes Template

```markdown
# Popcorn Media v1.2.0 - January 2025

## 🎉 New Features
- **Onboarding Redesign:** Streamlined 5-step flow with visual template preview
- **Custom Domain Automation:** One-click SSL and DNS configuration

## 🐛 Bug Fixes
- Fixed hero image not updating when switching templates
- Resolved navigation header visibility on light backgrounds
- Corrected product filtering bug on /products page

## 🚀 Improvements
- Reduced page load time by 30% (image optimization)
- Improved mobile navigation menu animations
- Added loading skeletons for better perceived performance

## 🔧 Technical
- Upgraded Next.js to 14.2.28
- Added database indexes for faster analytics queries
- Implemented Redis caching for product catalog

## 📝 Documentation
- Updated Template Design Guide with new color system
- Added API examples for webhook integration
```

---

**Document Version:** 1.0  
**Last Updated:** December 2024  
**Next Review:** March 2025
