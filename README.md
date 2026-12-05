# Lookzon ON_DEMAND Payment & Failure Recovery Flow

## 1. End-to-End Flow (Login → Mandate → Payment → Repeat / Recovery)

```mermaid
flowchart TD
    U["User Opens App / Login"] --> AS["account-status (Promise.all + DB Indexes)"]
    AS --> FAST{"In profile_links?"}
    FAST -- "Yes" --> FASTRET["<1ms Fast-Path Return"]
    FAST -- "No" --> CLAIM["Legacy Claim & Link"]
    FASTRET --> GATE{"is_premium or 48h Trial?"}
    CLAIM --> GATE

    GATE -- "Yes" --> HOME["HomeScreen (Premium Active)"]
    GATE -- "No" --> PW["Paywall (Strictly ₹990 Only)"]

    PW --> TYPE{"User Segment"}
    TYPE -- "New User" --> SUB5["Get Premium for ₹5 (cashfree-subscription)"]
    TYPE -- "PAST_DUE" --> CHK["Check Mandate / Retry Status"]
    TYPE -- "RETRY_EXHAUSTED / CANCELLED" --> PN["Pay ₹990 Now (create_pay_now)"]

    SUB5 --> FLAG{"ONDEMAND_TEST_PHONES / AB 50%?"}
    FLAG -- "No" --> PER["PERIODIC Plan (Existing Flow)"]
    FLAG -- "Yes" --> OND["ON_DEMAND Plan (Max ₹990)"]

    OND --> AUTH["₹5 Paid -> Webhook / Poll ACTIVE"]
    AUTH --> TRIAL["48h Trial Active + Atomic T=0 ₹990 Raise (+25h)"]
    TRIAL --> DEB1["01:00 AM IST Next Day: ₹990 Debit"]

    DEB1 -- "SUCCESS" --> EXT30["premium_until +30d & Next Month 01:00 AM PLANNED"]
    EXT30 --> DEB1

    DEB1 -- "FAILED (Low Balance)" --> KEEP48["Keep 48h Trial Access -> Then Lock Paywall"]
    KEEP48 --> LAD["charge_schedule 8-Step Midnight Ladder"]
    LAD --> LSTEPS["F+2 ₹990 -> F+5 ₹799 (24d) -> F+8 ₹599 (18d) -> 1st ₹990 (30d) -> 2nd 02:30 ₹399 (12d) -> 4th ₹199 (6d) -> 6th ₹99 (3d)"]
    LSTEPS -- "Any Step PAID" --> EXTPRO["Unlock Pro-Rata Days -> Next 1st/Cycle Reset ₹990"]
    LSTEPS -- "Cancelled / Exhausted" --> PN

    PN --> PNDONE["One-Time ₹990 Paid -> 30d Premium + Offer ON_DEMAND"]
    PER --> SECB["Stage 3 on 1st Payday + RETRY_EXHAUSTED Guard"]
```

---

## 2. Detailed `ON_DEMAND` Payment Failure & Recovery Flow

