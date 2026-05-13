# Xeero

Privacy-first encrypted messaging platform with end-to-end encryption, real-time group communication, and multi-chain cryptocurrency payments.

No phone number required. No plaintext on the server. No third-party ad tracking. Just secure messaging with crypto-native subscriptions.

![Backend](https://img.shields.io/badge/FastAPI-Python_3.13-009688?logo=fastapi&logoColor=white)
![Frontend](https://img.shields.io/badge/React_18-Vite-61DAFB?logo=react&logoColor=black)
![Encryption](https://img.shields.io/badge/E2EE-ECDH_+_AES--256--GCM-FF6F00)
![Payments](https://img.shields.io/badge/Crypto-ETH_SOL_BTC_XMR-F7931A?logo=bitcoin&logoColor=white)

## What It Does

Xeero is a self-hostable messaging platform where every message is encrypted client-side before it ever reaches the server. Authentication is email-only — no phone number harvesting. Subscriptions are paid in cryptocurrency with on-chain verification.

### Core Features

| Feature | Detail |
|---------|--------|
| **End-to-End Encryption** | ECDH (P-256) key exchange + AES-256-GCM encryption. Server stores ciphertext only — never sees plaintext |
| **1:1 & Group Messaging** | Direct messages and group chats with real-time WebSocket delivery |
| **Crypto Payments** | ETH, SOL, BTC, XMR subscriptions with on-chain transaction verification |
| **Voice Messages** | Record, preview, encrypt, and send voice recordings |
| **File & Image Sharing** | Client-side encrypted before upload (5 MB limit) |
| **Disappearing Messages** | Auto-delete after configurable duration |
| **Typing Indicators** | Real-time "typing..." status (user-toggleable) |
| **Read Receipts** | Message read confirmation (user-toggleable) |
| **Reactions** | Emoji reactions on any message |
| **Google OAuth** | Optional sign-in alongside email/password |

### Encryption Model

| Layer | Protection |
|-------|-----------|
| Key Exchange | Signal-inspired pre-key bundles (identity key + signed prekey + one-time prekeys) |
| Message Encryption | AES-256-GCM with random 12-byte IV per message |
| Group Messages | Pairwise encryption — each member gets a separately encrypted copy |
| File Encryption | Encrypted client-side before upload, decrypted client-side on download |
| Server Access | Ciphertext only. No decryption keys on server. Admin sees metadata, not content |

### Payment System

| Chain | Verification Method | Confirmations |
|-------|-------------------|---------------|
| Ethereum | JSON-RPC | 12 blocks |
| Solana | JSON-RPC | 32 finalized slots |
| Bitcoin | Blockstream REST API | 3 blocks |
| Monero | monero-wallet-rpc | 10 blocks |

Plans: $4.99/month or $49.99/year (crypto equivalent). Registration is free — messaging requires an active subscription.

## Architecture

```
┌───────────────────┐              ┌───────────────────┐
│    React 18 SPA   │◄── REST ────►│   FastAPI Server  │
│    Vite + Router  │◄── WS ──────►│   Python 3.13     │
│                   │              │                   │
│  ┌─────────────┐  │              │  ┌─────────────┐  │
│  │ Web Crypto  │  │              │  │ SQLAlchemy   │  │
│  │ ECDH + AES  │  │              │  │ PostgreSQL   │  │
│  │ Client-side │  │              │  │ Async ORM    │  │
│  └─────────────┘  │              │  └─────────────┘  │
└───────────────────┘              └────────┬──────────┘
                                            │
                              ┌─────────────┼─────────────┐
                              │             │             │
                         ┌────┴────┐  ┌─────┴────┐  ┌────┴────┐
                         │Ethereum │  │ Solana   │  │Bitcoin  │
                         │JSON-RPC │  │ JSON-RPC │  │REST API │
                         └─────────┘  └──────────┘  └─────────┘
```

### Backend Structure

```
FastAPI Server
├── Auth          — JWT (HS256) + bcrypt + Google OAuth + role-based access
├── Messages      — Send/receive DMs and group messages (paid-gated)
├── Groups        — Create, manage, add/remove members
├── Keys          — E2EE key bundle upload and retrieval
├── Payments      — Multi-chain verification and subscription management
├── WebSocket     — Real-time message delivery, typing, reactions, read receipts
├── Admin         — User management, message metadata, system controls
└── Bot Engine    — 35 AI-driven bot personas for platform simulation
```

### Real-Time (WebSocket)

| Event | Purpose |
|-------|---------|
| `message` | Direct message delivery |
| `group_message` | Group broadcast to online members |
| `typing` | Typing indicator relay |
| `read_receipt` | Message read confirmation |
| `reaction` | Emoji add/remove |

### Authorization

| Role | Access |
|------|--------|
| `user` | Messaging (requires paid subscription) |
| `admin` | Full dashboard, user management, metadata-only message view |
| `bot` | Automated messaging within groups |

Unpaid users receive `402 Payment Required` on all messaging endpoints.

## Stack

| Component | Technology |
|-----------|-----------|
| Backend | FastAPI, Python 3.13, SQLAlchemy 2.0 (async), Alembic |
| Frontend | React 18, Vite, React Router 6, Web Crypto API |
| Database | PostgreSQL 16 (production), SQLite (development) |
| Real-time | WebSockets (native FastAPI) |
| Auth | JWT (HS256), bcrypt, Google OAuth (AuthLib) |
| Payments | On-chain verification (ETH, SOL, BTC, XMR) |
| Cache | Redis 7 (production) |
| Deployment | Docker Compose (PostgreSQL + Redis + FastAPI + React) |

## API Surface

```
Auth:       POST /register, /login, /google   GET /me
Messages:   POST /send   GET /inbox, /group/:id, /contacts   PUT /:id/read
Groups:     POST /create, /:id/members   GET /list, /:id   DELETE /:id
Keys:       POST /upload   GET /bundle/:email
Payments:   POST /verify   GET /plans, /addresses, /status, /history
Settings:   GET /settings   PUT /settings
Users:      GET /search, /:id
Admin:      GET /stats, /users, /payments, /messages   PUT/DELETE /users/:id
Health:     GET /health
```

42 endpoints total. All messaging endpoints require active paid subscription.

---

## Source Availability

This repository contains project documentation only. Source code is proprietary and not publicly available.

## License

Proprietary. All rights reserved.

---

## Need a Secure Communication Platform?

We build encrypted messaging systems, privacy-focused applications, and secure payment integrations for organisations that take data protection seriously.

From end-to-end encryption architecture to multi-chain payment verification — we deliver production-ready platforms.

**Get in touch:** [ordayee.company@gmail.com](mailto:ordayee.company@gmail.com)
