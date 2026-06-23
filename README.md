# wiz - Admin Dashboard scaffold

This repository will contain the Admin Dashboard and API for a professional closing site: visitors, leads, bookings, clients, and payments (Stripe / Mobile Money integrations).

This initial commit contains a high-level scaffold. A feature branch `scaffold/admin-dashboard-2026-06-23` will be created and populated with the full scaffold.

What I will add to the feature branch:
- Backend: Express + TypeORM (TypeScript) with entities, controllers, a basic server, and SQL migration file.
- Frontend: React + TypeScript skeleton with Dashboard, Charts and Calendar components.
- Integration sample: Stripe PaymentIntent creation and webhook handler.
- Tests: basic Jest tests for a couple of routes.
- docs/psp_research.md: initial research file listing providers that claim Mobile Money (MTN/Airtel) support for Congo.

If you prefer Django instead of Node/TypeScript, tell me now; otherwise I will proceed with TypeORM + Express.
