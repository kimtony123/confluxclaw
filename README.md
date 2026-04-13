# 🦞 ConfluxClaw

> A Permaclaw-inspired AI agent for Conflux Network — WhatsApp & Telegram native, multi-model AI, with built-in swap and transfer skills

ConfluxClaw is a Go-based AI agent that brings Conflux blockchain interactions to messaging platforms. Users can swap tokens, check balances, and transfer assets using natural language on WhatsApp or Telegram. Each user gets a auto-generated wallet with local encrypted storage.

## 📋 Table of Contents

- [Architecture](#architecture)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Quick Start](#quick-start)
- [Configuration](#configuration)
- [Core Components](#core-components)
- [Skills System](#skills-system)
- [Channels](#channels)
- [AI Providers](#ai-providers)
- [Web Frontend](#web-frontend)
- [Conflux Integration](#conflux-integration)
- [API Reference](#api-reference)
- [Testing](#testing)
- [Deployment](#deployment)
- [Demo](#demo)
- [License](#license)

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      MESSAGING CHANNELS                          │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │  WhatsApp    │    │  Telegram    │    │  Discord     │      │
│  │  (Webhook)   │    │  (Bot API)   │    │  (Coming)    │      │
│  └──────┬───────┘    └──────┬───────┘    └──────┬───────┘      │
└─────────┼───────────────────┼───────────────────┼──────────────┘
          │                   │                   │
          ▼                   ▼                   ▼
┌─────────────────────────────────────────────────────────────────┐
│                      CONFLUXCLAW AGENT                           │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                    CHANNEL MANAGER                         │   │
│  │  • Webhook routing  • Message parsing  • Rate limiting   │   │
│  └──────────────────────────────────────────────────────────┘   │
│                              │                                    │
│                              ▼                                    │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                      COMMAND HANDLER                       │   │
│  │  • Intent extraction  • Skill dispatch  • Context mgmt   │   │
│  └──────────────────────────────────────────────────────────┘   │
│                              │                                    │
│              ┌───────────────┼───────────────┐                   │
│              ▼               ▼               ▼                   │
│      ┌─────────────┐ ┌─────────────┐ ┌─────────────┐            │
│      │ SWAP SKILL  │ │TRANSFER SKILL│ │ BALANCE SKILL│           │
│      │ • Swappi DEX│ │ • Send CFX  │ │ • Check both │           │
│      │ • USDT/CFX  │ │ • Send USDT │ │ • Tx status  │           │
│      └─────────────┘ └─────────────┘ └─────────────┘            │
└─────────────────────────────────────────────────────────────────┘
          │                              │
          ▼                              ▼
┌─────────────────────┐    ┌─────────────────────────────────────┐
│    WALLET STORE     │    │           AI PROVIDERS              │
│  • Encrypted local  │    │  • OpenAI • Anthropic • Local       │
│  • Per-user keys    │    │  • Ollama • Any OpenAI-compat       │
│  • SQLite/Postgres  │    │  • Configurable per channel         │
└─────────────────────┘    └─────────────────────────────────────┘
          │                              │
          ▼                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                         CONFLUX NETWORK                          │
│  • eSpace (EVM-compatible)  • Swappi DEX  • AxCNH stablecoin    │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                      WEB FRONTEND (React)                        │
│  • Wallet dashboard  • Transaction history  • DApp browser     │
│  • Conflux ecosystem explorer  • Skill management               │
└─────────────────────────────────────────────────────────────────┘
```

---

## ✨ Features

### Core Features (MVP)

| Feature                 | Status | Description                                    |
| ----------------------- | ------ | ---------------------------------------------- |
| WhatsApp integration    | ✅     | Full two-way messaging via Twilio              |
| Telegram integration    | ✅     | Native bot API support                         |
| Multi-model AI          | ✅     | Switch between OpenAI, Anthropic, Ollama, etc. |
| Swap skill (CFX ↔ USDT) | ✅     | Execute swaps on Swappi DEX                    |
| Transfer skill          | ✅     | Send CFX or USDT to any address                |
| Balance skill           | ✅     | Check CFX/USDT balances                        |
| Auto-wallet creation    | ✅     | New wallet generated per user on first message |
| Local encrypted storage | ✅     | Private keys never leave user's machine        |
| Transaction status      | ✅     | Check tx status by hash                        |
| Web dashboard           | ✅     | View wallet, browse Conflux dApps              |
| DApp browser            | ✅     | Browse and launch Conflux ecosystem dApps      |

### Post-MVP Features

| Feature                     | Status      |
| --------------------------- | ----------- |
| Discord integration         | 🚧 Planned  |
| AxCNH stablecoin support    | 🚧 Planned  |
| Cross-chain bridging        | 🚧 Planned  |
| Voice commands              | 📝 Research |
| Multi-signature wallets     | 📝 Research |
| DCA (Dollar-cost averaging) | 🚧 Planned  |
| Price alerts                | 🚧 Planned  |

---

## 💻 Tech Stack

| Layer            | Technology                         |
| ---------------- | ---------------------------------- |
| Language         | Go 1.21+                           |
| Web Framework    | Fiber (or Echo)                    |
| Database         | SQLite (default) / PostgreSQL      |
| Encryption       | AES-256-GCM (local key storage)    |
| AI Providers     | OpenAI, Anthropic, Ollama, LocalAI |
| WhatsApp         | Twilio API                         |
| Telegram         | Telebot (or go-telegram-bot-api)   |
| Conflux          | conflux-web3 Go bindings           |
| Frontend         | React + TypeScript + Vite          |
| UI Library       | shadcn/ui + TailwindCSS            |
| State Management | Zustand                            |
| Routing          | React Router v6                    |
| Build            | Make + Go modules                  |

---

## 📁 Project Structure

Based on Permaclaw's architecture:

```
confluxclaw/
├── cmd/
│   └── confluxclaw/
│       ├── internal/
│       │   ├── agent/
│       │   │   ├── command.go          # Command handler
│       │   │   ├── command_test.go
│       │   │   └── helpers.go
│       │   ├── auth/
│       │   │   ├── login.go
│       │   │   ├── logout.go
│       │   │   ├── status.go
│       │   │   └── models.go
│       │   ├── skills/
│       │   │   ├── swap.go             # SWAP skill
│       │   │   ├── transfer.go         # TRANSFER skill
│       │   │   ├── balance.go          # BALANCE skill
│       │   │   ├── install.go          # Install skills
│       │   │   ├── list.go             # List skills
│       │   │   └── remove.go           # Remove skills
│       │   ├── channels/
│       │   │   ├── whatsapp.go         # WhatsApp channel
│       │   │   ├── telegram.go         # Telegram channel
│       │   │   └── manager.go          # Channel manager
│       │   ├── wallet/
│       │   │   ├── create.go           # Wallet generation
│       │   │   ├── store.go            # Encrypted storage
│       │   │   └── recover.go          # Wallet recovery
│       │   ├── conflux/
│       │   │   ├── client.go           # Conflux RPC client
│       │   │   ├── swap.go             # DEX interactions
│       │   │   ├── transfer.go         # Token transfers
│       │   │   └── balance.go          # Balance queries
│       │   ├── config/
│       │   │   ├── config.go           # Config management
│       │   │   └── defaults.go
│       │   └── version/
│       │       └── version.go
│       └── main.go
├── pkg/
│   ├── agent/
│   │   ├── instance.go                 # Agent instance
│   │   ├── loop.go                     # Main agent loop
│   │   └── registry.go                 # Skill registry
│   ├── channels/
│   │   ├── base.go                     # Channel interface
│   │   ├── manager.go                  # Channel manager
│   │   ├── whatsapp/
│   │   │   ├── whatsapp.go
│   │   │   └── init.go
│   │   └── telegram/
│   │       ├── telegram.go
│   │       └── init.go
│   ├── skills/
│   │   ├── registry.go                 # Skill registry
│   │   ├── swap/
│   │   │   ├── skill.go
│   │   │   └── README.md
│   │   ├── transfer/
│   │   │   ├── skill.go
│   │   │   └── README.md
│   │   └── balance/
│   │       ├── skill.go
│   │       └── README.md
│   ├── wallet/
│   │   ├── wallet.go                   # Wallet operations
│   │   ├── encrypt.go                  # Encryption
│   │   └── store.go                    # Storage backend
│   ├── conflux/
│   │   ├── client.go                   # RPC client
│   │   ├── types.go                    # Conflux types
│   │   └── abi/                        # Contract ABIs
│   │       ├── swappi_router.json
│   │       └── erc20.json
│   ├── providers/
│   │   ├── factory.go                  # AI provider factory
│   │   ├── openai.go                   # OpenAI provider
│   │   ├── anthropic.go                # Anthropic provider
│   │   ├── ollama.go                   # Ollama provider
│   │   └── types.go                    # Provider interface
│   ├── config/
│   │   ├── config.go
│   │   └── migration.go
│   └── utils/
│       ├── crypto.go
│       ├── logger.go
│       └── helpers.go
├── web/
│   ├── backend/                        # Go backend API
│   │   ├── api/
│   │   │   ├── wallet.go
│   │   │   ├── transactions.go
│   │   │   ├── dapps.go
│   │   │   └── router.go
│   │   └── main.go
│   └── frontend/                       # React frontend
│       ├── src/
│       │   ├── components/
│       │   │   ├── Wallet/
│       │   │   │   ├── WalletDashboard.tsx
│       │   │   │   ├── WalletAddress.tsx
│       │   │   │   └── PrivateKeyWarning.tsx
│       │   │   ├── DApps/
│       │   │   │   ├── DAppBrowser.tsx
│       │   │   │   ├── DAppCard.tsx
│       │   │   │   └── ConfluxEcosystem.tsx
│       │   │   ├── Transactions/
│       │   │   │   ├── TransactionHistory.tsx
│       │   │   │   └── TransactionStatus.tsx
│       │   │   └── Skills/
│       │   │       ├── SkillList.tsx
│       │   │       └── SkillInstaller.tsx
│       │   ├── pages/
│       │   │   ├── Dashboard.tsx
│       │   │   ├── DApps.tsx
│       │   │   ├── Settings.tsx
│       │   │   └── Login.tsx
│       │   ├── hooks/
│       │   │   ├── useWallet.ts
│       │   │   └── useConflux.ts
│       │   └── App.tsx
│       ├── package.json
│       └── vite.config.ts
├── config/
│   ├── config.example.yaml
│   └── config.example.json
├── docker/
│   ├── Dockerfile
│   └── docker-compose.yml
├── scripts/
│   ├── build.sh
│   ├── test.sh
│   └── migrate.sh
├── go.mod
├── go.sum
├── Makefile
└── README.md
```

---

## 🚀 Quick Start

### Prerequisites

- Go 1.21+
- Node.js 18+ (for frontend)
- PostgreSQL (optional, SQLite works for dev)
- Twilio account (WhatsApp)
- Telegram Bot Token
- OpenAI API key (or Anthropic/Ollama)

### Installation

```bash
# Clone repository
git clone https://github.com/yourusername/confluxclaw.git
cd confluxclaw

# Install Go dependencies
go mod download

# Install frontend dependencies
cd web/frontend
npm install
cd ../..

# Copy config template
cp config/config.example.yaml config/config.yaml

# Edit config with your API keys
vim config/config.yaml

# Build the agent
make build

# Run the agent
./bin/confluxclaw

# Or run with make
make run
```

### Docker Setup

```bash
# Build and run with Docker Compose
docker-compose up -d

# View logs
docker-compose logs -f confluxclaw
```

---

## ⚙️ Configuration

### config.yaml

```yaml
# ConfluxClaw Configuration
version: "1.0"

# Agent settings
agent:
  name: "ConfluxClaw"
  debug: true
  log_level: "info"

# Conflux network
conflux:
  network: "testnet" # testnet or mainnet
  rpc_url: "https://evmtestnet.confluxrpc.com"
  chain_id: 71
  gas_limit: 500000
  gas_price: "1" # Gwei

# Smart contracts
contracts:
  swappi_router: "0x..." # Swappi Router address
  usdt: "0x..." # USDT contract address
  axcnh: "0x..." # AxCNH contract address (future)

# Channel configurations
channels:
  whatsapp:
    enabled: true
    twilio_account_sid: "ACxxx"
    twilio_auth_token: "xxx"
    webhook_url: "https://your-domain.com/webhook/whatsapp"

  telegram:
    enabled: true
    bot_token: "xxx:xxx"
    webhook_url: "https://your-domain.com/webhook/telegram"

# AI provider (choose one or configure multiple)
ai:
  default_provider: "openai"
  providers:
    openai:
      api_key: "sk-xxx"
      model: "gpt-4o-mini"
      max_tokens: 1000

    anthropic:
      api_key: "sk-ant-xxx"
      model: "claude-3-haiku-20240307"

    ollama:
      url: "http://localhost:11434"
      model: "llama2"

    local:
      url: "http://localhost:8080"
      model: "custom"

# Wallet storage
wallet:
  storage_type: "sqlite" # sqlite or postgres
  encryption_key: "your-32-byte-encryption-key" # CHANGE THIS
  sqlite_path: "./data/wallets.db"
  postgres_url: "postgres://user:pass@localhost:5432/confluxclaw"

# Web frontend
web:
  enabled: true
  port: 8080
  serve_frontend: true
  frontend_path: "./web/frontend/dist"

# Rate limiting
rate_limit:
  enabled: true
  requests_per_minute: 30
  burst: 5

# Skills
skills:
  auto_install: ["swap", "transfer", "balance"]
  skills_dir: "./skills"
```

---

## 🧩 Core Components

### 1. Agent Loop (`pkg/agent/loop.go`)

The main agent loop processes incoming messages:

```go
type Agent struct {
    channels    *channel.Manager
    skills      *skill.Registry
    wallet      *wallet.Store
    conflux     *conflux.Client
    aiProvider  providers.Provider
}

func (a *Agent) ProcessMessage(ctx context.Context, msg *Message) error {
    // 1. Parse intent using AI
    intent, err := a.aiProvider.ParseIntent(msg.Text)

    // 2. Route to appropriate skill
    skill := a.skills.Get(intent.SkillName)

    // 3. Execute skill
    result, err := skill.Execute(ctx, &SkillInput{
        UserID:  msg.From,
        Wallet:  a.wallet.Get(msg.From),
        Params:  intent.Params,
    })

    // 4. Send response
    return a.channels.Send(msg.Channel, msg.From, result.Message)
}
```

### 2. Wallet Storage (`pkg/wallet/store.go`)

Auto-creates wallets on first message:

```go
type WalletStore struct {
    db     *sql.DB
    crypto *Crypto
}

func (s *WalletStore) GetOrCreate(userID string) (*Wallet, error) {
    // Check if wallet exists
    var wallet Wallet
    err := s.db.QueryRow("SELECT * FROM wallets WHERE user_id = ?", userID).Scan(&wallet)

    if err == sql.ErrNoRows {
        // Create new wallet
        privateKey, _ := crypto.GenerateKey()
        address := conflux.PrivateKeyToAddress(privateKey)

        // Encrypt and store
        encryptedKey := s.crypto.Encrypt(privateKey)
        s.db.Exec("INSERT INTO wallets (user_id, address, encrypted_key) VALUES (?, ?, ?)",
            userID, address, encryptedKey)

        return &Wallet{Address: address, PrivateKey: privateKey}, nil
    }

    // Decrypt and return existing
    privateKey := s.crypto.Decrypt(wallet.EncryptedKey)
    return &Wallet{Address: wallet.Address, PrivateKey: privateKey}, nil
}
```

### 3. Skill System (`pkg/skills/registry.go`)

Skills are pluggable modules:

```go
type Skill interface {
    Name() string
    Description() string
    Execute(ctx context.Context, input *SkillInput) (*SkillOutput, error)
}

// Swap skill implementation
type SwapSkill struct {
    conflux *conflux.Client
}

func (s *SwapSkill) Execute(ctx context.Context, input *SkillInput) (*SkillOutput, error) {
    // Parse "swap 10 CFX to USDT"
    amount, fromToken, toToken := parseSwapParams(input.Params)

    // Execute on Swappi
    tx, err := s.conflux.Swap(input.Wallet, amount, fromToken, toToken)

    return &SkillOutput{
        Message: fmt.Sprintf("✅ Swapped %s %s for %s", amount, fromToken, toToken),
        Data:    tx,
    }, err
}
```

---

## 🎯 Skills System

### Built-in Skills

| Skill      | Command Examples              | Description               |
| ---------- | ----------------------------- | ------------------------- |
| `swap`     | "swap 10 CFX to USDT"         | Swap tokens on Swappi DEX |
| `transfer` | "send 5 CFX to cfx:0x..."     | Send CFX or USDT          |
| `balance`  | "my balance", "how much USDT" | Check balances            |
| `status`   | "tx status 0xabc..."          | Transaction status        |

### Installing Custom Skills

```bash
# List available skills
/skills list

# Install a skill
/skills install swap

# Remove a skill
/skills remove transfer

# Show skill details
/skills show swap
```

### Skill Structure

```
skills/
├── swap/
│   ├── skill.go          # Main skill logic
│   ├── README.md         # Documentation
│   ├── examples.md       # Usage examples
│   └── test.sh           # Integration tests
├── transfer/
└── balance/
```

---

## 📱 Channels

### WhatsApp Channel

```go
// pkg/channels/whatsapp/whatsapp.go
type WhatsAppChannel struct {
    client *twilio.RestClient
    webhookURL string
}

func (w *WhatsAppChannel) Send(to, message string) error {
    params := &twilio.MessagingV1CreateMessageParams{}
    params.SetTo(to)
    params.SetFrom(w.phoneNumber)
    params.SetBody(message)

    _, err := w.client.Api.CreateMessage(params)
    return err
}
```

**Setup:**

1. Create Twilio account
2. Enable WhatsApp Sandbox
3. Set webhook to `https://your-domain.com/webhook/whatsapp`
4. Add `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN` to config

### Telegram Channel

```go
// pkg/channels/telegram/telegram.go
type TelegramChannel struct {
    bot *tgbotapi.BotAPI
}

func (t *TelegramChannel) Send(chatID, message string) error {
    msg := tgbotapi.NewMessage(chatID, message)
    _, err := t.bot.Send(msg)
    return err
}
```

**Setup:**

1. Create bot with @BotFather
2. Copy bot token
3. Set webhook or use polling
4. Add token to config

---

## 🤖 AI Providers

Users can configure ANY OpenAI-compatible API:

### Supported Providers

| Provider       | Config Key  | Models                                         |
| -------------- | ----------- | ---------------------------------------------- |
| OpenAI         | `openai`    | gpt-4, gpt-4o-mini, gpt-3.5-turbo              |
| Anthropic      | `anthropic` | claude-3-opus, claude-3-sonnet, claude-3-haiku |
| Ollama (local) | `ollama`    | llama2, mistral, codellama, any local model    |
| LocalAI        | `local`     | Any OpenAI-compatible endpoint                 |
| Custom         | `custom`    | Any OpenAI API-compatible URL                  |

### Switching Providers

```yaml
# In config.yaml
ai:
  default_provider: "ollama" # Use local LLM
```

Or per channel:

```go
// Channel-specific provider
channelConfig := map[string]string{
    "whatsapp": "openai",
    "telegram": "anthropic",
}
```

### Intent Parsing with Any Provider

```go
type Intent struct {
    SkillName string            // "swap", "transfer", "balance"
    Params    map[string]string // {"amount": "10", "from": "CFX", "to": "USDT"}
}

func (p *OpenAIProvider) ParseIntent(text string) (*Intent, error) {
    // Uses GPT function calling
}

func (p *OllamaProvider) ParseIntent(text string) (*Intent, error) {
    // Uses local LLM with prompt engineering
}
```

---

## 🌐 Web Frontend

### Features

1. **Wallet Dashboard**
   - Display wallet address
   - Show CFX/USDT balances
   - Export private key (with warning)
   - Transaction history

2. **DApp Browser**
   - Browse Conflux ecosystem dApps
   - Launch dApps directly
   - Filter by category (DeFi, NFT, Gaming)

3. **Conflux Ecosystem Explorer**

```typescript
// web/frontend/src/data/conflux-dapps.ts
export const confluxDApps = [
  {
    name: "Swappi",
    category: "DeFi",
    url: "https://swappi.io",
    description: "Leading DEX on Conflux",
    icon: "/icons/swappi.png",
  },
  {
    name: "Moonswap",
    category: "DeFi",
    url: "https://moonswap.fi",
    description: "Cross-chain DEX",
    icon: "/icons/moonswap.png",
  },
  {
    name: "NFTrade",
    category: "NFT",
    url: "https://nftrade.com",
    description: "NFT marketplace",
    icon: "/icons/nftrade.png",
  },
  // ... more dApps
];
```

### Running Frontend

```bash
cd web/frontend

# Development
npm run dev

# Build for production
npm run build

# The agent serves the built frontend at http://localhost:8080
```

### API Endpoints (Go Backend)

```go
// web/backend/api/wallet.go
GET  /api/wallet/:userId          # Get wallet info
GET  /api/wallet/:userId/balance  # Get balances
POST /api/wallet/:userId/transfer # Send transaction
GET  /api/transactions/:userId    # Transaction history
GET  /api/dapps                   # List Conflux dApps
GET  /api/skills                  # List available skills
POST /api/skills/install          # Install a skill
```

---

## ⛓️ Conflux Integration

### Client Setup

```go
// pkg/conflux/client.go
package conflux

import (
    "github.com/Conflux-Chain/go-conflux-sdk"
)

type Client struct {
    rpc     *conflux.Client
    chainID int
}

func NewClient(rpcURL string, chainID int) (*Client, error) {
    client, err := conflux.NewClient(rpcURL)
    if err != nil {
        return nil, err
    }

    return &Client{
        rpc:     client,
        chainID: chainID,
    }, nil
}
```

### Swap on Swappi DEX

```go
func (c *Client) Swap(privateKey string, amount float64, fromToken, toToken string) (string, error) {
    // Load Swappi router ABI
    routerABI := loadABI("swappi_router.json")

    // Build transaction
    tx := &Transaction{
        To:   swappiRouterAddress,
        Data: routerABI.Pack("swapExactETHForTokens", ...),
        Value: toWei(amount),
    }

    // Sign and send
    signedTx, _ := tx.Sign(privateKey)
    return c.rpc.SendRawTransaction(signedTx)
}
```

### Balance Query

```go
func (c *Client) GetBalance(address string, token string) (*big.Int, error) {
    if token == "CFX" {
        return c.rpc.GetBalance(address)
    }

    // ERC-20 balance
    contract := bindERC20(tokenAddress)
    return contract.BalanceOf(address)
}
```

---

## 📡 API Reference

### Webhook Endpoints

```
POST /webhook/whatsapp
POST /webhook/telegram
```

### Example Webhook Payload (WhatsApp)

```json
{
  "From": "whatsapp:+254700123456",
  "Body": "swap 10 CFX to USDT",
  "MessageSid": "SM123456"
}
```

### Response

```json
{
  "status": "success",
  "message": "✅ Swapped 10 CFX for 142.50 USDT\nTx: 0xabc...\nhttps://evmtestnet.confluxscan.net/tx/0xabc..."
}
```

---

## 🧪 Testing

```bash
# Run all tests
make test

# Run specific package tests
go test ./pkg/skills/swap/...

# Integration tests (requires testnet)
go test -tags=integration ./tests/...

# Frontend tests
cd web/frontend && npm test
```

---

## 🚢 Deployment

### Production Build

```bash
# Build agent binary
make build-prod

# Build frontend
cd web/frontend && npm run build

# Run with systemd
sudo systemctl start confluxclaw
```

### Docker Production

```dockerfile
# Multi-stage Dockerfile
FROM golang:1.21 AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN make build-prod

FROM node:18 AS frontend-builder
WORKDIR /app/web/frontend
COPY web/frontend/package*.json ./
RUN npm ci
COPY web/frontend/ ./
RUN npm run build

FROM alpine:latest
RUN apk add --no-cache ca-certificates
COPY --from=builder /app/bin/confluxclaw /usr/local/bin/
COPY --from=frontend-builder /app/web/frontend/dist /var/www/html
COPY config/config.yaml /etc/confluxclaw/config.yaml
EXPOSE 8080
CMD ["confluxclaw"]
```

---

## 🎥 Demo

### Demo Video Requirements

- **Length:** 3-5 minutes
- **Content:**
  1. Start agent locally
  2. Send WhatsApp message: "swap 10 CFX to USDT"
  3. Show transaction on ConfluxScan
  4. Send Telegram message: "my balance"
  5. Show web dashboard with wallet address
  6. Browse Conflux dApps in frontend
  7. Show config switching AI providers

### Screenshots

Location: `/demo/screenshots/`

- `whatsapp-swap.png`
- `telegram-balance.png`
- `web-dashboard.png`
- `dapp-browser.png`
- `config-providers.png`

### Participant Intro Video

**Script:**

> _"I'm [Name] from [Country], building ConfluxClaw for Global Hackfest 2026. ConfluxClaw is a Go-based AI agent for WhatsApp and Telegram that lets you swap tokens, check balances, and transfer assets on Conflux using natural language. Each user gets an auto-generated wallet with local encrypted storage, and you can use any AI model you want — OpenAI, Anthropic, or local LLMs. I'm excited to participate and bring Conflux to messaging apps!"_

---

## 📄 License

MIT License

Copyright (c) 2026 [Your Name]

---

## 🙏 Acknowledgments

- **Permaclaw** — Architecture inspiration
- **Conflux Network** — Hackathon & ecosystem
- **Swappi DEX** — Smart contracts
- **Twilio** — WhatsApp API
- **All contributors**

---

## 🔗 Links

- [Conflux Docs](https://developer.confluxnetwork.org)
- [Conflux eSpace](https://evmtestnet.confluxscan.net)
- [Swappi DEX](https://swappi.io)
- [Permaclaw](https://github.com/permaclaw/permaclaw)
- [Twilio WhatsApp](https://www.twilio.com/whatsapp)
- [Telegram Bot API](https://core.telegram.org/bots)

---

**Built for Global Hackfest 2026** 🏆
