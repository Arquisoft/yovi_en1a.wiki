## Status
Accepted

## Context
Game Y involves developers who need a shared way to describe expected system behaviour. Unit and integration tests verify internal logic but do not communicate business intent to non-technical stakeholders.

## Decision
We will use Cucumber for end-to-end testing.

- Scenarios are written in Given / When / Then.
- Scenarios cover critical journeys: registration, login, and game session attribution via gameyapi.
- Tests run in CI against staging after integration tests pass.

## Alternatives
- **Plain code-based E2E tests (e.g. Jest + supertest)**: Effective but not readable by non-developers.
- **Postman / Newman**: Good for smoke tests but lacks business-readable scenario definition.
- **Robot Framework**: Steeper learning curve for teams already on JavaScript tooling.

## Consequences

### Positive
- Gherkin scenarios are readable by all stakeholders, not just developers.
- Feature files serve as living, version-controlled documentation.
- Cross-service regressions are caught before reaching production.

### Negative
- Feature files and step definitions must be kept in sync with API changes.
- E2E runs are slow and require a running environment — not suitable for fast local feedback.
- Poorly written scenarios (testing implementation instead of behaviour) undermine readability.

## Verification
Verification is successful when a Gherkin scenario describes the full login-and-play flow in plain language, executes successfully against staging, and a deliberate JWT regression causes it to fail and block the CI pipeline.