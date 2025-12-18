# Engineering Decisions (73)

## 2025-12-18 — Repository strategy
Decision: Use a monorepo with `/api` (Spring Boot) and `/web` (Next.js).

Why:
- Single product with tightly-coupled frontend + backend.
- Simpler local setup and documentation for an 8-week build.
- Clear boundaries still enforced by folder separation.

Alternatives considered:
- Two separate repos (api/web). Rejected to reduce overhead during solo execution.
