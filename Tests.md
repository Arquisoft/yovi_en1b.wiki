## E2e Test



## Load Test



## Unitary Test
The project has tests in three components:
### Users Service (users/__tests__/users-service.test.js)
Built with Vitest and mongodb-memory-server (no real DB needed). Covers authentication, user profile, statistics, game creation, moves, bot play, undo, and finish. Gamey is mocked with vi.spyOn so tests run fully isolated.
bashnpm --prefix users run test:coverage
### Webapp (webapp/)
Built with Vitest. Covers the main React components and UI interactions.
bashnpm --prefix webapp test
### Gamey (gamey/src/)
Rust's built-in test framework with inline #[cfg(test)] modules colocated with the source. Covers board logic, YEN notation, coordinate validation and bot strategies.
bashcargo test
### CI
All tests run automatically on every push via GitHub Actions and report coverage to SonarCloud.



## Usability Test



## Adaptability Test
The YOVI frontend has successfully passed **WCAG 2.0 AAA** verification using the Web Accessibility tool Achecker: https://achecks.org/ . This confirms that the application meets the highest standard of web accessibility, ensuring it is usable by the broadest possible range of users, including those relying on assistive technologies.
 
<img width="1326" height="875" alt="image" src="https://github.com/user-attachments/assets/0bfd7889-3136-4fbd-984b-067321d60fd9" />
