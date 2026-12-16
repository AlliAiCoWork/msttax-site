# msttax-site
Main Street Tax & Accounting website (msttax.com). Static site deployed on Vercel (project `mainstreet-tax`); the repo root is the deployed site.

- `index.html` — home page (pricing, services, FAQ, GHL booking calendar embed "Get a free quote today")
- `intake.html` — new client intake form (-> n8n `mainstreet-intake`)
- `upload.html` — secure document upload (-> n8n `mainstreet-upload`)
- `voice/inbound.xml`, `voice/goodbye.xml` — Telnyx voicemail call-flow
- `vercel.json` — `cleanUrls` so `/intake` and `/upload` work
- `logo.svg`, `logo-mark.svg` — brand assets

Pushing to `main` deploys to production on Vercel.
