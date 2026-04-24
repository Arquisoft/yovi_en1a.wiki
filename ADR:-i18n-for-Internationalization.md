## Status
Accepted

## Context
Game Y targets players across different regions. Hardcoded strings make it expensive to add languages later; establishing a structured approach now avoids a costly retrofit.

## Decision
We will use an i18n library as the standard internationalization solution across Game Y.

- All user-facing strings are stored in locale-specific JSON files (e.g. `en.json`, `es.json`).
- Code references translation keys; the library resolves them to the correct string at runtime.
- English (`en`) is the fallback locale when a key is missing in another language's file.
- For the API, locale is determined from the `Accept-Language` header. On the frontend, it follows browser settings with an optional player override.

## Alternatives
- **Hardcoded strings**: Simple to start but every new language requires touching all source files.
- **Custom translation utility**: Duplicates effort already solved by mature libraries and adds ongoing maintenance.
- **Separate builds per locale**: Bloats the CI/CD pipeline and makes adding a language a release-blocking task.

## Consequences

### Positive
- Adding a new language only requires a new locale file — no application logic changes.
- Translators can work on locale files independently of developers.
- One library handles all locale concerns consistently.

### Negative
- Existing hardcoded strings must be extracted upfront.
- Incomplete locale files may show English fallback strings mid-game.
- Teams must maintain a consistent key naming convention.

## Verification
Verification is successful when switching locale (via header or user preference) renders all user-facing strings in the correct language, and missing keys fall back to English without errors or raw key names appearing in the UI.