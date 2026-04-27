# Product Requirements Document (PRD)

## Personal finance tracker with reimbursement support (HK / China payment mix)

**Document status:** Draft for implementation planning  
**Last updated:** 2026-04-27  
**Owner:** Product owner (you)  
**Working title:** Finance Copilot (placeholder)

---

## 1. Executive summary

Build a **Cursor-friendly** personal finance application that **captures spending events** from the user’s real payment behavior—primarily **Google Pay**, **Octopus**, and occasionally **Alipay**, **PayMe HK**, **WeChat Pay**, and **Taobao**—and maintains a **ledger** that separates **reimbursable** vs **personal** spend, supports **friend reimbursements** (PayMe), and surfaces **audit-ready exports** for expense claims.

**Core insight:** Fully automatic “read every payment app API” is often **not available** or **not reliable** across HK/China ecosystems. A practical v1 combines **notification-based capture** (where permitted) with **manual confirmation**, **rules**, and optional **bank/card CSV** import—then uses **AI in Cursor** (and/or in-app) to classify, reconcile, and explain anomalies.

---

## 2. Problem statement

The user spends through multiple rails with **overlapping purposes** (personal vs reimbursable):

| Channel | Typical use | Classification challenge |
|--------|-------------|---------------------------|
| Google Pay | Multiple cards: one for reimbursable, one for personal | Must map **card → default intent**; still allow overrides |
| Octopus | Mixed reimbursable / personal | Often **no merchant detail**; needs user hints or patterns |
| PayMe HK | Pay friends | Usually **P2P**, not “expense”; may still need tracking |
| Alipay / WeChat Pay | China spending | Currency (CNY), merchant strings, **cross-border** context |
| Taobao | Purchases, often reimbursable | Order totals, shipping, **partial refunds** |

Today this requires **memory**, **screenshots**, and **spreadsheet discipline**. The product should reduce that burden while staying **honest about automation limits** (especially on iOS vs Android).

---

## 3. Goals and non-goals

### 3.1 Goals (ordered)

1. **Single ledger** of transactions with amount, currency, timestamp, merchant (if known), payment rail, and **classification** (personal / reimbursable / P2P / unknown).
2. **Default routing rules** (e.g. “Google Pay card ending 1234 → reimbursable by default”).
3. **Low-friction capture**: notification parsing + optional imports + quick manual add.
4. **Reimbursement workflow**: mark submitted/paid, attach receipt links, export CSV for employer/accountant.
5. **Cursor integration**: repo or export folder the user can open in Cursor; AI can read schema + prompts to help **reconcile** and **clean data** without trapping secrets in chat logs unnecessarily.

### 3.2 Non-goals (initial phases)

- Tax advice, investment tracking, budgeting “envelopes” beyond simple category totals.
- Unauthorized scraping of bank or payment apps; **no** credential storage without a deliberate, reviewed security design.
- Guaranteed 100% automation on every rail (platform and vendor constraints).

---

## 4. Target users and primary scenarios

### 4.1 Primary user

One primary account (you), HK-based spending with **HKD** and **CNY** contexts, frequent **reimbursement** reporting.

### 4.2 Key scenarios (acceptance-oriented)

1. **Google Pay charge** arrives → app creates a **draft transaction** → default class from **card mapping** → user can **confirm or override** in one tap.
2. **Octopus tap** notification → draft transaction with **best-effort merchant** → user picks **personal vs reimbursable** (or rule by time/location if later).
3. **PayMe to friend** → recorded as **P2P**; excluded from reimbursable totals unless explicitly flagged.
4. **Taobao / Alipay** → CNY amount captured; user links to **reimbursement batch** or project code.
5. End of month: export **HKD reimbursable**, **CNY reimbursable**, with **receipt URLs** and **submission status**.

---

## 5. Functional requirements

### 5.1 Data model (minimum entities)

- **Transaction**: id, occurred_at, amount, currency, merchant_raw, merchant_normalized (optional), rail (`google_pay` | `octopus` | `payme` | `alipay` | `wechat` | `taobao` | `bank_import` | `manual`), status (`draft` | `confirmed`), classification (`personal` | `reimbursable` | `p2p` | `unknown`), notes, receipt_urls[], external_fingerprint (for dedupe).
- **Payment instrument**: id, display_name, last4, rail, **default_classification**, active.
- **Rule**: conditions (contains text, rail, instrument, currency, regex), action (set classification, set category, set tag).
- **Reimbursement claim** (optional v1.1): id, period, status (`draft` | `submitted` | `approved` | `paid`), list of transaction ids.

### 5.2 Capture mechanisms

| Mechanism | Description | Priority |
|-----------|-------------|----------|
| **N1. Notification listener (Android)** | Foreground service or post-notification capture; parse templates per app | P0 for Android |
| **N2. iOS** | No generic notification API for third parties; use **Shortcuts automation** → share sheet → API, or **manual** / **CSV** | Document as gap; P1 workaround |
| **I1. Bank / card CSV import** | User exports from bank; map columns | P0–P1 |
| **I2. Google Pay activity export** | If user periodically exports activity (where available) | P2 |
| **M1. Manual entry / quick add** | Amount, rail, class | P0 |

### 5.3 Classification and rules engine

- **Instrument-level defaults** (e.g. specific Google Pay card → reimbursable).
- **Text rules** on notification body (merchant keywords, “Octopus”, “PayMe”, Alipay patterns).
- **User overrides** always win; show **audit trail** of override vs rule (lightweight: “source: rule X” / “source: user”).

