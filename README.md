# Orb

A voice assistant that runs in your browser. Speech recognition and speech synthesis happen on-device; only the LLM call goes to the network. A custom GLSL orb reacts to the assistant's voice in real time.

**Live demo:** https://orb-app-v2.netlify.app/

## Features

- **On-device speech-to-text:** Whisper tiny.en (ONNX, q8) via Transformers.js in a Web Worker. Push-to-talk, audio resampled to 16 kHz in the browser.
- **On-device text-to-speech:** Kokoro-82M (ONNX) in a Web Worker. Runs on WebGPU, falls back to a WASM CPU path, and recovers from GPU device loss mid-session.
- **LLM with tool calling:** Groq (`openai/gpt-oss-20b`), up to 3 tool rounds per question, rate-limit backoff, recovery from failed tool calls.
  - `webSearch`: Tavily, then SearXNG instances, then DuckDuckGo.
  - `geocodeLocation`: Nominatim, then Photon. Replies include OpenStreetMap links.
- **Sentence-streamed speech:** replies are split into sentences and the next sentence's audio is generated while the current one plays.
- **Reactive orb:** Three.js / React Three Fiber icosahedron with a custom simplex-noise GLSL shader, driven by live audio amplitude from a Web Audio `AnalyserNode`. Lower mesh detail on mobile.
- **Usage control:** per-request token and cost tracking from API usage data, persisted caps (10 requests / 20k tokens / 4k input characters), bring-your-own-key support.
- **Typed input** as an alternative to voice.

## Stack

React 19, Vite, Three.js, @react-three/fiber, drei, postprocessing, Transformers.js, kokoro-js, react-markdown.

## Run locally

```bash
pnpm install        # or npm install
pnpm dev
```

Create a `.env` file in the project root:

```
VITE_GROQ_API_KEY=your_groq_key
VITE_TAVILY_API_KEY=your_tavily_key   # optional; search falls back to SearXNG / DuckDuckGo
```

Build: `pnpm build`, preview: `pnpm preview`.

## Requirements

- Desktop Chrome or Edge recommended (WebGPU). Other browsers fall back to slower CPU speech synthesis or may be unsupported.
- First load downloads the speech models (a few hundred MB, cached afterwards).
- Microphone permission for voice input.

## Project layout

```
src/
  App.jsx              voice pipeline, state, playback
  components/          orb, panels, overlays, input bar
  lib/
    groq.js            LLM calls and tool-calling loop
    tools.js           web search and geocoding with fallbacks
    toolSchemas.js     tool definitions
    usage.js           request/token caps
    costTracker.js     cost from API usage
    kokoro.js          TTS worker client
    whisper.js         STT worker client
  workers/             Whisper and Kokoro Web Workers
```

## Known limitations

- API keys are used client-side. Use a restricted or throwaway key; do not reuse a production key.
- Whisper tiny.en is English-only.
- No persistent conversation history across reloads.
