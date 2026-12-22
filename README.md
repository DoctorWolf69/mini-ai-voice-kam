# Kai: a voice AI account manager

A browser voice agent that acts as a marketplace seller's Virtual Key Account Manager (KAM).

The seller calls and says "my sales dropped, I don't know why". Kai pulls the seller's data, works out the cause, agrees a plan, and then acts: it raises restock alerts to suppliers, creates dated tasks with owners and KPIs, books a follow-up call, and sums it all up out loud. Each tool call shows on screen as it runs, and the diagnosis is stamped onto the seller's numbers.

Built for a "Mini AI Voice KAM" take-home assignment. All seller data is made up.

## Run it locally

```bash
pip install -r requirements.txt
cp .env.example .env      # add ANTHROPIC_API_KEY (ELEVENLABS_API_KEY is optional)
python server.py
```

Open http://127.0.0.1:8000 in **Chrome or Edge**, press **Start the call**, allow the microphone and say:

> "My sales have dropped significantly this month. I don't understand why. Can you help me?"

- No microphone? Click one of the suggested lines, or type in the box.
- **Interrupt** stops Kai mid-sentence. Kai replies in Hinglish if you speak Hinglish.
- `python server.py --check` runs the self-check on the diagnosis, tools and cost guards (no API calls).

## How it works

```
mic → Web Speech API (live words, end of turn) + /stt (ElevenLabs Scribe, accurate text)
    → POST /chat → Claude (or a self-hosted model) ⇄ tools → reply → /tts (ElevenLabs) → speaker
```

| File | What it is |
|---|---|
| `server.py` | FastAPI app: mock seller data, the five tools, the tool loop, cost guards, `/chat` (streams events), `/stt`, `/tts` |
| `prompt.md` | System prompt: call flow, rules for numbers, voice style |
| `index.html` | The whole UI: call controls, transcript, seller numbers, live tool checklist, action plan |
| `NOTE.md` | One-page design note: models, workflow, diagnosis logic, assumptions |

| Tool | What it does |
|---|---|
| `get_seller_metrics` | Last month vs this month, plus per-product detail |
| `diagnose` | Plain Python that computes every change and ranks the issues. The model never does the arithmetic |
| `raise_restock_alert` | Sends (mock) restock alerts to suppliers for chosen products |
| `create_action_plan` | Creates tasks with owner, due date and target KPI |
| `schedule_follow_up` | Books a (mock) follow-up call to check the KPIs |

## Self-hosted model (optional)

Ollama serves the same Messages API as Claude, so the same SDK talks to it. Only the address changes:

```bash
ollama pull qwen3:14b                       # on the Mac mini (16 GB+ RAM)
OLLAMA_HOST=0.0.0.0 ollama serve            # only if the app runs on another machine
```

```
LOCAL_LLM_URL=http://localhost:11434        # in .env
LOCAL_MODEL=qwen3:14b
```

If the local model can't be reached, Claude answers instead (when `ANTHROPIC_API_KEY` is set). Expect slower replies and weaker tool use than Claude: a 7B model tested here sometimes describes a tool call in words instead of making it, so use 14B or larger. Never expose Ollama's port to the internet; it has no login.

## Cost guards

A public link must not let strangers run up the API bill. Built in, all tunable in `.env`:

| Guard | Default |
|---|---|
| Turns per visitor IP per hour | 40 (one full call is about 6) |
| Turns per call | 20 |
| Turns per day, all visitors together | 400 |
| ElevenLabs voice characters per day | 20,000. Over it, Kai uses the browser voice |
| ElevenLabs transcriptions per day | 400. Over it, the browser's transcript is used |
| Calls held in memory | 200 |

`/tts` only voices lines Kai itself said in that call, so it can't be used as a free text-to-speech service. Visitors see a short "try again later" message, never raw API errors. As a backstop, also set a monthly spend limit for the API key in the Anthropic Console and the ElevenLabs dashboard. With Claude Haiku 5.5 a full call costs about a cent.

## Deploy

It needs a long-running Python process (calls live in memory and replies stream), so use a regular web service rather than serverless functions.

**Render (free):** New → Blueprint → pick this repo (`render.yaml` sets everything up), then paste `ANTHROPIC_API_KEY` and optionally `ELEVENLABS_API_KEY`. Free services sleep after 15 minutes idle, so the first visit takes about a minute to wake up.

**Custom subdomain**, for example `kai.farazs.com`: in Render, Settings → Custom Domains → add it; at GoDaddy, DNS → add a `CNAME` record, name `kai`, value the `*.onrender.com` address Render shows. HTTPS is automatic (the microphone needs it).

**All on the Mac mini instead:** run the app and Ollama there and publish only the app with a Cloudflare Tunnel (free, never sleeps, nothing to pay per call). It needs the domain's DNS on Cloudflare.
