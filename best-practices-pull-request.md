# Best Practices for Pull Requests

We use [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow) as our workflow for changes.

## Description

All Pull Requests (PR) must have a clear description explaining **what** has changed and **why** the change was made. This makes it easier for others to review the code.

- **Keep PRs small:** Try to keep changes as small and focused as possible while still delivering value. Large changes are harder to review and increase the risk of errors.
- **Semantic commits:** We encourage the use of [Conventional Commits](https://www.conventionalcommits.org/) to create a clean and readable history.
- **Unit Tests:** We value high test coverage. Unit tests are crucial for maintaining code quality and preventing regressions.

## Merge Strategy

We use **Squash & Merge** to keep the main branch history clean and linear.

## Checklist before merge

- [ ] All code checks are green (lint, build, tests)
- [ ] Code is readable and purpose is clear
- [ ] No secrets are checked in
- [ ] Tests are updated/added (Unit tests are highly encouraged!)
