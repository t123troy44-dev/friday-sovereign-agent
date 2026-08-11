# FRIDAY Sovereign Agent — Auth0 Token Vault

> **Hackathon Submission**: [Authorized to Act: Auth0 for AI Agents](https://authorizedtoact.devpost.com/)

![Auth0](https://img.shields.io/badge/Auth0-Token%20Vault-EB5424?logo=auth0&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-yellow)

> Built by **Troy Thompson** — [fridaysovereign.com](https://fridaysovereign.com)

---

## What is FRIDAY?

FRIDAY (Friday Recursive Intelligence Domain Architecture) is a sovereign AI platform built over 600+ documented sessions, running 200+ autonomous services across a 13-node distributed mesh. She handles trading, intelligence convergence, content creation, contractor SaaS (Empire OS), and self-improvement — autonomously.

**The problem**: FRIDAY accesses several external APIs (Gmail, Google Calendar, Alpaca Trading, and more) on behalf of her operator. Previously each service used hardcoded OAuth tokens in environment variables — a poor posture for an autonomous agent that takes actions without a human in the loop.

**The solution**: Auth0 Token Vault replaces hardcoded credentials with secure, scoped, short-lived tokens issued through OAuth token exchange. FRIDAY never touches raw API keys. Every external call goes through Token Vault, and high-stakes actions (trades, transfers) require step-up authentication via CIBA.

---

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                  FRIDAY SOVEREIGN AGENT              │
│                                                      │
│  ┌──────────┐  ┌──────────┐  ┌──────────────────┐  │
│  │ UTOL     │  │ PWM      │  │ Agent Exec       │  │
│  │ Task     │  │ Persistent│  │ 16 tools         │  │
│  │ Orchestr.│  │ Memory   │  │ Bond gate        │  │
│  └────┬─────┘  └────┬─────┘  └────┬─────────────┘  │
│       └──────────────┴──────────────┘                │
│                      │                               │
│           ┌──────────▼──────────┐                    │
│           │  AUTH0 TOKEN VAULT  │                    │
│           │  • Token Exchange   │                    │
│           │  • Scoped Access    │                    │
│           │  • Step-Up (CIBA)   │                    │
│           │  • Audit Trail      │                    │
│           └──────────┬──────────┘                    │
│     ┌────────────────┼────────────────┐              │
│  ┌──▼───┐      ┌────▼────┐     ┌─────▼───┐          │
│  │Gmail │      │Calendar │     │Alpaca   │          │
│  └──────┘      └─────────┘     └─────────┘          │
└─────────────────────────────────────────────────────┘
```

---

## Key Features

### 1. Token Vault Integration
- Auth0 manages all OAuth tokens — FRIDAY never stores raw credentials
- Token exchange: user's Auth0 token → scoped Google API token
- Automatic token refresh and lifecycle management

### 2. Step-Up Authentication (CIBA)
- High-stakes actions require additional verification
- Trading (>$100), transfers, bulk email — all gated
- Client-Initiated Backchannel Authentication for async approval

### 3. Permission Dashboard
- Real-time view of connected accounts and scopes
- Token-exchange audit trail
- Per-action risk assessment (low / high / critical)

### 4. Production Autonomous System
Unlike a weekend chatbot, FRIDAY is a running platform:
- **UTOL** — Unified Task Orchestration
- **PWM** — Persistent Working Memory
- **Convergence Engine** — entity + signal fusion
- **Trade Engine** — Alpaca paper trading
- Plus 200+ services across the mesh

---

## Setup

```bash
# Clone
git clone https://github.com/t123troy44-dev/friday-sovereign-agent.git
cd friday-sovereign-agent

# Install
cd client && npm install && cd ..

# Configure — edit server/index.js for your own Auth0 tenant

# Run
node server/index.js &
cd client && npm run dev
```

Visit `http://localhost:3000`

---

## Auth0 Configuration

1. **SPA Application** — FRIDAY Sovereign Agent (login flow)
2. **Regular Web Application** — FRIDAY Sovereign Backend (Token Vault + CIBA)
3. **My Account API** — activated with connected-accounts scopes
4. **Google Social Connection** — Token Vault enabled, offline_access

---

## Tech Stack

- **Frontend:** React 18 + Vite + Auth0 React SDK
- **Backend:** Node.js
- **Auth:** Auth0 Token Vault + CIBA
- **Platform:** FRIDAY — 200+ services, 13-node mesh

---

## Security Model

| Risk Level | Actions | Auth Required |
|-----------|---------|---------------|
| Low | Read email, calendar, profile | Token Vault exchange |
| High | Execute trade, send bulk email | Token Vault + CIBA step-up |
| Critical | Transfer, data export | Token Vault + CIBA + MFA |

---

## Related

- [friday-sovereign](https://github.com/t123troy44-dev/friday-sovereign) — the platform overview
- [friday-ai-routing](https://github.com/t123troy44-dev/friday-ai-routing) — the model layer
- Portfolio: [fridaysovereign.com](https://fridaysovereign.com)

---

## Built by

**Troy Thompson** — Founder, Thompson Investments and Holdings LLC
Construction contractor by day, AI systems architect by night. Built FRIDAY over 600+ sessions.

## License

MIT

---

*Built entirely through AI pair-programming — 600+ documented sessions.*
