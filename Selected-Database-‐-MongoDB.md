## Why MongoDB

We chose MongoDB as the persistence layer for the users service for several reasons that align well with the nature of the project.

First, its document-oriented model is a natural fit for our data. Game states, move histories and player statistics are all hierarchical, variable-length structures that map directly to JSON documents — something that would require multiple joined tables in a relational database but is a single document in MongoDB.

Second, MongoDB integrates seamlessly with our Node.js/Express stack through Mongoose, keeping the development experience consistent and reducing boilerplate.

Third, only the users service connects to MongoDB, which was a deliberate architectural decision. Gamey manages game state in memory during a match — which is sufficient for a pure game engine — and reports the result to the users service once the game ends. This keeps data ownership clear and avoids two services competing to write to the same database.

Finally, from a practical standpoint, MongoDB is a widely used technology in the industry and relevant for the careers of the team members, which also influenced the decision.