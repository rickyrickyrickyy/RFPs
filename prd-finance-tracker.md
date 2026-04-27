# PRD — AI-Powered Personal Finance Tracker

**Product codename:** Ledger  
**Author:** Ricky  
**Date:** 2026-04-27  
**Status:** Draft v1.0

---

## 1. Problem Statement

Managing personal finances across HK and mainland China means juggling at least six separate payment systems: Google Pay (multiple cards), Octopus, PayMe HK, Alipay, WeChat Pay, and Taobao orders. Each lives in its own app with no unified ledger. Crucially, some spending is personal while other spending must be submitted for work reimbursement — but there is no automated way to tag, track, or export those two streams. The manual effort of reconciling this across apps, currencies, and categories is high enough that it often doesn't happen at all.

---

## 2. Goals & Success Metrics

| Goal | Metric |
|---|---|
| Capture all transactions automatically | ≥ 95 % of transactions ingested within 24 h without manual entry |
| Correct reimbursable/personal classification | ≥ 90 % accuracy on first auto-tag, improvable via user feedback |
| Reduce time to prepare reimbursement report | From ~30 min/month → < 5 min |
| Multi-currency display | All amounts shown in both native currency and HKD equivalent |
| Minimal friction | No manual entry required for standard Google Pay / Alipay / PayMe flows |

---

## 3. Users & Context

Single primary user (Ricky), based in Hong Kong with frequent mainland China exposure.

**Payment sources and their characteristics:**

| Source | Currency | Reimbursable? | Integration difficulty |
|---|---|---|---|
| Google Pay — Work card | HKD / multi | Yes, always | Medium — Android notification |
| Google Pay — Personal card | HKD / multi | Never | Medium — Android notification |
| Octopus | HKD | Sometimes | Hard — no public API |
| PayMe HK | HKD | Never (friend payments) | Medium — Android notification |
| Alipay | CNY | Sometimes | Medium — Android notification |
| WeChat Pay | CNY | Sometimes | Medium — Android notification |
| Taobao orders | CNY | Often | Medium — order email / notification |

---

## 4. User Stories

### 4.1 Transaction capture
- As Ricky, when I tap to pay with Google Pay, the transaction is automatically recorded so I don't have to log it manually.
- As Ricky, when I add money from or spend on my Octopus card, the event is captured even though Octopus has no API.
- As Ricky, when I receive a PayMe payment notification, it is logged as an outgoing personal payment.
- As Ricky, when I pay in China via Alipay or WeChat Pay, transactions are captured and converted to HKD.
- As Ricky, when a Taobao order ships and is charged, it is captured and pre-tagged as likely reimbursable.

### 4.2 Classification & tagging
- As Ricky, the app automatically distinguishes which Google Pay card was used (work vs. personal) and pre-tags accordingly.
- As Ricky, I can override any tag (reimbursable ↔ personal) with one tap.
- As Ricky, I can add a note or photo receipt to any transaction.
- As Ricky, the AI learns from my corrections and improves future auto-tagging.
- As Ricky, I can create custom categories (e.g., "Transport", "Meals", "Office supplies").

### 4.3 Reporting & reimbursement
- As Ricky, I can generate a reimbursement report (PDF or CSV) for all work-tagged transactions in a date range.
- As Ricky, the report includes: date, merchant, amount (native + HKD), payment method, category, and any attached receipt.
- As Ricky, I can see a monthly summary split into personal vs. reimbursable spend.
- As Ricky, I can see spending breakdowns by payment source and by category.

### 4.4 Multi-currency
- As Ricky, all CNY transactions are shown with HKD equivalent (live or daily FX rate).
- As Ricky, I can see my total monthly spend in HKD regardless of original currency.

---

## 5. Architecture Overview

