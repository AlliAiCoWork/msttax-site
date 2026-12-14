# msttax-site
Main Street Tax & Accounting website (msttax.com)

## Production source (Vercel)
The live site on Vercel (project `mainstreet-tax`) is deployed from the `src/` folder:

- `src/index.html` — home page (pricing, services, FAQ, lead form -> n8n `mainstreet-lead` webhook)
- `src/intake.html` — new client intake form (-> n8n `mainstreet-intake`)
- `src/upload.html` — secure document upload (-> n8n `mainstreet-upload`)
- `src/voice/inbound.xml`, `src/voice/goodbye.xml` — Telnyx voicemail call-flow
- `src/vercel.json` — `cleanUrls` so `/intake` and `/upload` work
- `src/logo.svg`, `src/logo-mark.svg` — brand assets

Deploy: `cd src && vercel --prod`

The files at the repo root (`index.html`, `CNAME`, `favicon.svg`) are the original September GitHub Pages version and are no longer what production serves.
