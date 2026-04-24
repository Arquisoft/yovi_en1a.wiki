## Status
Accepted

## Context
Game Y has a web frontend for registration, login, and gameplay. We need browser-level automation to validate that UI flows work correctly across the browsers our players use, complementing the API-level Cucumber scenarios.

## Decision
We will use Playwright for frontend UI testing.

- Tests run against Chromium, Firefox, and WebKit to catch browser-specific issues.
- Tests are written in TypeScript to stay consistent with the frontend codebase.
- Where login is not the focus of a test, the JWT is injected directly (via cookie or localStorage) to keep runs fast.

## Alternatives
- **Selenium**: More boilerplate, slower protocol, harder to set up for cross-browser CI.
- **Cypress**: Excellent developer experience but limited to Chromium-based browsers, which does not meet our cross-browser requirement.
- **Puppeteer**: Chromium-only and lower-level than Playwright with no meaningful advantage for this use case.

## Consequences

### Positive
- One test suite covers all major browser engines.
- Auto-waiting for elements reduces flakiness from timing issues.
- Built-in trace viewer and screenshots make CI failures easy to diagnose.

### Negative
- Tests require a running frontend and backend environment in CI.
- Cross-browser runs take longer than single-browser; parallelism must be tuned.
- UI tests are inherently more fragile than unit tests, especially for animated elements.

## Verification
Verification is successful when the Playwright suite completes the full registration-to-gameplay journey across Chromium, Firefox, and WebKit in CI, and a deliberate UI regression (such as a broken login button) causes the relevant test to fail and block deployment.