```
┌────────────────────────────────────────────────────────┐
│                  Android Companion App                  │
│  (Notification Listener Service + Octopus NFC reader)  │
└───────────────┬────────────────────────┬───────────────┘
                │  parsed events (JSON)  │  Octopus NFC read
                ▼                        ▼
┌──────────────────────────────────────────────────────────┐
│                      Backend API                         │
│  (FastAPI / Node — transaction ingestion, AI pipeline)   │
│                                                          │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────────┐  │
│  │  Parser /    │  │  AI Tagger   │  │  FX Service   │  │
│  │  Normaliser  │  │  (LLM + rules│  │  (daily rate) │  │
│  └──────────────┘  └──────────────┘  └───────────────┘  │
│                                                          │
│  ┌──────────────────────────────────────────────────┐    │
│  │            Database  (SQLite / Postgres)          │    │
│  └──────────────────────────────────────────────────┘    │
└────────────────────────────┬─────────────────────────────┘
                             │  REST / WebSocket
                             ▼
┌──────────────────────────────────────────────────────────┐
│                   Web Dashboard (Next.js)                 │
│  Transactions · Reimbursement reports · Charts · Settings│
└──────────────────────────────────────────────────────────┘
```

---

## 6. Data Ingestion — Integration Design Per Source

### 6.1 Google Pay (primary path)
**Method:** Android Notification Listener Service  
- Google Pay pushes a rich notification on every tap-to-pay and online charge: merchant name, amount, last 4 digits of card.
- The last-4-digits field is the key: map known card fingerprints to "work card" or "personal card" at setup time.
- Notification text follows a predictable template; regex or lightweight NLP extracts: `{amount}`, `{currency}`, `{merchant}`, `{card_last4}`.

**Fallback:** Gmail receipt parsing (Google sends email receipts for online Google Pay purchases).

### 6.2 Octopus
**Method A — Notification listener:** The Octopus app sends a notification on every tap: "Paid HK\$X.XX — balance HK\$Y.YY". Parse amount and remaining balance.  
**Method B — NFC card reader (best balance visibility):** Android can read the Octopus card transaction history via NFC (`android.nfc.tech.IsoDep` with Octopus APDU commands). This gives the last ~20 transactions without needing the app open.  
**Reimbursable tagging for Octopus:** Since the same card is used for both, rely on merchant name + time-of-day heuristics plus user confirmation prompts for ambiguous entries.

### 6.3 PayMe HK
**Method:** Android Notification Listener  
- PayMe sends "You paid [Name] HK\$X.XX" notifications.
- Always tagged personal (payment to friend).
- Optionally parse recipient name for the note field.

### 6.4 Alipay & WeChat Pay
**Method:** Android Notification Listener  
- Both apps push "Payment successful: ¥X.XX at [merchant]" notifications.
- CNY → HKD conversion applied automatically.
- Merchant name used by AI to guess category and reimbursability.

### 6.5 Taobao
**Method A — Email parsing:** Taobao/Alibaba sends order confirmation and payment emails. Parse sender (`notify@taobao.com`), subject, and body for order amount and items.  
**Method B — Notification listener:** Alipay handles Taobao payment; notification is identical to a regular Alipay payment but merchant is "淘宝" or "天猫". Flag these as likely-reimbursable and prompt user.

### 6.6 Bank credit card statements (supplemental)
**Method:** CSV/PDF import  
- User exports statement from bank app and uploads.
- Backend normalises and deduplicates against already-captured transactions.
- Useful as a monthly audit pass to catch anything the notification listener missed.

---

## 7. AI Classification Pipeline

```
Raw transaction event
        │
        ▼
  Rule layer (deterministic)
  ─ Google Pay work card last4 → reimbursable = true
  ─ PayMe to friend → reimbursable = false, category = "P2P"
  ─ Merchant in user-built blocklist → always personal
        │
        ▼
  LLM classifier (only when rules are inconclusive)
  ─ Input: merchant name, amount, time, payment method, category history
  ─ Output: {reimbursable: bool, category: string, confidence: float}
  ─ Model: GPT-4o-mini (low latency, low cost per call)
        │
        ▼
  Confidence threshold
  ─ ≥ 0.85 → auto-apply, no prompt
  ─ 0.60–0.85 → apply but surface in "Review needed" queue
  ─ < 0.60 → leave untagged, notify user
        │
        ▼
  User feedback loop
  ─ Every correction is stored and re-used as a few-shot example
  ─ Periodic re-classification of low-confidence past entries
```

