# Project conventions

## Commands

- Install: `npm install`
- Test: `npm test`
- Lint / format: `npx prettier --check .`

## Rules for Claude

- Run the test command before saying a change is done.
- Never edit `.env` files, credentials, or anything under `secrets/`.
- Keep commits small and focused. Ask before committing or pushing.
- Prefer existing patterns in the codebase over new abstractions.
- When unsure about a requirement, ask instead of guessing.
