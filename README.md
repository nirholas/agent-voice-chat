# agent-voice-chat

agent-voice-chat is a self-hosted multi-agent AI voice chat server (Node.js, Express and Socket.IO) with a REST API and an embeddable browser widget. Users speak into their mic, one or more AI agents with their own personality and voice answer in real time, and you can drop the chat onto any website with a script tag or a React or Vue component.

## Features

- **Multi-agent voice conversations** - multiple AI agents with distinct personalities in one room
- **Multiple LLM providers** - OpenAI Realtime, OpenAI Chat, Claude, Groq
- **Memory and knowledge base** - per-agent memory and document retrieval (embeddings via OpenAI by default)
- **Embeddable widget** - add voice chat to any site with one `<script>` tag
- **React & Vue components** - first-class framework support
- **Real-time voice with WebRTC** - about 200ms latency with OpenAI Realtime
- **Flexible audio pipeline** - STT + LLM + TTS for non-realtime providers
- **Customizable agents** - define personality, voice, avatar, and theme per agent
- **Room-based isolation** - multi-tenancy with independent conversation state
- **Full REST API** - manage agents, rooms, and messages programmatically

## Quick Start

### Option 1: Self-host the server

```bash
git clone https://github.com/nirholas/agent-voice-chat.git
cd agent-voice-chat
npm install
cp .env.example .env   # add your API key(s)
npm start
```

Open `http://localhost:3000` and start talking. Use Node.js 22.20 or newer (the Docker image uses Node 24).

The server validates your keys at startup and exits if one is missing. With the defaults in `.env.example` (`AI_PROVIDER=openai`, `STT_PROVIDER=groq`, `TTS_PROVIDER=openai`) you need both `OPENAI_API_KEY` and `GROQ_API_KEY`. To run on an OpenAI key alone, set `STT_PROVIDER=openai` as well.

Health check: `curl http://localhost:3000/api/health`. Interactive API docs are at `/api/docs`.

### Option 2: Embed anywhere (no framework needed)

The widget is not on npm, so build it from this repo and host the bundle
yourself:

```bash
cd packages/widget && npm install && npm run build
# copy packages/widget/dist/agent-voice-chat.min.js next to your site's assets
```

The IIFE bundle expects Socket.IO's client to be loaded as the global `io` (see [Embedding Widget](docs/embedding.md)).

```html
<script
  src="/assets/agent-voice-chat.min.js"
  data-server="https://your-server.com"
  data-agent="bob"
></script>
```

A floating voice chat button appears on your page. That's it.

### Option 3: React

`@agent-voice-chat/react` is not published to npm. Install it from a clone
(`npm install /path/to/agent-voice-chat/packages/react`) or work inside this
repo's workspaces, then:

```tsx
import { VoiceChat } from '@agent-voice-chat/react';

function App() {
  return <VoiceChat server="https://your-server.com" agent="bob" />;
}
```

### Option 4: Vue

`@agent-voice-chat/vue` is likewise not published; install it from a clone the
same way.

```vue
<template>
  <VoiceChat server="https://your-server.com" agent="bob" />
</template>

<script setup>
import { VoiceChat } from '@agent-voice-chat/vue';
</script>
```

## Provider Comparison

| Provider | Type | Latency | Quality | Cost | Voice |
|----------|------|---------|---------|------|-------|
| OpenAI Realtime | WebRTC | ~200ms | Excellent | $$$$ | Native (built-in) |
| OpenAI Chat + TTS | Socket | ~800ms | Great | $$ | OpenAI TTS |
| Claude + TTS | Socket | ~900ms | Great | $$ | OpenAI / ElevenLabs / self-hosted |
| Groq + TTS | Socket | ~400ms | Good | $ | OpenAI / ElevenLabs / self-hosted |

**WebRTC** providers stream audio directly between browser and API - lowest latency.
**Socket** providers use a server-side pipeline: STT → LLM → TTS - more flexible, supports any LLM.

## How It Works