---

## 8. Web Dashboard — Key Screens

### 8.1 Transaction Feed
- Chronological list, newest first
- Each row: date/time · payment source icon · merchant · amount (native + HKD) · category chip · reimbursable badge
- Inline quick-edit: tap category or toggle reimbursable without opening full detail
- Filter/search bar: by source, date range, category, reimbursable status, currency

### 8.2 Transaction Detail
- Full merchant info, map pin if available
- Receipt photo attachment
- Notes field
- AI confidence indicator and reasoning
- "Similar transactions" sidebar (help user batch-tag)

### 8.3 Dashboard / Summary
- This month: total personal · total reimbursable · pending review count
- Spend-by-category donut chart
- Spend-by-source bar chart
- Monthly trend line
- CNY / HKD breakdown

### 8.4 Reimbursement Report Builder
- Date range picker
- Select which reimbursable entries to include
- Export as: PDF (formatted expense report) or CSV
- PDF template: company-ready table with subtotals by category
- Attach receipt images inline in PDF

### 8.5 Settings
- Payment sources: register card last-4 digits and label them
- Reimbursement rules: define rules (e.g., "any transaction at 7-Eleven → personal")
- FX rate source: auto (fetched daily) or manual override
- Notification permissions and Android app pairing status
- Data export: full database export (JSON / CSV)

---

## 9. Android Companion App

The notification listener is the core data collection mechanism. It requires a minimal Android app that:

1. Requests `BIND_NOTIFICATION_LISTENER_SERVICE` permission (requires user to grant in Android settings > Notification access)
2. Runs a persistent foreground service
3. Filters notifications by package names:
   - `com.google.android.apps.walletnfcrel` (Google Pay)
   - `com.octopus.android` (Octopus)
   - `hk.com.hsbc.payme` (PayMe)
   - `com.eg.android.AlipayGphone` (Alipay HK/CN)
   - `com.tencent.mm` (WeChat)
4. Sends parsed events to the backend API over HTTPS (with local queue if offline)
5. Optional: NFC background read for Octopus card

**Implementation note:** This companion app can be built as a React Native app (same codebase as a potential mobile dashboard) or as a minimal native Android service if we want to avoid React Native overhead. A hybrid approach — React Native for UI, native module for the notification listener service — is the recommended path.

---

## 10. Tech Stack Recommendation

| Layer | Choice | Rationale |
|---|---|---|
| Backend API | FastAPI (Python) | Fast dev, great for AI integrations, async |
| Database | PostgreSQL + SQLite (dev) | Reliable, supports JSON columns for raw payloads |
| AI/LLM | OpenAI GPT-4o-mini | Low cost, good at merchant classification |
| FX rates | Open Exchange Rates API (free tier) | HKD/CNY/USD daily rates |
| Web frontend | Next.js + Tailwind CSS | Fast, great for dashboards |
| Charts | Recharts or Tremor | React-native charting |
| Android app | React Native + native notification module | Cross-platform, one JS codebase |
| PDF export | WeasyPrint (Python) or Puppeteer | Expense report generation |
| Auth | Simple JWT (single user) or Clerk | Low-friction single-user setup |
| Deployment | Docker Compose (self-hosted) or Railway/Render | Personal tool, keep it cheap |

---

## 11. Data Model (Core Tables)

