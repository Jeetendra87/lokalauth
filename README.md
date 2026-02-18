# LokalAuth - Passwordless Email + OTP Login

React Native CLI app with passwordless authentication using Email + OTP. All logic is implemented locally (no backend).

## Setup

```bash
# Install dependencies (if not already done)
npm install

# iOS - Install pods
cd ios && bundle exec pod install && cd ..

# Run iOS
npm run ios

# Run Android
npm run android
```

## OTP Logic & Expiry

- **OTP length:** 6 digits
- **Expiry:** 60 seconds from generation
- **Max attempts:** 3 per OTP
- **Per-email storage:** OTP is stored per email. Each email has its own OTP record.
- **Resend OTP:** Invalidates previous OTP and resets attempt count
- **Expired OTP:** Validation fails with "expired" reason
- **Attempts exceeded:** After 3 wrong attempts, OTP is invalidated; user must request new OTP

## Data Structures

### OTP Record (per email)
```typescript
interface OtpRecord {
  otp: string;        // 6-digit OTP
  expiresAt: number;  // Unix timestamp (Date.now() + 60000)
  attempts: number;   // Validation attempts (max 3)
}
```

Stored in a `Map<string, OtpRecord>` keyed by normalized email (lowercase, trimmed). Map provides O(1) lookup and per-key isolation.

### Analytics Events
```typescript
interface LogEntry {
  event: string;      // OTP_GENERATED | OTP_VALIDATION_SUCCESS | OTP_VALIDATION_FAILURE | LOGOUT
  data: Record<string, unknown>;
  timestamp: string;  // ISO string
}
```

Stored in AsyncStorage under `@lokal_auth_events` as a JSON array.

## External SDK: AsyncStorage

**Chosen:** `@react-native-async-storage/async-storage`

**Why:** Simple, official React Native storage. Used for event logging (OTP generated, validation success/failure, logout). No external services or API keys. Satisfies the SDK integration requirement with minimal setup.

**Usage:** Events are logged to AsyncStorage for analytics. Each log appends to a stored array.

## GPT vs Self-Implementation

- **GPT assisted:** Project structure, navigation setup, AsyncStorage API usage, TypeScript types
- **Self-implemented:** OTP business logic (per-email, expiry, attempts), session timer with useRef to prevent re-render reset, cleanup on unmount, edge case handling (expired, invalid, attempts exceeded)

## Screens

1. **Login** – Email input, Send OTP (shows OTP in alert for demo)
2. **OTP** – 6-digit input, Verify, Resend OTP
3. **Session** – Start time, live duration (mm:ss), Logout

Timer uses `useRef` for start time so it does not reset on re-render. `setInterval` is cleared on unmount.