### 5.4 Multi-currency

- Store **original currency + amount**; optional **display currency** (HKD) using **user-provided** or **daily** FX rate source (configurable). v1 can be **manual FX** for simplicity.

### 5.5 Dedupe and merging

- Fingerprint from `(rail, timestamp_bucket, amount, normalized_snippet)`.
- If bank import overlaps notification, **merge** into one transaction with **two evidence records**.

### 5.6 Reporting and export

- Filters: date range, rail, class, currency, merchant contains.
- CSV export with columns aligned to typical employer templates (configurable column mapping in v1.1).

### 5.7 Cursor-oriented workflow

- **Human-readable export** (e.g. `data/transactions.jsonl` or SQLite file + `schema.sql`) in a **gitignored** folder for privacy.
- **Prompt library** in repo: “reconcile last 7 days”, “find unknown merchants”, “summarize reimbursable CNY”.
- Optional: small **CLI** (`pnpm finance reconcile`) that validates data and prints summaries for AI consumption.

---

## 6. Non-functional requirements

### 6.1 Privacy and security

- **Local-first** preferred: DB on device or self-hosted server; secrets not embedded in repo.
- If cloud sync: E2E encryption **or** explicit threat model (“trusted server”) documented.
- **PII minimization**: do not store full card numbers; last4 only.

### 6.2 Reliability

- Notification templates **change**; parser failures should **fall back** to draft + “needs review” without silent wrong classification.

### 6.3 Accessibility and UX

- **Review queue** is the home screen: “N drafts need confirmation.”
- One-tap **personal / reimbursable / p2p** on a draft.

---

## 7. Technical architecture options

Pick one primary path for v1; keep interfaces so others can be added.

### Option A — **Android capture app + local DB + optional sync**

- Kotlin/Android: NotificationListenerService, Room/SQLite, export/sync.
- Best fit for “notifications from Google Pay / Octopus / PayMe / Alipay” on Android.

### Option B — **Cross-platform app (Flutter/React Native) + platform-specific plugins**

- Faster UI iteration; still need **native** notification modules on Android.

### Option C — **No mobile app v1**: CSV/manual + Shortcuts webhook

- Fastest to ship; least automatic; good if you are on **iOS** or want **zero** notification permissions.

**Recommendation for your stated sources:** **Option A or B** if primary phone is **Android**; add **Shortcuts** path for iOS parity.

**Cursor’s role:** Not a runtime on the phone; use Cursor for **server** (if any), **schema**, **prompts**, **scripts**, and **data hygiene** against exports.

---

## 8. Phased roadmap

### Phase 0 — Design spike (1–2 days of engineering time equivalent)

- Validate notification payloads for **each app** on your device (redacted samples).
- Decide **Android vs iOS** primary and legal/privacy stance for cloud.

### Phase 1 — MVP

- Manual add + CSV import + instrument defaults + rules + review queue + export.
- Android notification capture **for at least one** rail end-to-end (likely Google Pay or Octopus first).

### Phase 2

- Additional rails + dedupe/merge + reimbursement claims + receipt URLs.

### Phase 3

- Smarter merchant normalization, optional self-hosted sync, Taobao order email/forward parsing (if feasible).

---

## 9. Open questions (need your answers to lock v1)

1. **Primary phone OS** (Android vs iOS) and whether you can run a **small Android helper** (e.g. old device) just for capture.
2. **Bank/card CSV**: which issuers you can export from (HK banks often allow CSV/PDF).
3. **Reimbursement reporting**: required columns (project code, GL, VAT, etc.)?
4. **Cloud vs local-only**: is cross-device sync required on day one?
5. **Languages** in notifications (EN/ZH) and whether merchant names should be **bilingual** in exports.

---

## 10. Success metrics

- **≥ 80%** of monthly spend volume **captured** (notification + import) within 48h of occurring, excluding intentional cash.
- **Median time** to clear review queue **< 2 minutes per day**.
- **Zero** silent misclassification for high-risk rails (flag uncertain as `unknown`).

---

## 11. Risks and mitigations

| Risk | Mitigation |
|------|------------|
| Notification text changes | Versioned parsers + “parser health” dashboard + drafts |
| iOS cannot read other apps’ notifications | Shortcuts/share + bank CSV |
| Octopus lacks merchant | User defaults, tags, optional location later |
| Sensitive data in git | `.gitignore` data dir; separate secrets store |
| AI hallucinations in Cursor | AI only proposes edits; rules engine is deterministic |

---

## 12. Appendix — integration reality check (high level)

- **Google Pay / PayMe / Octopus / Alipay / WeChat:** Public APIs for arbitrary personal transaction pull are **generally not** available to hobby developers; treat **notifications**, **exports**, and **bank feeds** as the practical channels unless you adopt **Open Banking** where supported and permitted.
- **Taobao:** Often best captured via **Alipay** notifications, **order export**, or **email**; expect **manual linking** for v1.

---

## Next step after PRD approval

1. Answer **Section 9** open questions.  
2. Lock **Phase 1** scope (especially Android vs CSV-first).  
3. Produce **technical spec**: DB schema, notification parser interface, repo layout, and MVP screens.

When you are ready to build, we can scaffold the repo (e.g. `apps/android-capture`, `packages/core`, `data/.gitignore`) and implement Phase 1 in Cursor.
