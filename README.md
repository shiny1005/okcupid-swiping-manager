<div align="center">

<h1>OkCupid Swiping Manager</h1>

<p>
  Web control panel for managing multiple OkCupid accounts via direct calls to private API endpoints — automated liking (swiping), centralized messaging, and usage monitoring.
</p>

<img src="https://i.gadgets360cdn.com/large/ok-logo_1601472916535.png" alt="OkCupid Logo" width="220" />

</div>

<br>

### Overview

This is a backend-driven dashboard that interacts directly with OkCupid's private REST/GraphQL-like API endpoints (reverse-engineered from official web and mobile clients).

No browser automation or UI scraping is involved — all actions are performed via authenticated HTTP requests, allowing efficient multi-account operations with lower resource usage and better stealth characteristics.

### Key Features

- **Automated Liking / Swiping** — Rate-limit controlled "like" requests with configurable filters (match %, age, distance, keywords in profile, etc.)
- **Multi-Account Management** — Handle 10–100+ accounts from a single interface (login via credentials or OAuth tokens/cookies)
- **Unified Messaging Inbox** — Aggregate incoming messages, conversations, and send replies across all connected accounts
- **Real-time Status & Logs** — Live monitoring of API responses, rate limits, match notifications, and account health
- **Filters & Rules Engine** — Blacklist profiles, auto-skip low-quality matches, custom swipe logic
- **Statistics Dashboard** — Swipe volume, match rate, message response stats, per-account and aggregate
- **Secure Session Handling** — Token refresh, proxy rotation support, anti-detection headers & fingerprints

<br>

### Tech Stack

- **Backend** — Python + FastAPI 
- **Frontend** — Next.js + TypeScript + Tailwind CSS  
- **API Client** — Axios / fetch with interceptors for auth, retries, and request signing    
- **Database** — MongoDB (accounts, sessions, messages, swipe history, logs)  
- **Real-time** — Socket.io or Server-Sent Events (live updates without polling)  
- **Optional** — Redis for rate-limiting queues and caching

<br>

### Screenshots

<div align="center">
  <img src="https://images.indianexpress.com/2023/11/tinder-app-update.jpg" alt="Dating app admin dashboard example" width="48%" />
  <img src="https://miro.medium.com/v2/resize:fit:1400/1*hFXuerl9-fr3IsRBTl7ufw.png" alt="Unified messaging and chat interface example" width="48%" />
</div>

> *Illustrative examples of modern dating app admin panels and messaging views. Your actual dashboard includes account tabs, real-time swipe logs, aggregated conversations, and API monitoring tools.*

<br>

### Setup & Installation

1. Clone the repository
   ```bash
   git clone https://github.com/shiny1005/okcupid-swiping-manager.git
   cd okcupid-api-dashboard
