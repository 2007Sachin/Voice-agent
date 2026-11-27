# Voice Agent

A real-time voice assistant you can talk to in the browser, built on LiveKit Agents with a low-latency, low-cost speech stack.

```mermaid
flowchart LR
    U[You speak in the browser] --> L[LiveKit room]
    L --> V[Silero VAD<br/>detects end of speech]
    V --> S[Deepgram<br/>speech to text]
    S --> G[Groq - Llama 3 8B<br/>reply]
    G --> T[Deepgram Aura<br/>text to speech]
    T --> L --> U
```

## Stack

| Layer | Choice |
| --- | --- |
| Transport | LiveKit Cloud |
| Voice activity detection | Silero (bundled, no key) |
| Speech to text | Deepgram (plugin default model) |
| LLM | Groq, `llama3-8b-8192` |
| Text to speech | Deepgram Aura, Asteria voice |

## Keys

| Service | Where to get it | Variable |
| --- | --- | --- |
| LiveKit Cloud URL | cloud.livekit.io → Project → Settings → Keys | `LIVEKIT_URL` |
| LiveKit API key | same page | `LIVEKIT_API_KEY` |
| LiveKit API secret | same page | `LIVEKIT_API_SECRET` |
| Deepgram | console.deepgram.com → API Keys | `DEEPGRAM_API_KEY` |
| Groq | console.groq.com → API Keys | `GROQ_API_KEY` |

## Run locally

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env               # fill in the keys above
python agent.py download-files     # one-time Silero model download
python agent.py dev                # connects to LiveKit Cloud and waits for a caller
```

Then open the [LiveKit Agents Playground](https://agents-playground.livekit.io), connect with your LiveKit URL, key and secret, allow the microphone and start talking.

## Deploy to LiveKit Cloud

```bash
pip install livekit-cli
lk cloud login
lk cloud agent deploy --project <project> --name voice-agent --entrypoint agent.py \
  --env DEEPGRAM_API_KEY=<key> --env GROQ_API_KEY=<key>
lk cloud agent list --project <project>    # wait for RUNNING
```

LiveKit Cloud injects `LIVEKIT_URL`, `LIVEKIT_API_KEY` and `LIVEKIT_API_SECRET` itself.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `No module named 'livekit'` | Install requirements inside the virtual environment |
| Connected but no audio | Check the browser's microphone permission |
| `401 Unauthorized` from Deepgram or Groq | Re-check the key in `.env`, with no extra spaces or quotes |
| Agent missing in the playground | Keep `python agent.py dev` running, or confirm the cloud deploy is `RUNNING` |

## Notes

- `agent.py` uses the `VoiceAssistant` API from the 0.x line of `livekit-agents`. If a 1.x release is installed, pin `livekit-agents[deepgram,groq,silero]<1.0` or port the agent to `AgentSession`.
- Groq has retired some older Llama 3 model ids; if the LLM call fails with a model error, switch the model name in `agent.py` to a current Groq model.
