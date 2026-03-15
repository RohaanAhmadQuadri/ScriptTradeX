<div align="center">

# ⬡ ScripTradeX

### India's First Centralised B2B Duty Credit Scrip Exchange Platform

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-3.1-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://sqlite.org)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

<br/>

> *Replacing phone calls, brokers, and Excel sheets with a transparent, verified, and escrow-protected digital exchange.*

[🚀 Get Started](#-getting-started) · [✨ Features](#-features) · [🎬 Demo Flow](#-demo-flow) · [🗺️ Roadmap](#-roadmap)

</div>

---

## 📌 Problem Statement

India's exporters receive **Duty Credit Scrips** (RoDTEP, ROSCTL) as government rebates on export taxes. These scrips can offset import customs duties — but most exporters **can't use them directly** and are forced to sell through unorganised brokers, phone calls, and Excel sheets.

Importers constantly seek scrips to reduce duty burdens but have **no verified, transparent platform** to find them.

**The result:** A fragmented, opaque, and fraud-prone secondary market worth **thousands of crores annually.**

**ScripTradeX solves this** — a centralised, verified, escrow-protected B2B marketplace for trading duty credit scrips.

---

## 🔗 Blockchain Relevance

> This problem statement maps **directly** to blockchain architecture.

While ScripTradeX is built on Flask + SQLite for MVP speed, every core component is a natural fit for blockchain:

| ScripTradeX Component | Blockchain Equivalent |
|---|---|
| Gov Registry Verification | ICEGATE as a trusted on-chain oracle |
| Scrip Ownership Transfer | Immutable NFT-based ledger entry |
| Escrow Engine | Smart contract auto-executing on conditions |
| Commission Deduction | Programmatic on-chain fee at settlement |
| Penalty System | Smart contract enforced fine on delay |
| Transaction History | Append-only distributed ledger |
| Double-Selling Prevention | Cryptographically impossible on-chain |

**Production blockchain roadmap:**
- Scrip issuance → ERC-1155 tokens on a permissioned chain
- Escrow → Solidity smart contract with automatic release conditions
- ICEGATE → Chainlink oracle feeding verified scrip data on-chain
- Double-selling fraud → mathematically impossible on-chain

---

## ✨ Features

<details>
<summary><b>🏠 Landing Page</b></summary>

- Animated dark hero section with floating orbs and dot grid overlay
- Platform tagline, feature pills, and dual CTA buttons
- Stats bar — scrips available, active companies, fee, escrow protection
- 6 USP cards with hover animations and colour-coded accent bars
- 4-step "How It Works" flow with gradient progress line

</details>

<details>
<summary><b>🔐 Authentication</b></summary>

- Split login portal — separate Seller and Buyer panels with toggle tabs
- Password protection (demo password: `demo123`)
- Eye icon toggle for password visibility
- Role-based session management

</details>

<details>
<summary><b>🏭 Seller Dashboard</b></summary>

- Gradient stat cards — Active Listings, Pending Enquiries, Total Deals
- Tabbed interface — Listed Scrips and Deal Activity
- List New Scrip via modal — select from gov registry, set ask price
- ICEGATE scrip verification before listing
- Confirm or Reject buyer enquiries directly from dashboard
- Settle button appears when funds are held in escrow

</details>

<details>
<summary><b>🏢 Buyer Dashboard</b></summary>

- Gradient stat cards — Wallet Balance, Open Demands, Total Deals
- Place Demand form — scrip type, min/max value, min days to expiry
- Instant matchmaking engine — returns best matches ranked by discount
- Matched scrip cards with face value, ask price, savings highlight, expiry
- Deal Activity tracks full pipeline
- Penalty Notices section for settlement delay fines

</details>

<details>
<summary><b>🛍️ Marketplace</b></summary>

- Public listing of all active verified scrips
- Filters — scrip type, min/max value, min days to expiry
- Colour-coded scrip type badges (RoDTEP = blue, ROSCTL = pink)
- Direct Lock & Buy for logged-in buyers

</details>

<details>
<summary><b>🔐 Escrow Engine</b></summary>

- Full state machine: `BUYER_INTERESTED → SELLER_CONFIRMED → FUNDS_HELD → SETTLED`
- Cancellation at any stage with automatic scrip relisting
- Buyer refund on cancellation if funds were held
- `cancelledBy` tracking — distinguishes seller rejection from buyer cancellation

</details>

<details>
<summary><b>⚠️ Penalty System</b></summary>

- **5% fine** on face value if scrip expires within 30 days at settlement
- **10% fine** on face value if scrip has already expired at settlement
- Fine automatically deducted from buyer's wallet
- Full fine ledger visible on admin panel

</details>

<details>
<summary><b>🔒 Admin Panel</b></summary>

- 6-Layer Security Infrastructure display
- Revenue Stats — Total Commission, Transaction Volume, Settled Transactions
- Commission Ledger — per-transaction breakdown with 1% deduction
- Penalty Ledger — all fines collected with reason and amount

</details>

---

## 🛡️ Security (6 Layers)

| Layer | Protection |
|---|---|
| 1️⃣ Rate Limiting | Max 10 login attempts per minute per IP |
| 2️⃣ IP Blacklist | Auto-block after 5 failed login attempts |
| 3️⃣ Input Sanitization | All POST inputs scanned for SQL injection & XSS |
| 4️⃣ Admin Protection | Secret key session required for admin panel |
| 5️⃣ Role Enforcement | Buyers cannot access seller routes and vice versa |
| 6️⃣ Request Logger | Every request logged with IP, user, and timestamp |

---

## 🔄 Escrow State Machine
```
Buyer clicks "Lock & Buy"
        ↓
  BUYER_INTERESTED ──────────────→ Seller sees enquiry in Deal Activity
        │                                    ↓               ↓
        │                               Confirm           Reject
        │                                 ↓                 ↓
        │                        SELLER_CONFIRMED       CANCELLED
        │                                 ↓           (scrip relisted)
        │                        Buyer pays via
        │                       Card / UPI / Net Banking
        │                                 ↓
        │                           FUNDS_HELD
        │                                 ↓
        │                   Fine check (5% or 10% if
        │                   scrip near/past expiry)
        │                                 ↓
        │                        Seller clicks Settle
        │                                 ↓
        └──────────────────────→      SETTLED ✅
                              (scrip transferred,
                               seller paid minus 1%,
                               fine deducted from buyer
                               if applicable)
```

---

## 🗃️ Database Schema

| Table | Key Columns | Description |
|---|---|---|
| `users` | uid, company, role, balance | Sellers and buyers with wallet |
| `gov_registry` | scripId, type, faceValue, expiryDate, currentOwnerUid, status | ICEGATE mock registry |
| `listings` | listingId, scripId, sellerId, askPrice, discountRate, status | Active scrip listings |
| `transactions` | txnId, escrowStatus, cancelledBy, finedAmount, fineReason | Full escrow + fine tracking |
| `buyer_demands` | demandId, scripType, minValue, maxValue, minExpiryDays | Matchmaking parameters |
| `notifications` | uid, message, type, read | Platform notifications |

---

## 🗂️ Project Structure
```
ScripTradeX/
│
├── run.py                        # App entry point
├── seed_data.py                  # Database seeding (8 sellers, 8 buyers, 17 scrips)
├── requirements.txt              # Python dependencies
├── .env                          # Environment variables (never commit)
│
└── app/
    ├── __init__.py               # App factory, blueprint registration
    ├── config.py                 # Config from .env
    ├── db.py                     # SQLite connection
    ├── utils.py                  # login_required decorator
    │
    ├── routes/
    │   ├── auth.py               # Landing, Login, Logout
    │   ├── seller.py             # Seller dashboard, list/delist scrip
    │   ├── buyer.py              # Buyer dashboard, place demand
    │   ├── marketplace.py        # Public marketplace with filters
    │   ├── escrow.py             # Full escrow state machine
    │   └── admin.py              # Admin panel
    │
    ├── services/
    │   ├── gov_registry.py       # Scrip verification (ICEGATE mock)
    │   ├── matchmaking.py        # Demand → listing matching engine
    │   ├── escrow.py             # Escrow business logic
    │   ├── commission.py         # 1% commission calculator
    │   └── fine.py               # 5–10% penalty engine
    │
    ├── templates/
    │   ├── landing.html
    │   ├── base.html
    │   ├── login.html
    │   ├── seller_dashboard.html
    │   ├── buyer_dashboard.html
    │   ├── marketplace.html
    │   ├── payment.html
    │   ├── escrow_status.html
    │   └── admin_dashboard.html
    │
    └── static/
        └── main.css              # Stripe-inspired design system
```

---

## 🚀 Getting Started

### Prerequisites
- Python 3.10+
- pip

### Installation
```bash
# 1. Clone the repository
git clone https://github.com/UjjawalKr-01/ScripTradeX.git
cd ScripTradeX

# 2. Create virtual environment
python -m venv venv

# 3. Activate
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

# 4. Install dependencies
pip install flask python-dotenv

# 5. Create .env file
echo FLASK_SECRET_KEY=scriptradex-secret-key > .env
echo FLASK_ENV=development >> .env
echo DATABASE_PATH=scriptradex.db >> .env

# 6. Seed the database
python seed_data.py

# 7. Run
python run.py
```

Open → **http://127.0.0.1:5000**

---

## 🔑 Demo Credentials

| Role | Companies | Password |
|---|---|---|
| 🏭 Seller | Alpha Exports → Theta Spices (8 sellers) | `demo123` |
| 🏢 Buyer | Global Imports → Pinnacle Importers (8 buyers, ₹50L–₹1Cr wallet) | `demo123` |
| 🔐 Admin | Visit `/admin/login` directly | No password needed |

---

## 🎬 Demo Flow
```
1. Visit http://127.0.0.1:5000       → Landing page
2. Click "Enter Platform"            → Login page
3. Login as Seller (demo123)         → List a scrip, set ask price below face value
4. Login as Buyer  (demo123)         → Place demand → matches appear → Lock & Buy
5. Login as Seller                   → Deal Activity tab → Confirm
6. Login as Buyer                    → Deal Activity tab → Pay Now
7. Login as Seller                   → Deal Activity tab → Settle
8. Visit /admin/login                → Commission + Penalty ledger
```

---

## 💡 Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python Flask |
| Database | SQLite (production → PostgreSQL) |
| Frontend | Bootstrap 5 + Jinja2 |
| Fonts | Syne (headings) + DM Sans (body) |
| UI Style | Stripe-inspired design system |
| Auth | Flask session-based |
| Security | Custom middleware (6-layer) |

---

## 🗺️ Roadmap

- [ ] Real ICEGATE API integration
- [ ] PostgreSQL migration
- [ ] Blockchain — ERC-1155 scrip tokens on permissioned chain
- [ ] Smart contract escrow (Solidity)
- [ ] Chainlink oracle for ICEGATE verification
- [ ] Real payment gateway (Razorpay / Stripe)
- [ ] Push notifications
- [ ] Mobile app (React Native)
- [ ] KYC / AML compliance layer
- [ ] Multi-language support (Hindi, Gujarati, Tamil)

---

<div align="center">

### 👨‍💻 Built with ❤️ for India's EXIM Ecosystem

*ScripTradeX addresses a real, high-value gap in India's trade finance infrastructure.*

**© 2025 ScripTradeX · All transactions escrow-protected**

</div>
