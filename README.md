# TikTok Pro project website

This repository currently contains a static project landing page.

## Current state
- `index.html` is the public landing page.
- No APK is included or distributed.
- No authenticated admin panel or release API is configured.
- The download control stays disabled until an authorized release is ready.

## Cloudflare deployment
Connect this repository to a Cloudflare Pages project using the Git integration:
- Production branch: `main`
- Build command: leave empty
- Build output directory: `/`

If the existing Cloudflare deployment is a manually uploaded Worker/Assets deployment, connecting this repository to GitHub does not automatically change that existing deployment. The Cloudflare project must be connected to this repository in its own Git integration settings.

## Admin panel requirements
A real admin panel must not rely on browser-only storage or a hard-coded password. Before enabling one, configure:
1. Cloudflare Pages Functions (or a Worker API) for server-side routes.
2. Cloudflare D1 (or another database) for release metadata.
3. Cloudflare Access or a properly implemented authentication provider.
4. Server-side authorization checks for every write operation.

Do not put API tokens, passwords, or service-role keys in frontend files or this repository.

## App distribution
Only publish an APK when you have the legal right to distribute it and can verify its origin and integrity. A website admin panel can manage website releases and metadata; it cannot remotely change features inside an already-built APK without supported app/backend integration.
