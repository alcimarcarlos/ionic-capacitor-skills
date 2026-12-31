---
name: api-data-access-laravel-backend
description: Ionic Angular HTTP access to Laravel APIs, including DTOs, interceptors, and auth errors. Use when consuming or changing backend endpoints from a mobile app.
---

# Mobile API Access

1. Confirm the real contract from the Laravel app or OpenAPI. Do not invent fields.
2. Type request/response DTOs. Map to UI models at the boundary.
3. Keep HTTP in API services. Centralize auth headers and 401/403/422 handling in an interceptor.
4. Paginate large lists. Debounce search. Do not log tokens or payloads with PII.
5. Normalize Laravel pagination envelopes already used by the project.

Use the technical identifiers already present in the API contract.
