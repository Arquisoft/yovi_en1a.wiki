# # Set MongoDB as our DBMS
## Status
Accepted
## Context
We will need a database for the backend of the game. The system must store player data, game sessions, and other game-related entities. The data model may evolve during development.
## Alternatives
* MySQL: Relational database. We are more familiar with this DBMS.
## Decision
We will use MongoDB as our DBMS.

Unlike relational databases such as MySQL, MongoDB uses a document model (BSON/JSON-like documents). It integrates well with web applications and is well-suited for self-contained entities like players and game sessions. Its flexible schema allows easier iteration during development.
## Consequences
### Positive:
* Flexible schema makes it easier to adapt the data model.
* Good fit for JSON-based web backends.
* Simplifies storing self-contained entities.

### Negative:
* The team is less familiar with MongoDB and will need time to learn it.
* Less suited for complex relational queries compared to MySQL.