```
User speaks → Mic capture → Voice Activity Detection
  ├─ WebRTC path: audio stream ↔ OpenAI Realtime API (bidirectional)
  └─ Socket path: audio → Server STT → LLM → TTS → audio playback
```

Agents take turns via a server-managed turn queue, so multiple agents never talk over each other.

## Configuration

### Environment Variables

```bash
AI_PROVIDER=openai          # openai | openai-chat | claude | groq
OPENAI_API_KEY=sk-...       # Required for OpenAI providers and OpenAI TTS
ANTHROPIC_API_KEY=sk-ant-.. # Required for Claude provider
GROQ_API_KEY=gsk_...        # Required for Groq provider and Groq STT
ELEVENLABS_API_KEY=...      # Required when TTS_PROVIDER=elevenlabs
STT_PROVIDER=groq           # groq | openai
TTS_PROVIDER=openai         # openai | elevenlabs | chatterbox | piper | browser
```

`chatterbox` and `piper` are self-hosted TTS servers reached through `CHATTERBOX_API_URL` and `PIPER_API_URL`. Set `API_KEY` to require a Bearer token on `/api/*` and `/session/*`. See [.env.example](.env.example) for all options.

### Agent Personalities

Define agents in `agents.config.json`:

```json
{
  "agents": [
    {
      "id": "bob",
      "name": "Bob",
      "personality": "You're Bob. Energetic, funny, and quick-witted.",
      "voice": "verse",
      "theme": { "primary": "#818cf8" }
    }
  ],
  "basePrompt": "You are hanging out on a voice chat. Keep responses short and casual."
}
```

See the [Custom Agents Guide](docs/custom-agents.md) for details.

## Documentation

| Guide | Description |
|-------|-------------|
| [Getting Started](docs/getting-started.md) | Clone, configure, and run in 5 minutes |
| [Configuration](docs/configuration.md) | All env vars and `agents.config.json` schema |
| [API Reference](docs/api-reference.md) | REST API endpoints |
| [Embedding Widget](docs/embedding.md) | Add voice chat to any website |
| [React Guide](docs/react-guide.md) | React component and hook usage |
| [Vue Guide](docs/vue-guide.md) | Vue component and composable usage |
| [Custom Providers](docs/custom-providers.md) | Add a new LLM, TTS, or STT provider |
| [Custom Agents](docs/custom-agents.md) | Create agent personalities |
| [Rooms](docs/rooms.md) | Room management and multi-tenancy |
| [Deployment](docs/deployment.md) | Deploy to Railway, Render, Docker, VPS |
| [Architecture](docs/architecture.md) | System diagram, data flow, protocol spec |
| [Troubleshooting](docs/troubleshooting.md) | Common issues and fixes |

## Project Structure

```
agent-voice-chat/
├── server.js                 # Express + Socket.IO server
├── agents.config.json        # Agent personality definitions
├── agent-registry.js         # Dynamic agent management
├── room-manager.js           # Room isolation and multi-tenancy
├── providers/
│   ├── index.js              # Provider factory
│   ├── openai-realtime.js    # WebRTC provider
│   ├── openai-chat.js        # OpenAI Chat API provider
│   ├── claude.js             # Anthropic Claude provider
│   ├── groq.js               # Groq provider
│   ├── stt.js                # Speech-to-text (Groq or OpenAI Whisper)
│   ├── tts.js                # Text-to-speech (OpenAI, ElevenLabs, Chatterbox, Piper)
│   └── conversation-history.js
├── public/
│   ├── index.html            # Landing page
│   ├── voice.html            # Dynamic agent page
│   └── js/                   # Client-side audio + Socket.IO logic
└── packages/
    ├── core/                 # Framework-agnostic client
    ├── react/                # React <VoiceChat /> component
    ├── vue/                  # Vue <VoiceChat /> component
    └── widget/               # Embeddable script-tag widget
```

## FAQ

### What is agent-voice-chat?

