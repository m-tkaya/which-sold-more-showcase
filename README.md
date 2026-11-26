# Which Sold More? — Full-Stack Sales Trivia Game

[![Play Live](https://img.shields.io/badge/Play%20Live-whichsoldmore.com-10b981?style=flat-square&logo=googlechrome&logoColor=white)](https://whichsoldmore.com)
[![Status](https://img.shields.io/badge/Status-Closed--Source%20Showcase-334155?style=flat-square)](#closed-source-notice)

[🇬🇧 English](README.md) · [🇹🇷 Türkçe](README.tr.md)

> **🇹🇷 Türkçe Özet:** **Which Sold More?** ([whichsoldmore.com](https://whichsoldmore.com)), kullanıcıların hangi ürünün daha fazla sattığını tahmin ederek seri rekoru kırdığı; sıcak altın tema arenası, 3 yuvalı GPU hızlandırmalı düello konveyörü, sürükleme jestleri, **Global (EN)** ve **Türkiye (TR)** modları, Supabase Auth üyelik sistemi, zorunlu `sessionToken` tabanlı sunucu taraflı hile önleme (anti-cheat) mimarisi ve özel ses motoruna sahip tam yığın (full-stack) bir web oyunudur. Detaylı Türkçe dokümantasyon için [README.tr.md](README.tr.md) dosyasına geçebilirsiniz.

---

## Overview

**Which Sold More?** is a fast-paced **Higher / Lower** trivia game playable live at **[whichsoldmore.com](https://whichsoldmore.com)**. Players compare real-world best-selling products inside a warm-gold GPU-accelerated duel arena and try to keep their streak alive across curated regional datasets—while a server-authoritative Express 5 backend enforces mandatory session tokens, anti-card-fishing, and transactional leaderboard integrity.

> This repository is a **public architecture & product showcase**. Source code and production database credentials are kept private.

---

## Core Features

- **Warm Gold Arena & 3-Slot GPU Duel Conveyor:** Smooth GPU-composited 3-slot card transition conveyor with tactile pointer/touch drag gestures, live streak feedback, and responsive mobile/desktop framing.
- **Dual Game Modes (Global & Türkiye):** Instant switching between **Global (EN)** and **Türkiye (TR)** datasets with localized compact number formatting (`K / M / B / T` in English vs. `B / M / Mr / Tn` in Turkish) and separate per-mode personal records and leaderboards.
- **Guest Play & Supabase Nickname Accounts:** Jump straight into gameplay as a guest, or sign up / log in via **Supabase Auth** (`AuthModal`) with strong-password rules, forgot-password recovery, duplicate-email detection, and bilingual (TR/EN) nickname profanity filtering.
- **Victory, Game Over & One-Click Score Share:** Dedicated end-of-run feedback screens (`VictoryScreen`, `GameOverScreen`) showing the missed matchup ratio bar, mode record, streak tier badges, and one-click clipboard score sharing.
- **Custom Interactive Audio Engine:** Client-side SFX manager (`utils/sound.js`) featuring mute toggles, volume slider with real-time preview, and contextual audio feedback (`click`, `correct`, `wrong`, `new-record`, and `victory`).

---

## Engineering & Anti-Cheat Highlights

- **Server-Authoritative Game Sessions & Mandatory `sessionToken`:**
  - **Signed Session Enforcement:** Every gameplay round and score submission requires a valid server-issued `sessionToken` tied to the active session state.
  - **Anti-Card-Fishing Protection:** `POST /api/next` locks the assigned target card per active round in the server session store so re-requesting a card returns the exact same target instead of letting clients fish for easier matchups.
  - **Idempotent Round Verification:** `POST /api/verify` supports safe network retries for the same round and guess while rejecting tampered or mutated guesses.
  - **Server-Validated Score Submission & Profile Locking:** Final scores are validated against active server session state before transactional PostgreSQL persistence (`POST /api/score/submit`), paired with strict profile-format validation and `updated_at` concurrency locks.
- **Hardened Express 5 API:** Protected by `helmet` security headers, strict origin-validated CORS, `64kb` JSON payload cap, and tiered rate limiters across general gameplay APIs, score submissions, and server keep-alive pings (`/api/ping`).
- **Python Data Tooling:** Regional product sales datasets are curated and validated with a dedicated Python pipeline (`bot.py`) before synchronization into PostgreSQL.

---

## System Architecture

```mermaid
flowchart LR
    Client["React 19 + Vite 8 Client (Vercel, 3-Slot GPU Duel Conveyor, Drag Gestures, Audio Engine)"]
    Auth["Supabase Auth (User Sessions, Password Recovery & Nickname Profiles)"]
    API["Node.js + Express 5 API (Helmet, CORS, Tiered Rate Limits, Mandatory sessionToken Anti-Cheat)"]
    DB["PostgreSQL Database (Regional Product Datasets, RLS & Transactional Leaderboards)"]
    Prep["Python Data Curation Tooling (Dataset Preparation)"]

    Client -->|"Sign-Up, Login, Profile Updates"| Auth
    Client -->|"Round Fetch, Guess Verify, Score Submit"| API
    API -->|"Validated Queries and Score Transactions"| DB
    Prep -->|"Curated EN and TR Datasets"| DB
```

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 19, Vite 8, JavaScript (ES Modules), GPU-Composited CSS, Custom SFX Engine |
| **Auth** | Supabase (`@supabase/supabase-js`) |
| **Backend** | Node.js, Express 5, `helmet`, `cors`, `express-rate-limit`, `pg` |
| **Database & Data** | PostgreSQL (RLS + transactional leaderboards), Python (dataset preparation) |
| **Hosting & Tooling** | Vercel (Frontend), `oxlint` |

---

## Play & Preview

- **Play Live:** [https://whichsoldmore.com](https://whichsoldmore.com)
- **Technical Walkthrough:** Full frontend conveyor motion, anti-cheat session store, and PostgreSQL schema walkthroughs are available during technical interviews.

---

## Closed-Source Notice

> **Note:** Source code and environment configurations are private. A **live demonstration and full code walkthrough** are available upon request during technical interviews.