```mermaid
flowchart TD
    F["Cashfree Webhook: ON_DEMAND Payment FAILED"] --> DUP{"Duplicate ya Stale?"}
    DUP -- "Already FAILED/SUCCESS or Older" --> IGN["Ignore 200 OK"]
    DUP -- "New Failure" --> LOG["Save FAILED Invoice (failure_reason + category) & Mark charge_schedule FAILED"]

    LOG --> ACC{"Within 48h Trial Window? (trial_activated_at + 48h > now)"}
    ACC -- "Yes" --> KEEP["Keep is_premium = true (Profiles + Firestore) until 48h ends"]
    ACC -- "No (48h Expired)" --> REVOKE["Set is_premium = false -> App shows 'Pay ₹990 Now'"]

    KEEP --> CLS["classifyFailureAction (A5 Failure Reason)"]
    REVOKE --> CLS

    CLS -- "Mandate Cancelled / Paused / Revoked" --> STOP["Cancel all PLANNED/RAISED rows -> retry_stage=0, next_retry_date=null -> Pay ₹990 Now"]
    CLS -- "Limit Exceeded / Account Frozen" --> PAY1["Schedule 1 Try on Next 1st 01:00 AM IST (₹990) -> If fails, Pay ₹990 Now"]
    CLS -- "Technical / Timeout / Seq Mismatch" --> TECH["Retry Same Amount +25h (Non-Peak Snapped, counts in 8 attempts)"]
    CLS -- "Insufficient Funds (Default)" --> CAP{"Attempts in 30d < 8?"}

    CAP -- "No (8 Exhausted)" --> EXH["Stop AutoPay -> Pay ₹990 Now"]
    CAP -- "Yes" --> CUT{"First Failure F > 22nd of Month?"}

    CUT -- "Yes (Skip ₹799 & ₹599)" --> S5["Step 5: Next 1st Payday 01:00 AM IST (₹990 / 30d)"]
    CUT -- "No (Normal Ladder)" --> LAD["Next Step in charge_schedule"]

    LAD --> S2["Step 2 (F+2, 01:00 AM): ₹990 (30d)"]
    S2 -- "Fail" --> S3["Step 3 (F+5, 01:00 AM): ₹799 (24d)"]
    S3 -- "Fail" --> S4["Step 4 (F+8, 01:00 AM): ₹599 (18d)"]
    S4 -- "Fail (F+9 to Month End: No AutoPay)" --> S5
    S5 -- "Fail" --> S6["Step 6 (2nd, 02:30 AM): ₹399 (12d)"]
    S6 -- "Fail" --> S7["Step 7 (4th, 01:00 AM): ₹199 (6d)"]
    S7 -- "Fail" --> S8["Step 8 (6th, 01:00 AM): ₹99 (3d)"]
    S8 -- "Fail" --> EXH

    S2 -. "notice_at <= now()" .-> SCH["ondemand_scheduler"]
    S3 -. "notice_at <= now()" .-> SCH
    S4 -. "notice_at <= now()" .-> SCH
    S5 -. "notice_at <= now()" .-> SCH
    S6 -. "notice_at <= now()" .-> SCH
    S7 -. "notice_at <= now()" .-> SCH
    S8 -. "notice_at <= now()" .-> SCH
    TECH -. "notice_at <= now()" .-> SCH
    PAY1 -. "notice_at <= now()" .-> SCH

    SCH --> GUARD{"Double-Charge Guard: Already Paid in Period?"}
    GUARD -- "Yes" --> SKIP["Mark charge_schedule SKIPPED"]
    GUARD -- "No" --> API["POST /pg/subscriptions/pay"]
    API -- "400 NPCI Blackout" --> RESCH["Parse Permitted Time & Reschedule"]
    API -- "200 OK" --> RAISED["Mark charge_schedule RAISED"]

    S2 -- "SUCCESS" --> WIN["Unlock Pro-Rata Days (30/24/18/12/6/3) + Skip Remaining Ladder + Plan Next ₹990 at 01:00 AM IST"]
    S3 -- "SUCCESS" --> WIN
    S4 -- "SUCCESS" --> WIN
    S5 -- "SUCCESS" --> WIN
    S6 -- "SUCCESS" --> WIN
    S7 -- "SUCCESS" --> WIN
    S8 -- "SUCCESS" --> WIN
```

---

## 3. 8-Step Midnight Ladder Summary

| Step | When | Debit Time (IST) | Amount | Premium Days | Notes |
|---:|---|---|---:|---:|---|
| 1 | `F` (T+25h) | `01:00 AM` / T+25h | ₹990 | 30 days | Raised atomically at T=0 |
| 2 | `F + 2 days` | `01:00 AM` | ₹990 | 30 days | Catches short balance delays |
| 3 | `F + 5 days` | `01:00 AM` | ₹799 | 24 days | Skipped if `F > 22nd` |
| 4 | `F + 8 days` | `01:00 AM` | ₹599 | 18 days | Skipped if `F > 22nd` |
| – | `F + 9` to month-end | – | No AutoPay | – | Avoids mid-month cancellation spikes |
| 5 | `1st` of next month | `01:00 AM` | ₹990 | 30 days | Payday always full ₹990 |
| 6 | `2nd` of next month | `02:30 AM` | ₹399 | 12 days | 25.5h after 1st 01:00 AM |
| 7 | `4th` of next month | `01:00 AM` | ₹199 | 6 days | Post-payday step-down |
| 8 | `6th` of next month | `01:00 AM` | ₹99 | 3 days | Final AutoPay attempt |
| After | Exhausted / Cancelled | – | Pay ₹990 Now | 30 days | Paywall shows ₹990 only |

---

## 4. Core Safety Guards

- **48h Trial Protection:** Regardless of payment failure or mandate cancellation, access stays active until `trial_activated_at + 48h`, then locks behind `"Pay ₹990 Now"`.
- **Double-Charging Guard:** `ondemand_scheduler` verifies no `SUCCESS` invoice (`>= ₹100`) already covers the active `premium_until` period before calling `POST /pg/subscriptions/pay`.
- **NPCI Compliance:** Minimum `25h` pre-debit window, non-peak IST snapping (`<10 AM`, `1–5 PM`, `>=9:30 PM`), and automatic blackout timestamp rescheduling from Cashfree 400 responses.
- **Paywall Rule:** Mobile app UI always displays **₹990** only (`Get Premium for ₹5` for new users; `Pay ₹990 Now` for exhausted/cancelled users).
