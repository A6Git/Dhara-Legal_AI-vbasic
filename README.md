# ⚖️ Dhara — Legal AI Platform

> *IPC · BNS · Civil · Family · Criminal — Section Search, Verdict Analysis & Advisory Committee*

![Platform](https://img.shields.io/badge/Platform-Web%20%7C%20Mobile-gold)
![Law](https://img.shields.io/badge/Law-IPC%20%7C%20BNS%202023-crimson)
![Status](https://img.shields.io/badge/Status-Live%20Prototype-green)
![License](https://img.shields.io/badge/License-MIT-blue)

---

## What is Dhara?

**Dhara** is a live AI-powered Indian legal research platform covering the complete spectrum of Indian law — Criminal, Civil, Family, Property, Cyber, NDPS, Consumer, and more. It bridges the old IPC framework with the new Bharatiya Nyaya Sanhita (BNS) 2023, which replaced the IPC from 1 July 2024.

It is built as a single self-contained HTML file — no installation, no server, no database required to run. Open it in any browser and the full platform is live.

---

## ✨ Features

### 📚 Law Library
- 150+ sections across 20 categories — Criminal, Civil, Family, Property, Cyber, NDPS, Consumer, SC/ST, Environment, and more
- Full IPC ↔ BNS 2023 cross-reference with bail status and punishment range
- Live filter by category tabs and keyword search
- Click any row to instantly search it in the AI engine

### ⌕ AI Section Search & Analyzer
- Type a plain sentence — *"my husband beats me everyday, he is a drug addict"* — and the AI reads your full incident description
- Identifies every applicable IPC and BNS section with elements to prove, bail status, and punishment
- Flags parallel statutes: PWDVA 2005, NDPS 1985, POCSO, IT Act, NI Act automatically
- Live streaming output — starts showing results immediately

### ⚖️ Verdict Suggestions *(Advocate access only)*
- AI generates a ranked shortlist of 3 possible outcome options based on Indian court precedent patterns
- Each option includes: reasoning, supporting precedents, confidence level, and what could change the outcome
- Human selectable — nothing is final on its own
- Designed to assist, never replace, a qualified advocate

### 📋 Case File Prep
- Fill in applicant and opposite-party details (name, age, address, contact)
- AI assembles a structured formal draft complaint in Indian legal language
- Includes: statement of facts, applicable sections, relief sought, verification clause
- Copy to clipboard in one click
- Runs entirely in-browser — no data transmitted

### 👥 Advisory Committee *(BCI-verified advocates only)*
- Advocates register, submit their Bar Council of India enrolment number (STATE/NUMBER/YEAR format)
- BCI verification simulated (real build connects to BCI registry)
- Verified advocates join the Advisory Committee, select specializations from 12 categories
- Cast weighted advisory votes on verdict options (1.5× weight for specialization-matched cases)
- Live tally visible to case submitter — advisory only, not final

### 👤 Role-Based Access
| Feature | Public | Advocate (unverified) | Advocate (BCI verified + Committee) |
|---|---|---|---|
| Law Library | ✅ | ✅ | ✅ |
| Section Search | ✅ | ✅ | ✅ |
| Case File | ✅ (login) | ✅ | ✅ |
| Verdict Suggestions | ❌ | ✅ | ✅ |
| Advisory Committee | ❌ | ❌ | ✅ |

### 📰 Live Legal News Ticker
- Auto-scrolling ticker at the top of every page
- Fetches real headlines from LiveLaw and Bar & Bench RSS feeds
- Falls back to curated recent headlines if RSS is unavailable
- Hover to pause, click to open source article

### 🕊️ Justice Angel
- Blindfolded angel holding animated scales of justice — floating in the corner
- Fully draggable — click and drag her anywhere on the page
- Works on mobile touch too

---

## 🚀 Getting Started

### Option 1 — Open locally (instant)
Download `index.html` and open it in any modern browser. No setup needed.

### Option 2 — Host on GitHub Pages (share with anyone)
1. Fork or clone this repository
2. Enable GitHub Pages: **Settings → Pages → Branch: main → / (root)**
3. Your live URL: `https://YOURUSERNAME.github.io/dhara`

### Option 3 — Deploy to Netlify (30 seconds)
Go to [netlify.com/drop](https://netlify.com/drop) and drag `index.html` onto the page. Done.

---

## 🏗️ Architecture

This prototype is a **single-file progressive web app** calling the Anthropic Claude API for AI features.

```
dhara/
├── index.html          ← Complete platform (HTML + CSS + JS, self-contained)
├── README.md           ← This file
├── LICENSE             ← MIT License
└── DISCLAIMER.md       ← Legal disclaimer (important — read before deploying)
```

### For a production build, the full stack would be:

```
Frontend          →  React / Next.js (this prototype's design system)
Android           →  React Native (same backend API)
Backend API       →  Node.js / FastAPI
AI Engine         →  Anthropic Claude API (RAG over case corpus)
Case Law DB       →  pgvector / Qdrant (judgment embeddings)
Auth              →  Firebase (Google OAuth + email)
BCI Verification  →  BCI registry API / state bar council integration
Database          →  PostgreSQL (user profiles, votes, case history)
Hosting           →  AWS / Azure (JI's existing cloud infrastructure)
```

---

## ⚠️ Important Disclaimer

**Dhara is a legal research tool — not a substitute for a licensed advocate.**

- Section data is curated for demonstration and may not be exhaustive
- AI-generated verdict suggestions are based on general precedent patterns, not a live case-law database
- Nothing in this platform constitutes legal advice
- Advocate committee votes are advisory opinions, not legal representation
- Always verify section numbers against the official bare act
- Consult a qualified advocate before taking any legal action
- The Bar Council of India restricts non-advocates from giving legal advice — this platform is a research aid only

---

## 📋 Covered Law

| Domain | Acts / Codes |
|---|---|
| Criminal | BNS 2023 (358 sections) · IPC 1860 (511 sections) · BNSS 2023 |
| Evidence | Bharatiya Sakshya Adhiniyam 2023 · Indian Evidence Act 1872 |
| Family | Hindu Marriage Act · Special Marriage Act · Indian Divorce Act · Muslim Marriage Acts · Triple Talaq Act · PWDVA 2005 · Guardians & Wards Act · Hindu Succession Act |
| Property | Transfer of Property Act · Registration Act · Land Acquisition Act 2013 |
| Drugs | NDPS Act 1985 |
| Cyber | Information Technology Act 2000 (as amended) |
| Children | POCSO Act 2012 |
| SC/ST | Prevention of Atrocities Act |
| Finance | Negotiable Instruments Act (cheque bounce — s.138) |
| Consumer | Consumer Protection Act 2019 |
| Corruption | Prevention of Corruption Act 1988 |
| Tort / MVA | Motor Vehicles Act (MACT compensation) |
| Contract | Indian Contract Act · Specific Relief Act |
| Environment | Environment Protection Act |

---

## 🛠️ Built With

- **HTML5 / CSS3 / Vanilla JavaScript** — zero dependencies, zero frameworks
- **Anthropic Claude API** — `claude-sonnet-4-6` for live AI analysis and streaming
- **SVG animations** — scales of justice, angel, loading states
- **AllOrigins proxy** — for RSS feed fetching (LiveLaw, Bar & Bench)

---

## 📄 License

MIT License — see `LICENSE` file. You may use, modify, and distribute freely with attribution.

---

## 👨‍💻 Built by

**JI** — SRE / Infrastructure Engineer & Solo Founder, Chennai  
Cloud Training Institute · Software Product Studio  
*Production grade as a constant motto*

---

*Dhara (धारा) — the Hindi / Tamil word for a legal section or stream. Justice flows.*
