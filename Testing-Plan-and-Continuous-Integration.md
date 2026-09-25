## Testing Strategy

We have written tests that cover the core logic of our project. We use mocking to test the logic in isolation. For mocking and checking coverage automatically in TypeScript we are using Jest.

## Continuous integration

We have set up a CI/CD pipeline using GitHub Actions. It automatically runs our tests and lints our code on each push and opened PR. Failing tests or the linter prevents a merge.

**Pipeline steps:**
- 