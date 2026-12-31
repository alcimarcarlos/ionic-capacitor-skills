# Ionic Capacitor Skills

Canonical skills live in `skills/<name>/SKILL.md`.

Match the Ionic, Capacitor, and Angular versions already installed in the target app.

- Feature structure: `ionic-angular-architecture`
- Laravel HTTP: `api-data-access-laravel-backend`
- Native plugins: `capacitor-native-integration`
- Session/KYC/biometrics: `security-and-sensitive-data-mobile`
- Offline/SQLite: `state-and-offline-mobile`

When a feature exists in both the mobile app and its web panel, keep the behavior aligned. Keep native-only flows in the native app.

Validate with existing tests, build, and `npx cap sync` when native deps change.
