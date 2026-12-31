---
name: security-and-sensitive-data-mobile
description: Mobile session, secure storage, biometrics, and sensitive data handling. Use when changing login, tokens, KYC, or device security.
---

# Mobile Security

1. Store tokens in the app's secure storage plugin when present.
2. Clear session data on logout. Treat 401 as re-auth, 403 as forbidden.
3. Biometrics unlock local secrets; they do not replace server authorization.
4. KYC, liveness, and documents stay in the native producer/KYC apps. Never log them.
5. Do not put sensitive tokens in URLs or analytics.
