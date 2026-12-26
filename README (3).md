# Voice Support Agent

A multilingual (Tamil, English, Hindi) customer-support agent for a demo online store, with voice call, text chat and a staff dashboard.

> **Status: work in progress.** The app opens and the call connects. Natural conversation and voice quality are still being improved.

## Features
- Voice call and text chat using the same agent
- Order status, delivery delay, address change, cancellation, refund request
- OTP check for sensitive actions; refunds need staff approval
- Handoff tickets and a staff dashboard
- Permissions enforced by backend code, not by the LLM

## Stack
Python, FastAPI, WebSocket, SQLite, HTML/CSS/JavaScript, Groq (`whisper-large-v3`, `openai/gpt-oss-120b`), edge-tts

## Setup (Windows PowerShell)
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
python seed_db.py
python run.py
```

For real AI replies, set these in `.env`:
```
GROQ_API_KEY=your_key_here
MOCK_MODE=false
```
Use `MOCK_MODE=true` to run without API calls. Never commit `.env`.

- Store and call: http://127.0.0.1:8000/
- Staff dashboard: http://127.0.0.1:8000/dashboard

Demo logins (local use only): `arun@example.com` / `password123`, staff `support` / `support123`

## Tests
```powershell
$env:PYTHONPATH='.'; $env:MOCK_MODE='true'; $env:DEMO_MODE='true'
python -m pytest -q
```
Last reported run: 22 passed (mock mode).

## Current limitations
- Prompt-injection tests ran against a mock LLM, not the real model
- Real-audio evaluation has not been run
- Greeting and conversation flow still feel scripted
- Uses fake data; not ready for production
- edge-tts is an unofficial library; Groq free limits are small

## Next steps
- [ ] Natural greeting, language choice and open-ended conversation
- [ ] Better Tamil, Hindi and English voices
- [ ] Test with the real model and real audio
- [ ] Measure task success and response latency
