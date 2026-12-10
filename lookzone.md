# Lookzon — New Release Log (`1.0.6+37`)

- **Version:** `1.0.6+37` (`app-release.aab`)
- **Build & Initial Rollout Date:** `7 Dec 2026`
- **100% Play Store Rollout Date:** `9 Dec 2026`
- **Status:** Live at **100%**, running cleanly with **0 bugs** (`0` cron failures, `flutter analyze` 0 issues).

---

## What Changed vs Previous Version

1. **Firebase-Only Auth (`0` Supabase MAU):**
   - Removed Supabase Auth login/signup from the app; users now authenticate **100% via Firebase Auth**.
   - Post-100% rollout, old Supabase `auth.users` logins dropped by **92%** (`824/hr` → `65/hr` from remaining un-updated installs).

2. **Win-Back Flow (`₹1` → `+25h ₹199 (6 days)` → `₹990/mo`):**
   - Added `PremiumScreen(isWinBack: true)` and checkout/verification support for ₹1 Win-Back mandates (`+25h ₹199` for 6 days, then `₹990/month`).

3. **FCM Lifecycle Topics & Notification Deep-Link:**
   - Added `FcmLifecycleService` topic auto-subscription (`lookzon_guest`, `lookzon_no_trial`, `lookzon_paid_990`, `lookzon_winback`) and `device_tokens` sync.
   - Added `winback_paywall` tap deep-link + `Notification_Opened` Mixpanel tracking.

4. **Backend (`ON_DEMAND` 90/10 + Daily Push Queues + 48-Col Sheet):**
   - `100%` new mandates on `ON_DEMAND` (`plan_1796647975173_cd8lwf`) with `10%` Ladder (`499/399/299/199`).
   - Automated daily push queues (`10 AM`–`7 PM IST`) for Win-Back, Signup-only (`no_trial`), and Guest (`51k+` devices).
   - 48-column `daily backend data` Supabase RPC + Apps Script (`1–2 AM IST`).
