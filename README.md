# HOMEKART

Mobile-first marketplace frontend for the existing Supabase project.

## Included
- Supabase email/password sign-up, login, session restore and logout
- Live approved-product catalogue with search and physical/digital filters
- Local cart and wishlist
- Buyer order requests (not payment processing)
- Seller application flow
- Seller product submission; listings remain pending until moderation
- Super-admin UI recognition uses the trusted `app_metadata.role` claim only

## Backend
Uses the existing Supabase project `daspltfeswgrzmpugmwq` and its existing marketplace tables. The browser contains only the Supabase publishable key. Never put a service-role or secret key in this repository.

## Deploy on Render
Create a Render Static Site connected to this repository. Build command: leave blank. Publish directory: `.`. The site entry point is `index.html`.

## Current limitations
- No payment gateway, shipping provider, tax/compliance workflow, or automated refunds.
- Order submission creates a seller order request; it does not charge a customer.
- Digital file purchase verification and protected downloads are not wired to the UI yet. A private storage bucket alone does not provide a complete paid-download workflow.
- Super-admin privileges must be assigned securely by a trusted server-side process. Never add a client-side role editor.
- Test authentication, RLS and seller workflows with separate test accounts before public launch.

## Safety / privacy
Do not commit passwords, service-role keys, private customer data, or real customer order exports. Use test accounts while developing.
