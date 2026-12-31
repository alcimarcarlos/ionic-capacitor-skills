# Ionic Capacitor Skills

Canonical skills live in `skills/<name>/SKILL.md`.

Evenyx mobile apps use Ionic 8, Capacitor 8, and Angular 19/20. Match the target app.

- Feature structure: `ionic-angular-architecture`
- Laravel HTTP: `api-data-access-laravel-backend`
- Native plugins: `capacitor-native-integration`
- Session/KYC/biometrics: `security-and-sensitive-data-mobile`
- Offline/SQLite: `state-and-offline-mobile`

Keep producer app and `produtor-www` in functional parity. KYC stays native.

Validate with existing tests, build, and `npx cap sync` when native deps change.