```sql
transactions
  id              UUID PK
  source          ENUM (google_pay, octopus, payme, alipay, wechat, taobao, manual)
  amount_native   DECIMAL
  currency_native CHAR(3)         -- HKD, CNY, etc.
  amount_hkd      DECIMAL         -- converted at time of ingestion
  fx_rate         DECIMAL
  merchant        VARCHAR
  merchant_normalized VARCHAR     -- cleaned/lowercased for matching
  card_last4      VARCHAR(4)      -- for Google Pay
  reimbursable    BOOLEAN
  category        VARCHAR
  notes           TEXT
  receipt_url     VARCHAR
  raw_notification_text TEXT      -- original notification string
  ai_confidence   DECIMAL
  ai_reasoning    TEXT
  user_corrected  BOOLEAN DEFAULT false
  created_at      TIMESTAMP
  transacted_at   TIMESTAMP

reimbursement_rules
  id              UUID PK
  field           VARCHAR         -- 'merchant', 'source', 'card_last4'
  operator        VARCHAR         -- 'equals', 'contains', 'starts_with'
  value           VARCHAR
  reimbursable    BOOLEAN
  category        VARCHAR
  priority        INT

card_profiles
  id              UUID PK
  last4           VARCHAR(4)
  label           VARCHAR         -- "Work card", "Personal card"
  default_reimbursable BOOLEAN

reimbursement_reports
  id              UUID PK
  title           VARCHAR
  date_from       DATE
  date_to         DATE
  transaction_ids UUID[]
  generated_at    TIMESTAMP
  file_url        VARCHAR
```

---

## 12. Security & Privacy

- All data stored locally or on a private server — no third-party SaaS has access to raw transaction data
- Backend API is private (no public exposure unless user explicitly opens it)
- Notification listener does not store full notification bodies long-term — only the parsed structured fields
- API key for OpenAI is stored as server-side env var; transaction text sent to OpenAI is merchant name only (not full notification), minimising PII exposure
- FX API calls contain no user data

---

## 13. Out of Scope (v1)

- Budgeting / spending limits / alerts
- Investment / savings tracking
- Crypto
- Shared expenses / splitting (beyond tagging PayMe as P2P)
- Multi-user
- iOS companion app (Android notification listener is the v1 path; iOS restricts this)
- Direct bank API integration (Open Banking APIs vary and require FI partnerships in HK)

---

## 14. Phased Delivery Plan

### Phase 1 — Core (MVP)
- Backend API: transaction ingestion endpoint, manual entry
- PostgreSQL schema + migrations
- Rule-based classifier (card last4, source-level rules)
- Web dashboard: transaction feed + detail view
- CSV bank statement import
- Basic monthly summary

### Phase 2 — Android Notification Listener
- React Native Android companion app
- Notification listener service (Google Pay, Alipay, WeChat, PayMe, Octopus)
- Real-time push to backend
- Offline queue

### Phase 3 — AI Classification
- GPT-4o-mini integration for merchant tagging
- User feedback loop + few-shot memory
- Category auto-suggestion

### Phase 4 — Reporting
- Reimbursement report builder (PDF + CSV export)
- Receipt photo attachment
- Dashboard charts (donut, bar, trend)

### Phase 5 — Polish & Octopus NFC
- Octopus NFC card reader in companion app
- Taobao email parsing
- Bulk batch-tag UI
- Data export

---

## 15. Open Questions

1. **Hosting preference:** Self-hosted (Raspberry Pi / NAS / VPS) or cloud (Railway, Render, Fly.io)? Affects database backup and uptime strategy.
2. **Android device model:** The notification listener companion app needs to always run in the background. Some Android manufacturers (Huawei, Xiaomi, OnePlus) aggressively kill background services — need to know device to advise on battery optimisation settings.
3. **Reimbursement report format:** Does your company have a specific expense claim template? If so, we can build the PDF generator to match it exactly.
4. **Octopus integration depth:** Do you want NFC card reading (requires tapping your Octopus card to your phone periodically), or is notification parsing sufficient?
5. **WeChat Pay scope:** WeChat Pay in China only, or also Hong Kong? (WeChat Pay HK is a separate product with different package name.)
6. **Alipay HK vs Alipay CN:** Do you use both the HK and CN versions of Alipay?

---

*End of PRD v1.0*
