# Voice AI Realtime Call Agent System

A real-time voice AI system that bridges **OpenAI's Realtime API** with **Twilio Voice** over WebSocket — enabling low-latency, speech-to-speech AI conversations over actual phone calls. Built with FastAPI for production scalability.

---

## Table of Contents

1. [Overview](#overview)
2. [Key Features](#key-features)
3. [System Architecture](#system-architecture)
4. [Tech Stack](#tech-stack)
5. [Getting Started](#getting-started)
6. [Environment Variables](#environment-variables)
7. [API Endpoints](#api-endpoints)
8. [Configuration](#configuration)
9. [Development](#development)
10. [Deployment](#deployment)
11. [Disclaimer](#disclaimer)

---

## Overview

This system acts as a real-time bridge between Twilio's telephony infrastructure and OpenAI's Realtime API. When a call is initiated, audio streams bidirectionally over WebSocket — Twilio sends the caller's audio to the FastAPI server, which forwards it to OpenAI's Realtime API for speech-to-speech processing. The AI response is streamed back to the caller with sub-second latency.

The agent supports smart interruption handling, meaning the AI stops speaking the moment it detects the caller talking — enabling fully natural conversations over the phone.

---

## Key Features

- **Real-Time Speech-to-Speech** — Audio streams directly to OpenAI's Realtime API with no intermediate transcription step, minimizing latency
- **Smart Interruption Handling** — Detects speech mid-response and cancels the AI's current output for natural conversational flow
- **Outbound Calling** — REST endpoint to trigger outbound calls programmatically via Twilio
- **Call Recording** — Automatic recording with webhook status callbacks
- **Configurable AI Persona** — System prompt loaded from file for easy customization without code changes
- **WebSocket Audio Bridge** — Low-latency G.711 audio streaming between Twilio and OpenAI
- **Production-Grade Stack** — FastAPI with full async support, type checking, and code quality tooling

---

## System Architecture

```
┌──────────────┐  WebSocket (G.711 audio)  ┌──────────────┐  WebSocket (Realtime)  ┌──────────────────┐
│    Twilio    │ ◄────────────────────────► │   FastAPI    │ ◄─────────────────────► │ OpenAI Realtime  │
│  Voice API   │                            │   Server     │                         │      API         │
└──────────────┘                            └──────────────┘                         └──────────────────┘
       │                                           │
  Phone Call                              /make-call (REST)
  (Caller)                                /outgoing-call (Twilio webhook)
                                          /recording-status (callback)
```

**Call flow:**
1. `POST /make-call` triggers an outbound call via Twilio
2. Twilio calls the number and hits the `/outgoing-call` webhook
3. TwiML response instructs Twilio to open a WebSocket stream to `/media-stream`
4. Caller audio streams in real time to OpenAI Realtime API
5. AI response audio streams back to the caller via Twilio

---

## Tech Stack

| Component | Technology |
|---|---|
| **Runtime** | Python 3.8+ |
| **Web Framework** | FastAPI |
| **ASGI Server** | Uvicorn |
| **Telephony** | Twilio Voice API |
| **AI / LLM** | OpenAI Realtime API (gpt-4o-realtime-preview) |
| **Audio Transport** | WebSocket, G.711 µ-law encoding |
| **Tunneling (dev)** | ngrok |
| **Code Quality** | Black, isort, flake8, mypy, bandit, pytest |

---

## Getting Started

### Prerequisites

- Python 3.8+
- OpenAI API key with Realtime API access
- Twilio account (Account SID, Auth Token, Phone Number)
- ngrok (for local development)

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/UsmanSiddiqui-Dev/voice-ai-realtime-call-agent-system.git
cd voice-ai-realtime-call-agent-system
```

**2. Install dependencies**

```bash
pip install -r requirements.txt
```

**3. Configure environment**

```bash
cp .env.example .env
# Fill in your credentials
```

**4. Start the server**

```bash
uvicorn main:app --port 8000
```

**5. Expose with ngrok**

```bash
ngrok http 8000
# Copy the HTTPS URL and set it as NGROK_URL in .env
```

---

## Environment Variables

| Variable | Description |
|---|---|
| `OPENAI_API_KEY` | OpenAI API key with Realtime API access |
| `TWILIO_ACCOUNT_SID` | Twilio Account SID |
| `TWILIO_AUTH_TOKEN` | Twilio Auth Token |
| `TWILIO_PHONE_NUMBER` | Your Twilio phone number (E.164 format) |
| `NGROK_URL` | Public HTTPS URL from ngrok or your server |
| `PORT` | Server port (default: 8000) |

---

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Health check |
| `POST` | `/make-call` | Initiate an outbound call |
| `GET/POST` | `/outgoing-call` | Twilio webhook — returns TwiML to open audio stream |
| `POST` | `/recording-status` | Twilio recording status callback |
| `WebSocket` | `/media-stream` | Real-time bidirectional audio bridge |

### Example — Initiate a call

```bash
curl -X POST "http://localhost:8000/make-call" \
  -H "Content-Type: application/json" \
  -d '{"to_phone_number": "+1234567890"}'
```

---

## Configuration

### AI Persona

Edit `prompts/system_prompt.txt` to customize the agent's behavior, tone, and domain knowledge without touching any code.

### Voice

Change the `VOICE` variable in `main.py` to any supported OpenAI voice: `alloy`, `echo`, `fable`, `onyx`, `nova`, `shimmer`.

### Audio Format

The system uses G.711 µ-law (`g711_ulaw`) — Twilio's native format — to avoid transcoding overhead and minimize latency.

---

## Development

### Install dev dependencies

```bash
pip install -r requirements-dev.txt
```

### Code quality

```bash
black .          # Format code
isort .          # Sort imports
flake8           # Lint
mypy main.py     # Type checking
bandit -r .      # Security scan
pytest           # Run tests
```

### Pre-commit hooks (optional)

```bash
pre-commit install
```

---

## Deployment

For production, replace ngrok with a real server URL (EC2, Railway, Render, etc.) and set `NGROK_URL` to your public domain.

```bash
uvicorn main:app --host 0.0.0.0 --port 8000 --workers 4
```

Twilio requires HTTPS with a valid SSL certificate for WebSocket connections.

---

## Disclaimer

This project is not officially affiliated with OpenAI or Twilio. Use responsibly and in accordance with their respective terms of service. Ensure compliance with local regulations regarding call recording and AI-assisted communications.
