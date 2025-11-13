Implement a new feature in an existing project using a guided TDD workflow with proper git branching and testing.

Usage: `/feature [feature description]`

Example: `/feature add real-time user presence indicators`

The feature agent will:
1. Ask clarification questions about requirements
2. Propose technical implementation approach
3. Plan implementation tasks (using todo list)
4. Pull latest changes and create feature branch
5. Create tests BEFORE implementation (TDD)
6. Implement each component with test validation
7. Run E2E and integration tests
8. Commit changes with proper messages
9. Push feature branch to remote

Best for:
- Adding new pages or components
- Implementing new API endpoints
- Extending existing functionality
- Bug fixes requiring tests

Not needed for:
- Simple typo fixes
- Documentation updates
- Configuration changes
