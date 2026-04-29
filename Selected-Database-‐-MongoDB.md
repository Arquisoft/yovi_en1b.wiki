## Status: Accepted

## Context:
The project needed a persistence layer for the users service to store player accounts, game history and statistics. Given our Node.js/Express backend and the nature of the data, hierarchical, variable-length structures like game states and move histories, we had to choose between a relational and a document-oriented database.

## Decision:
We chose MongoDB as our database. Its document-oriented model is a natural fit for our data, as game states, move histories and player statistics map directly to JSON documents, something that would require multiple joined tables in a relational database but is a single document in MongoDB. MongoDB also integrates seamlessly with our Node.js/Express stack through Mongoose, keeping the development experience consistent. Additionally, MongoDB is a widely used technology in the industry and relevant for the careers of the team members, which also influenced the decision in order to learn more of it.
Only the users service connects to MongoDB, which was a deliberate architectural decision. Gamey manages game state in memory during a match, which is sufficient for a pure game engine, and reports the result to the users service once the game ends. This keeps data ownership clear and avoids two services competing to write to the same database.

## Consequences:
- Game states, statistics and move histories are stored as documents, avoiding complex relational joins.
- The users service is the single gateway for all persistent data, making data ownership explicit.
- Gamey remains a stateless, pure game engine with no database dependency.
- The team gains practical experience with a widely adopted NoSQL technology.