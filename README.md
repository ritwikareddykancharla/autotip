# AutoTip — Autonomous Tipping Agent for Rumble

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Tether WDK](https://img.shields.io/badge/Powered%20by-Tether%20WDK-26A17B)](https://wallet.tether.io)
[![OpenClaw](https://img.shields.io/badge/Built%20with-OpenClaw-667eea)](https://openclaw.ai)

> **AI agents that hold wallets, move money, and settle value onchain.**

AutoTip is an autonomous tipping agent for [Rumble](https://rumble.com) creators. It watches engagement, evaluates rules, and sends USDT tips automatically—zero human clicks required.

Built for [Tether Hackathon Galáctica: WDK Edition 1](https://dorahacks.io) — **Tipping Bot Track**.

---

## 🎯 The Problem

Creators lose 30-50% of potential tips because:
- Fans forget to tip while watching
- Friction of opening wallet, entering amount, confirming
- No connection between engagement and monetization

**AutoTip fixes this.** Set rules once. The agent handles the rest.

---

## 🚀 How It Works

```
Fan watches Rumble video
        ↓
AutoTip Agent (OpenClaw) detects 10 min watch time
        ↓
Checks budget: $45 / $50 weekly remaining ✓
        ↓
WDK wallet signs USDT transaction
        ↓
Creator receives $5.00 instantly
        ↓
Receipt logged, budget updated, fan notified
```

**Total time: 2 seconds. Zero clicks.**

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| **Autonomous Rules** | Natural language triggers: "Tip $5 after 10 min" |
| **Engagement Detection** | Watch time, likes, comments, shares as tip triggers |
| **Smart Budgeting** | Weekly/monthly caps with per-creator limits |
| **Instant Settlement** | USDT on Polygon, 2-second finality |
| **Self-Custodial** | You hold keys. Agent signs. No custodial risk. |
| **Split Payments** | 80% creator, 20% collaborator auto-routing |

---

## 🏗️ Architecture

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Rumble    │────▶│  OpenClaw   │────▶│  WDK Wallet │
│   Platform  │     │  Agent      │     │  (Self-custody)│
└─────────────┘     └─────────────┘     └─────────────┘
                              │
                              ▼
                       ┌─────────────┐
                       │  PostgreSQL │
                       │  (rules,    │
                       │   history,  │
                       │   budgets)  │
                       └─────────────┘
```

**Stack:**
- **Agent Framework:** OpenClaw + Strands SDK
- **Wallet:** Tether WDK (multi-chain, self-custodial)
- **Backend:** FastAPI + asyncpg
- **Frontend:** Next.js + Tailwind
- **Deployment:** Railway (agent) + Vercel (frontend)

---

## 📦 Installation

### Prerequisites
- Node.js 18+
- Python 3.10+
- PostgreSQL 15+
- Tether WDK API key

### 1. Clone & Install

```bash
git clone https://github.com/ritwikareddykancharla/autotip.git
cd autotip

# Install agent dependencies
cd agent
npm install

# Install backend dependencies
cd ../backend
pip install -r requirements.txt

# Install frontend dependencies
cd ../frontend
npm install
```

### 2. Configure Environment

```bash
# agent/.env
WDK_API_KEY=your_wdk_key
OPENCLAW_CONFIG=./config/rules.yaml

# backend/.env
DATABASE_URL=postgresql://user:pass@localhost/autotip
VERTEX_AI_KEY=your_gcp_key

# frontend/.env
NEXT_PUBLIC_API_URL=http://localhost:8000
```

### 3. Run Database Migrations

```bash
cd backend
alembic upgrade head
```

### 4. Start Services

```bash
# Terminal 1: Agent
cd agent
npm run dev

# Terminal 2: Backend
cd backend
uvicorn main:app --reload

# Terminal 3: Frontend
cd frontend
npm run dev
```

---

## 🎮 Usage

### 1. Connect Wallet

```bash
curl -X POST http://localhost:8000/wallet/connect \
  -H "Content-Type: application/json" \
  -d '{"seed_phrase": "your twelve word seed"}'
```

### 2. Set Tipping Rules

```yaml
# config/rules.yaml
rules:
  - name: "TechReviewer Support"
    creator: "techreviewer"
    trigger:
      type: "watch_time"
      threshold: 600  # seconds
    action:
      type: "tip_usdt"
      amount: 5.00
      currency: "USDt"
    budget:
      weekly_max: 50.00
      per_creator_max: 20.00
```

### 3. Activate Agent

```bash
curl -X POST http://localhost:8000/agent/activate
```

**Agent is now watching. Tips flow automatically.**

---

## 🧪 Testing

```bash
# Run agent logic tests
cd agent
npm test

# Run backend API tests
cd backend
pytest

# Run integration test (simulated watch event)
curl -X POST http://localhost:8000/test/trigger \
  -d '{"creator": "techreviewer", "watch_time": 600}'
```

---

## 🏆 Hackathon Submission

**Track:** 💸 Tipping Bot  
**Prize Pool:** $5,000 USDT ($3,000 1st / $2,000 2nd)

### Judging Criteria

| Criteria | How AutoTip Delivers |
|----------|----------------------|
| **Technical Correctness** | Clean WDK integration, working USDT flows, proper error handling |
| **Agent Autonomy** | Zero human steps: detect → evaluate → sign → send → log |
| **Economic Soundness** | Real budgeting, sustainable creator revenue, no arbitrary tips |
| **Real-World Applicability** | 80M Rumble users, instant value, clear deployment path |

### Demo Video

[Watch 2-minute demo →](https://youtube.com/your-demo-link)

**Flow:**
1. Fan opens Rumble stream
2. Watches 10 minutes
3. AutoTip detects, evaluates, decides
4. USDT sent, creator notified
5. Budget updated, receipt stored

---

## 📁 Project Structure

```
autotip/
├── agent/              # OpenClaw agent logic
│   ├── src/
│   │   ├── index.ts    # Agent orchestration
│   │   ├── rules.ts    # Rule engine
│   │   └── wdk.ts      # Wallet integration
│   └── config/
│       └── rules.yaml  # User-defined triggers
├── backend/            # FastAPI service
│   ├── main.py         # API endpoints
│   ├── database.py     # PostgreSQL models
│   └── wallet.py       # WDK wrapper
├── frontend/           # Next.js dashboard
│   ├── app/
│   │   ├── page.tsx    # Rule configuration
│   │   └── history.tsx # Tip history
│   └── components/
└── docs/               # Architecture diagrams
```

---

## 🔒 Security

- **Self-custodial:** Private keys never leave your environment
- **Rule-based:** Agent cannot exceed defined budgets
- **Audit trail:** Every decision logged with reasoning
- **Open source:** Fully auditable code

---

## 🤝 Contributing

```bash
# Fork and clone
git clone https://github.com/yourusername/autotip.git

# Create branch
git checkout -b feature/amazing-feature

# Commit and push
git commit -m "Add amazing feature"
git push origin feature/amazing-feature

# Open PR
```

---

## 📜 License

MIT License — see [LICENSE](LICENSE)

---

## 🙏 Acknowledgments

- [Tether WDK](https://wallet.tether.io) — Self-custodial wallet infrastructure
- [OpenClaw](https://openclaw.ai) — Agent framework for autonomous systems
- [Rumble](https://rumble.com) — Video platform with native WDK integration
- [DoraHacks](https://dorahacks.io) — Hackathon Galáctica organizers

---

## 🔗 Links

- **Live Demo:** [autotip.vercel.app](https://autotip.vercel.app)
- **GitHub:** [github.com/ritwikareddykancharla/autotip](https://github.com/ritwikareddykancharla/autotip)
- **Demo Video:** [youtube.com/your-link](https://youtube.com)
- **Devpost:** [devpost.com/autotip](https://devpost.com)

---

> *"Builders define the rules. Agents do the work. Value settles onchain."*
>
> — Tether Hackathon Galáctica