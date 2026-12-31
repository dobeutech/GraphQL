# Copilot Instructions

> Automatically given to GitHub Copilot for every task in this repository.
> Keep it short, factual, and current. Replace the bracketed placeholders.
> (This repo also has a CLAUDE.md with deeper project conventions.)

## What this project is

GraphQL-powered conversation network visualization (Neo4j, Qdrant,
BERTopic clustering, D3.js).

- **Languages:** JavaScript (server/client), Python (clustering service)
- **Package managers:** npm (JS), pip (Python)

## How to build, test, and lint

```bash
[server]   # e.g. cd server && npm install && npm start
[client]   # e.g. cd client && npm install && npm start
[lint]     # e.g. npm run lint
```

See CLAUDE.md for ports, service layout, and architecture details.

## Coding standards

- Follow the existing style in the file you are editing.
- Respect the DataLoader batching pattern (avoid N+1 on Neo4j/Qdrant).
- Keep public APIs documented; update docs when behavior changes.

## Things to avoid

- Do not commit secrets, tokens, or `.env` files.
- Do not edit generated files or lockfiles unless that's the task.
- Do not add dependencies without justification in the PR description.

## Pull request expectations

- Small, focused PRs. Describe what changed, why, and how it was tested.
