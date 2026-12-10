# AGENTS.md

Operating notes for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Everything here is derived from the files actually in the tree, so trust it over guesses, and update it when the facts change.

## What this repository is

A self-hosted multi-agent AI voice chat server (Node.js, Express and Socket.IO) with a REST API and an embeddable widget. LLM providers: OpenAI Realtime, OpenAI Chat, Claude, Groq. Speech-to-text: Groq or OpenAI Whisper. Text-to-speech: OpenAI, ElevenLabs, Chatterbox, Piper or the browser.

- Source: https://github.com/nirholas/agent-voice-chat
- Primary language: JavaScript (server) with TypeScript client packages
- License: proprietary, all rights reserved (see the LICENSE file). GitHub shows it as "Other".
- Runtime: Node.js 22.20 or newer (the Dockerfile uses Node 24)

## Repository layout

- `server.js`: Express and Socket.IO entry point
- `src/server/`: config validation (zod), routes, middleware
- `providers/`: LLM, speech-to-text and text-to-speech providers
- `lib/`: memory store, knowledge base, embeddings, conversation history
- `agents.config.json`: default agents (Bob and Alice)
- `packages/`: npm workspaces `core`, `react`, `vue` and `widget` (`@agent-voice-chat/*`, not published to npm)
- `public/`: browser UI served by the server
- `docs/`: documentation and the GitHub Pages site
- `tests/`: vitest suites
- `deploy/`, `Dockerfile`, `docker-compose.yml`: container and production setup

Tests live in `tests/`. Add or update a test next to the code you change.

## Setup

```bash
npm install
cp .env.example .env   # the server exits at startup if a required key is missing
```

The default `.env.example` providers need both `OPENAI_API_KEY` and `GROQ_API_KEY`. For an OpenAI-only setup set `STT_PROVIDER=openai`.

## Commands

| Task | Command |
|---|---|
| dev | `npm run dev` |
| start | `npm start` |
| build server (tsc) | `npm run build` |
| build workspace packages | `npm run build:packages` |
| test | `npm test` |
| typecheck | `npm run typecheck` |
| run with Docker | `docker compose up` |
| build image | `docker build .` |

Run the test and lint commands above before you consider a change finished. If a command fails on code you did not touch, say so in your report instead of silently skipping it.

## Conventions

- This is a monorepo (`workspaces` in `package.json`); run scripts from the root unless a package README says otherwise.
- TypeScript runs in strict mode; do not loosen `tsconfig.json` to make an error go away.
- `.env` files are gitignored; never commit credentials, and read configuration from environment variables.
- Commit messages follow Conventional Commits (`type(scope): summary`), matching the existing history.
- Read `CONTRIBUTING.md` before opening a pull request.
- User-visible changes get an entry in `CHANGELOG.md`.
- `CLAUDE.md` holds additional, more detailed operating rules; it takes precedence where the two overlap.
- Read the surrounding code before adding to it, and match its naming, file organisation and error-handling style.
- Keep `README.md` accurate: if a change alters behaviour, commands or configuration, update the docs in the same commit.
- Do not leave TODO comments, stub functions, placeholder data or commented-out code behind. Finish what you start or leave it out.
- Small, focused commits with a subject line that describes the change, not the act of committing.

## Where to raise things

- Bugs and feature requests: https://github.com/nirholas/agent-voice-chat/issues
- Questions and ideas: https://github.com/nirholas/agent-voice-chat/discussions
- Security issues: report privately at https://github.com/nirholas/agent-voice-chat/security/advisories/new, never in a public issue.