A Node.js server that hosts voice conversations between a user and one or more AI agents. It speaks to OpenAI Realtime, OpenAI Chat, Claude or Groq, handles speech-to-text and text-to-speech, and exposes a REST API plus Socket.IO for browsers.

### How do I run it locally?

`git clone`, `npm install`, `cp .env.example .env`, add your keys, `npm start`, then open `http://localhost:3000`. See [Quick Start](#quick-start) for the keys each provider needs.

### Which API keys do I need?

`AI_PROVIDER=openai` needs `OPENAI_API_KEY`, `openai-chat` also `OPENAI_API_KEY`, `claude` needs `ANTHROPIC_API_KEY`, `groq` needs `GROQ_API_KEY`. The speech-to-text provider (`groq` or `openai`) and the text-to-speech provider (`openai` or `elevenlabs`) need their own keys too, and the server refuses to start without them.

### Can I use it without paying for text-to-speech?

Yes. Set `TTS_PROVIDER=browser` to use the browser's built-in speech synthesis, or run a self-hosted Chatterbox or Piper server and set `TTS_PROVIDER=chatterbox` or `piper`.

### How do I add the voice chat to my own website?

Build the widget in `packages/widget` and add a script tag with `data-server` and `data-agent` attributes, or use the React or Vue components in `packages/react` and `packages/vue`. None of these packages are published to npm. See [Quick Start](#quick-start) and [docs/embedding.md](docs/embedding.md).

### How do I change the agents' personalities?

Edit `agents.config.json` (the sample config defines Bob and Alice), or create agents at runtime through `POST /api/agents`. See [docs/custom-agents.md](docs/custom-agents.md).

### Can I protect the API?

Set `API_KEY` in `.env`. Every `/api/*` and `/session/*` request then needs an `Authorization: Bearer <key>` header. Rate limits are set with `RATE_LIMIT_MESSAGE`, `RATE_LIMIT_SESSION` and `RATE_LIMIT_GENERAL`.

### Does it run in Docker?

Yes. The repo has a `Dockerfile` (Node 24) and `docker-compose.yml` that mounts volumes for memory and knowledge data and checks `/api/health`. Run `docker compose up`. See [docs/deployment.md](docs/deployment.md).

### What is the license?

Proprietary, all rights reserved (see [LICENSE](LICENSE)). It is not an open-source license.

## Community

- [**GitHub Issues**](https://github.com/nirholas/agent-voice-chat/issues) - Bug reports, feature requests, and questions

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for development setup, coding standards, and how to submit a pull request.

## License

Proprietary, all rights reserved. See [LICENSE](LICENSE). GitHub shows the license as "Other" because the text is not an open-source license.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/agent-voice-chat&type=Date)](https://www.star-history.com/#nirholas/agent-voice-chat&Date)

<!-- three.ws:growth -->
## Support the project

If agent-voice-chat saves you time, **[star it on GitHub](https://github.com/nirholas/agent-voice-chat)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=agent-voice-chat%3A%20self-hosted%20multi-agent%20AI%20voice%20chat%20server%20with%20an%20embeddable%20widget&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fagent-voice-chat) · [Share on Bluesky](https://bsky.app/intent/compose?text=agent-voice-chat%3A%20self-hosted%20multi-agent%20AI%20voice%20chat%20server%20with%20an%20embeddable%20widget%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fagent-voice-chat) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fagent-voice-chat) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fagent-voice-chat&t=agent-voice-chat%3A%20self-hosted%20multi-agent%20AI%20voice%20chat%20server%20with%20an%20embeddable%20widget) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fagent-voice-chat&title=agent-voice-chat%3A%20self-hosted%20multi-agent%20AI%20voice%20chat%20server%20with%20an%20embeddable%20widget)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/agent-voice-chat` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/agent-voice-chat/issues) or [start a discussion](https://github.com/nirholas/agent-voice-chat/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/agent-voice-chat)](https://github.com/nirholas/agent-voice-chat/graphs/contributors)

<!-- /three.ws:growth -->

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
