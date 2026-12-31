---
name: ionic-angular-architecture
description: Ionic Angular feature structure, lean pages, and domain services. Use when creating or reorganizing mobile features, routes, or components.
---

# Ionic Angular Architecture

Evenyx apps use Ionic 8, Capacitor 8, and Angular 19/20. Match the target app. Prefer the project's current standalone or NgModule style.

1. Organize by feature: page, components, services, models.
2. Keep pages lean. Put rules in services/facades. Do not call HTTP from the page.
3. Lazy-load routes. Guard authenticated flows.
4. Cover loading, empty, error, unauthorized, and offline when the screen needs them.
5. Use OnPush and `trackBy` on long lists.

Producer app and web panel must stay in functional parity. KYC stays in the native app.
