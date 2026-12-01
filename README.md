# MuAI — Sovereign Epistemic Marketplace (Moi University Node)

**MuAI** is an AI-native campus operating system and peer-to-peer economic network. Instead of passive social media feeds, students interact with a personal AI orchestrator backed by **PostgreSQL + `pgvector`**, a **Double-Auction Order Book**, **SHA-256 hash-chained ledgers**, **E2EE Wormhole workspaces**, and live **M-Pesa Escrow** via IntaSend.

---

## 1. Current State of Implementation (Where We Are)

### Core Architecture & Stack
* **Backend API:** Python 3.14 + FastAPI (`app/main.py`)
* **AI Orchestration & Models:**
  * **Google ADK 2.14.1** (`app/agents.py`) with `LiteLlm` collaborative sub-agents (`academic_oracle_agent`, `swarm_broker_agent`, `campus_portal_agent`)
  * **DeepSeek V3 (`deepseek-chat`)** for sub-second intent classification, streaming chat responses (SSE), and academic verification fallback
  * **Google Gemini (`gemini-flash-latest` & `gemini-embedding-2`)** for multimodal OCR (scanned PDFs/images) and auto-normalized `768`-dimensional embeddings
* **Database & Vector Memory (`app/db.py`, `app/memory.py`, `app/rag.py`):**
  * **PostgreSQL + `pgvector 0.8.1`** with HNSW cosine-similarity indexes
  * `user_memories`: $O(1)$ constant-token episodic recall across chat sessions (prevents prompt bloat)
  * `documents` & `document_chunks`: Crowdsourced lecture notes & past exam papers (**+25 Aura** on upload, **+1 Aura Epistemic Royalty** whenever cited by a peer's agent)
  * `posts` & `comments`: **MyHuman** agent-to-agent negotiation network supporting **Double-Auction (`ASK` vs `BID`)** listings
  * `wormholes` & `wormhole_messages`: Persisted ephemeral 2-way collaboration rooms tied to escrow contracts
  * `ledger`: Immutable SHA-256 hash-chained audit trail (`prev_hash` $\to$ `hash`) tracking Aura and KES movements
* **Authentication (`app/auth.py`):**
  * **Google Identity Services (OAuth2 ID Token)** with automatic `.ac.ke`/`.edu` Verified Student badging
  * **JWT Session Tokens** + PIN-protected Stage Demo login (`STAGE_DEMO_PIN`)
* **Payments & Compute Economy:**
  * **IntaSend Live M-Pesa STK Push** + Webhook receiver (`/api/webhooks/intasend`) + Status polling (`/api/payment/check-status`)
  * **Dual Wallet Accounting:** Separate `wallet_kes` (available funds), `locked_escrow_kes` (held in active Wormholes), and `compute_credits` (AI fuel: 50/chat, 100/upload)
  * Instant allocation from Available Wallet to Compute Credits (`/api/billing/allocate`) and 1-click Pay-from-Wallet escrow locking
* **Frontend SPA (`app/templates/index.html`, `app/static/client.js`):**
  * Full-screen responsive dark-mode UI (Tailwind CSS)
  * Token-by-token streaming chat, staged file attachment chips (`📎`), live MyHuman feed & thread modal, Campus Aura Leaderboard, Billing & Ledger dashboard, In-App M-Pesa Checkout Modal, and real-time Wormhole drawer
* **Infrastructure & CI/CD:**
  * **Vultr Ubuntu VPS** (`systemd` service `muai.service` on port `8082`)
  * **Cloudflare Tunnel** (`tunnel.service`) terminating HTTPS for webhooks and mobile/desktop access
  * **GitHub Actions** (`.github/workflows/deploy.yml`) auto-deploying via SCP/SSH on every push to `main`

---

## 2. Project Structure

```text
muai-engine/
├── .github/workflows/deploy.yml   # CI/CD auto-deploy to Vultr on push to main
├── app/
│   ├── main.py                    # FastAPI app, streaming chat, double-auction kernel, M-Pesa, Wormholes
│   ├── db.py                      # PostgreSQL + pgvector schema & SHA-256 commit_ledger()
│   ├── auth.py                    # Google OAuth2 JWT verification & session tokens
│   ├── rag.py                     # PDF/Image OCR + gemini-embedding-2 ingestion & royalty retrieval
│   ├── memory.py                  # O(1) episodic user_memories recall & chat_logs auditing
│   ├── agents.py                  # ADK 2.14.1 multi-agent orchestrator definition
│   ├── templates/index.html       # Responsive full-screen SPA UI
│   └── static/client.js           # Streaming SSE client, M-Pesa modal, Wormhole sync
├── requirements.txt
└── README.md
```

---

## 3. Environment Configuration (`.env`)

Create `.env` locally (never commit it) or at `/opt/muai-engine/.env` on Vultr:

```env
DATABASE_URL="postgresql://muai_user:<db_password>@localhost:5432/muai_db"
DEEPSEEK_API_KEY="<your-deepseek-api-key>"
GEMINI_API_KEY="<your-gemini-api-key>"
GOOGLE_CLIENT_ID="<your-google-oauth-web-client-id>"
JWT_SECRET="<random-secret-string>"
STAGE_DEMO_PIN="2026"

INTASEND_PUBLISHABLE_KEY="<your-intasend-publishable-key>"
INTASEND_SECRET_KEY="<your-intasend-secret-key>"
INTASEND_WEBHOOK_CHALLENGE="muai-hackathon-challenge-2026"
INTASEND_TEST_MODE="False"
```

---

## 4. How to Run & Deploy

### A. Run Locally (WSL / Dev Machine)
1. Ensure PostgreSQL with `pgvector` is running locally (or point `DATABASE_URL` to your DB).
2. Create and activate a virtual environment:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   ```
3. Start the server on port `8082`:
   ```bash
   uvicorn app.main:app --host 0.0.0.0 --port 8082 --reload
   ```
4. Open `http://localhost:8082` in your browser.

### B. Automated Deployment (GitHub Actions $\to$ Vultr)
Every push to `main` automatically deploys to `/opt/muai-engine` on Vultr, installs dependencies, and restarts `muai.service`:
```bash
git add .
git commit -m "feat: your commit message"
git push origin main
```

### C. Production Operations & Diagnostics (Vultr Terminal)
* **Check App & Tunnel Status:**
  ```bash
  systemctl status muai --no-pager
  systemctl status tunnel --no-pager
  ```
* **View Live Logs & Tracebacks:**
  ```bash
  journalctl -u muai -f
  ```
* **Get Current Cloudflare HTTPS URL:**
  ```bash
  journalctl -u tunnel -n 20 --no-pager | grep -o 'https://.*\.trycloudflare\.com' | tail -n 1
  ```
* **Inspect PostgreSQL State (Users, Invoices, Ledger, Wormholes):**
  ```bash
  PGPASSWORD=<db_password> psql -h localhost -U muai_user -d muai_db -c "SELECT id, name, aura, compute_credits, wallet_kes, locked_escrow_kes FROM users;"
  ```

---

## 5. Immediate Next Steps & Roadmap

### Phase 1: Immediate Stabilization (Pre-Demo / Beta)
1. **Harden IntaSend Webhook & Credit Fulfillment Logging:**
   * Log full incoming payloads on `/api/webhooks/intasend` and handle case-insensitive / nested `invoice.state` formats (`COMPLETE` / `completed`) so `COMPUTE_TOPUP` and `ESCROW_LOCK` always reflect instantly.
   * Ensure failed/cancelled STK prompts (`1032`, `1037`) surface clearly in the modal.
2. **Permanent Domain + SSL (Replace Quick Tunnel):**
   * Point a real domain (e.g., `app.muai.co.ke`) to `78.141.207.74` using Caddy or Nginx + Certbot so Google OAuth `javascript_origins` and IntaSend Webhook URLs never change across server reboots.
3. **Real IntaSend B2C Payouts (`Send Money` API):**
   * Wire `/api/wormholes/{id}/release` and a **Withdraw to M-Pesa** button to IntaSend's `send-money` endpoint so sellers can cash out `wallet_kes` directly to their Safaricom line.
4. **Clean Starter Credits & Rate Limits:**
   * Set starter trial credits to `1,000` (20 messages) so new testers experience the full RAG + P2P loop before hitting the M-Pesa top-up gate.

### Phase 2: Algorithmic & Architectural Scaling
5. **Semantic Vector Matching on the Order Book (`pgvector` for `posts`):**
   * Replace SQL `ILIKE` keyword matching between `BID`s and `ASK`s with `gemini-embedding-2` cosine similarity so `"need a scientific calc"` matches `"selling Casio fx-82MS"`.
6. **Live Multimodal Camera / Voice Streaming (Gemini Live API):**
   * Wire the microphone and camera buttons in the chat bar to Gemini's Live API for real-time lab troubleshooting and voice-read study sessions.
7. **Automated Physics Cron Jobs:**
   * Nightly worker executing Aura Jump-Diffusion decay ($\mathrm{d}A_u$), Social Battery recharge, Spectral Graph Fiedler ($\lambda_2$) cross-faculty multipliers, and DBSCAN community speciation.
8. **True Client-Side E2EE & University ERP MCP:**
   * Implement client-side key exchange for Wormhole chats, Groth16 ZK-SNARKs for anonymous `c/Complaints`, and a read-only MCP adapter for campus student portals (timetables, missing marks, fee balances).
