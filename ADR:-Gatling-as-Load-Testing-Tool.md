# ADR: Gatling as Load Testing Tool

## Status
Accepted

## Context
Game Y needs confidence that the users and gamey service can handle concurrent players without performance degradation. We need load tests covering realistic flows that cross both services.

## Decision
We will use Gatling for load testing.

- Simulations are written in Scala/Java DSL and stored in a `gatling-simulations/` module.
- Tests run in CI against staging, not on every pull request.
- The pipeline fails if p95 response time or error rate exceeds agreed thresholds.
- HTML reports are generated automatically after each run.

## Alternatives
- **JMeter**: XML-based test plans are hard to version-control and review in pull requests.
- **k6**: Good scripting model but the team has stronger JVM expertise and Gatling's reports are richer out of the box.
- **Artillery**: Too limited for complex, stateful user scenarios.

## Consequences

### Positive
- Simulations live in version control and are reviewable like any source file.
- Gatling's DSL handles stateful flows (signup → gameplay) naturally.
- HTML reports require no additional tooling.

### Negative
- Developers unfamiliar with Scala/Java need ramp-up time.
- A staging environment mirroring production is required for meaningful results.
- Simulations must be updated whenever API contracts change.

## Verification
Verification is successful when a simulation covering the full login-to-gameplay flow completes against staging, the report shows 95% success within the agreed, and the CI pipeline fails when thresholds are breached.