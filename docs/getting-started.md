# Getting started with agent-voice-chat

agent-voice-chat is a self-hosted server for real-time voice conversations with AI agents. This guide takes you from a fresh clone to talking with the default agents, Bob and Alice.

## Requirements

- Node.js 22.20 or newer (the Docker image uses Node 24)
- An API key for each provider you choose. With the defaults in `.env.example` that is `OPENAI_API_KEY` and `GROQ_API_KEY`.
- A browser with microphone access

## Install and run

```bash
git clone https://github.com/nirholas/agent-voice-chat.git
cd agent-voice-chat
npm install
cp .env.example .env   # add your API key(s)
npm start
```

Open `http://localhost:3000` and start talking.

The server validates its configuration at startup and exits with a clear message if a key is missing. For example, `AI_PROVIDER=openai` needs `OPENAI_API_KEY`, `STT_PROVIDER=groq` needs `GROQ_API_KEY`, and `TTS_PROVIDER=openai` needs `OPENAI_API_KEY`. To run on a single OpenAI key, set `STT_PROVIDER=openai`. To avoid a text-to-speech key entirely, set `TTS_PROVIDER=browser`.

Check that it is up:

```bash
curl http://localhost:3000/api/health
```

Interactive API documentation is served at `http://localhost:3000/api/docs`.

## Commands

| Command | Runs |
|---|---|
| `npm start` | `node server.js` |
| `npm run dev` | `node --watch server.js` |
| `npm test` | `vitest run` |
| `npm run typecheck` | `tsc --noEmit` |
| `npm run build` | `tsc` |
| `npm run build:packages` | builds `packages/core`, `packages/react` and `packages/vue` |

## Run with Docker

```bash
docker compose up
```

See [deployment.md](./deployment.md) for production setup.

## Next steps

- [Configuration](./configuration.md) lists every environment variable.
- [Custom agents](./custom-agents.md) changes the personalities and voices.
- [Embedding](./embedding.md) adds the chat to your own website.
- [Examples](./examples.md) shows runnable snippets.
- The [README](https://github.com/nirholas/agent-voice-chat#readme) is the complete reference.
- Found a problem? [Open an issue](https://github.com/nirholas/agent-voice-chat/issues).
