## Status
Accepted

## Context
Game Y requires a secure authentication method and a flexible database. We need to identify users across microservices (users-service and gameyapi) and store evolving player data without the rigidity of traditional SQL.

## Decision
1. Authentication: JSON Web Tokens (JWT)
We will use JWT for secure authentication.
  - Flow: The users-service generates a token containing user claims (userId, username). Other services verify this token locally using a shared JWT_SECRET.
  - Security: Secrets are stored in .env files locally (git-ignored) and GitHub Secrets for production.

2. Database: MongoDB
We will use MongoDB as our primary DBMS.
  - Model: A document-oriented approach (BSON/JSON) that matches our JavaScript backend.
  - Storage: Game sessions and player profiles will be stored as self-contained documents.

## Consequences
### Positive
- Independence: Services verify users without querying a central session database.
- Agility: MongoDB’s flexible schema allows for rapid changes to game entities.
- Simplicity: Using JSON for both tokens and data storage creates a unified development experience.

### Negative
- Skill Gap: The team requires time to transition from MySQL to NoSQL patterns.
- Stateless Limits: Standard JWTs cannot be easily revoked before they expire (2h).
- Secret Risk: Security depends entirely on the protection of the JWT_SECRET.

## Verification
The flow is verified when a user logs in, plays a game, and the resulting game document in MongoDB correctly references the userId extracted from the JWT