---
name: capacitor-native-integration
description: Capacitor plugins, permissions, and web fallbacks. Use when changing camera, biometrics, storage, barcode, push, or other native APIs.
---

# Capacitor Native Integration

Detect plugins already in the app: biometrics and secure storage (producer), barcode/camera/SQLite/network (valida), Firebase messaging.

1. Wrap plugins in an adapter service with a web fallback.
2. Request the minimum permission and handle denial.
3. Keep secrets in secure storage, not Preferences, when the app already uses secure storage.
4. Run `npx cap sync` after native dependency changes.
5. Do not add a plugin the feature does not need.
