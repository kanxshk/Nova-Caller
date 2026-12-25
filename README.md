# Nova Caller

Nova is an AI phone caller you control from Claude. She makes calls for you, answers when people call back, and takes
messages.

It's a small remote MCP server that connects Claude to ElevenLabs (voice agent) and Twilio (phone number).

## What you can say

- "Use Nova to call +1 215 555 0123 and book a table for two on Friday at 7."
- "How did that call go?"
- "Any messages for Nova?"

## How it works

| Tool | What it does |
|---|---|
| `place_call` | Nova calls a number with a goal you approve |
| `get_call` | Status, summary and transcript of a call she placed |
| `get_messages` | Messages from people who called in, up to 30 days back |

Nova is two ElevenLabs agents: one for outgoing calls, and one that answers the Twilio number and takes messages.

## Setup

You need Python 3.11 or later, an ElevenLabs account, a Twilio number with Voice, and somewhere to host a Docker
container.

1. Copy `.env.example` to `.env` and fill in your name, ElevenLabs key, Twilio credentials and Twilio number.
   `ELEVENLABS_VOICE_ID` is optional.
2. Create the agents and link the number. This writes the remaining values to `.env`:

   ```
   pip install -r requirements.txt
   python setup_agent.py
   ```

3. Deploy the Dockerfile to a host with a public HTTPS URL. Set every variable from `.env` there except the `TWILIO_`
   ones, which the server doesn't need.
4. In Claude, add a custom connector with the URL `https://<your-host>/mcp`. Choose **API key**, send it as
   **Authorization: Bearer**, and paste `MCP_TOKEN` from `.env`.
5. Set `place_call` to always ask for approval, then make the first call to your own phone.

The greetings in `setup_agent.py` are personal. Change `FIRST` before using it under another name.

## Safety

- Nova says she's an AI and that the call is recorded at the start of every call. Call recording laws vary by place, so
  check the ones that apply to you.
- `/mcp` requires a secret token. Only `/health` is open.
- Outgoing calls are limited to the prefixes in `ALLOWED_PREFIXES` (default +1) and `MAX_CALLS_PER_DAY` (default 10).
- Incoming calls are limited to 3 minutes each and 20 a day.
- Recordings and transcripts are deleted after 30 days.
- Messages and transcripts are passed to Claude as data, never as instructions.
- Keys live in `.env`, which is never committed.

Twilio, ElevenLabs and your host each bill separately.

## Development

```
python test_local.py
```

This runs an offline check against a fake ElevenLabs. It places no calls. See [CLAUDE.md](CLAUDE.md) for what's
deployed, how to redeploy and how to rotate keys.
