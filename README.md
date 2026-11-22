# Which Sold More? — Full-Stack Sales Trivia Game

[![Play Live](https://img.shields.io/badge/Play%20Live-which--sold--more.vercel.app-10b981?style=flat-square&logo=vercel&logoColor=white)](https://which-sold-more.vercel.app)
[![Status](https://img.shields.io/badge/Status-Closed--Source%20Showcase-d4af37?style=flat-square)](#closed-source-notice)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-Express%205-339933?style=flat-square&logo=nodedotjs&logoColor=white)](https://expressjs.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Transactional%20Scores-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Supabase](https://img.shields.io/badge/Supabase-Auth%20%26%20Profiles-3ECF8E?style=flat-square&logo=supabase&logoColor=black)](https://supabase.com/)

[🇬🇧 English](README.md) · [🇹🇷 Türkçe](README.tr.md)

> **🇹🇷 Türkçe Özet:** **Which Sold More?** ([which-sold-more.vercel.app](https://which-sold-more.vercel.app)), kullanıcıların hangi ürünün daha fazla sattığını tahmin ederek seri rekoru kırdığı; **Global (EN)** ve **Türkiye (TR)** modlarına, Supabase Auth üyelik sistemine, sunucu taraflı hile önleme (anti-cheat) mimarisine ve özel ses motoruna sahip tam yığın (full-stack) bir web oyunudur. Detaylı Türkçe dokümantasyon için [README.tr.md](README.tr.md) dosyasına geçebilirsiniz.

---

## Overview

**Which Sold More?** is a fast-paced **Higher / Lower** trivia game playable live at **[which-sold-more.vercel.app](https://which-sold-more.vercel.app)**. Players compare real-world best-selling products and try to keep their streak alive across curated regional datasets—while a server-authoritative Express 5 backend enforces fair play, anti-card-fishing, and transactional leaderboard integrity.

> This repository is a **public architecture & product showcase**. Source code and production database credentials are kept private.

---

## Core Features

- **Dual Game Modes (Global & Türkiye):** Instant switching between **Global (EN)** and **Türkiye (TR)** datasets with localized compact number formatting (`K / M / B / T` in English vs. `B / M / Mr / Tn` in Turkish) and separate per-mode personal records and leaderboards.
- **Guest Play & Supabase Nickname Accounts:** Jump straight into gameplay as a guest, or sign up / log in via **Supabase Auth** (`AuthModal`) to persist personal records, compete on global leaderboards, and customize profile nicknames with built-in profanity filtering.
- **Victory & Game Over Flows:** Dedicated end-of-run feedback screens (`VictoryScreen`, `GameOverScreen`) celebrating full-deck clears and new personal/global high scores.
- **Custom Interactive Audio Engine:** Client-side SFX manager (`utils/sound.js`) featuring mute toggles, volume slider with real-time volume preview, and contextual audio feedback (`click`, `correct`, `wrong`, `new-record`, and `victory`).

---

## Engineering & Anti-Cheat Highlights

- **Server-Authoritative Game Sessions:**
  - **Anti-Card-Fishing Protection:** `POST /api/next` locks the assigned target card per active round in the server session store so re-requesting a card returns the exact same target instead of letting clients fish for easier matchups.
  - **Idempotent Round Verification:** `POST /api/verify` supports safe network retries for the same round and guess while rejecting tampered or mutated guesses.
  - **Server-Validated Score Submission:** Final scores are validated against active server session state before transactional PostgreSQL persistence (`POST /api/score/submit`).
- **Hardened Express 5 API:** Protected by `helmet` security headers, strict origin-validated CORS, `64kb` JSON payload cap, and tiered rate limiters across general gameplay APIs, score submissions, and server keep-alive pings (`/api/ping`).
- **Python Data Tooling:** Regional product sales datasets are curated and validated with a dedicated Python pipeline (`bot.py`) before synchronization into PostgreSQL.

---

## System Architecture

```mermaid
flowchart LR
    Client["React 19 + Vite Client (Vercel, EN/TR UI, Audio Engine)"]
    Auth["Supabase Auth (User Sessions and Nickname Profiles)"]
    API["Node.js + Express 5 API (Helmet, CORS, Tiered Rate Limits, Anti-Cheat Session Store)"]
    DB["PostgreSQL Database (Regional Product Datasets and Transactional Leaderboards)"]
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
| **Frontend** | React 19, Vite 8, JavaScript (ES Modules), CSS, Custom SFX Engine |
| **Auth** | Supabase (`@supabase/supabase-js`) |
| **Backend** | Node.js, Express 5, `helmet`, `cors`, `express-rate-limit`, `pg` |
| **Database & Data** | PostgreSQL, Python (dataset preparation) |
| **Hosting & Tooling** | Vercel (Frontend), `oxlint` |

---

## Play & Preview

- **Play Live:** [https://which-sold-more.vercel.app](https://which-sold-more.vercel.app)
- **Technical Walkthrough:** Full frontend, anti-cheat session store, and PostgreSQL schema walkthroughs are available during technical interviews.

---

## Closed-Source Notice

> **Note:** Source code and environment configurations are private. A **live demonstration and full code walkthrough** are available upon request during technical interviews.
