# Nandini Ladies Tailor — Luxe edition

A standalone, responsive, static website. No package installation, external fonts, paid libraries, account credentials, or build step are required.

## Run and deploy
- Extract the ZIP. Open `index.html` in a browser or serve the folder with a local static server (for example, `python -m http.server 8080`).
- For Vercel, copy all files into the root of your existing Git repository (back up the current site first). Commit and push, then use the existing Vercel project. Framework preset: Other; no build command; output directory: project root. Alternatively create a new static project. Check your domain and deployment before switching traffic.
- The separate self-contained preview embeds all assets and scripts and can be opened in a normal browser. Some in-app file viewers disable JavaScript; use a regular browser for interaction.

## Features
- Deep plum, champagne gold and ivory reference-inspired split hero, service cards, review carousel, photo gallery and contact/booking area.
- Real procedural 3D garment meshes: rotate, front/back view, zoom, three necklines, three sleeve lengths, six colours, three surface finishes and automatic rotation. A WebGL shader path and a Canvas-based 3D compatibility renderer are included. The latter projects and shades 3D polygons, rather than swapping flat illustrations. No exact body measurements or cloth simulation are provided.
- Service detail dialogs, gallery lightboxes, keyboard controls, scroll reveals, hover perspective, reduced-motion handling, mobile menu and persistent mobile actions.
- WhatsApp prefilled enquiries to +91 96202 37002. No booking is confirmed or sent until the visitor sends the WhatsApp message and the business replies. No backend, analytics or customer records are included.
- Basic local-business structured metadata and mobile responsive layout.

## Content and assets
All visuals are synthetic style concepts or native-resolution crops of generated imagery, not real customer work, owner portraits or real shop photos. Do not upload them to Google Maps as authentic business photographs. No face appears in the site visuals. The hero's native resolution is 1448×1086; detail crops are smaller and may appear softer when enlarged. PNG assets retain available pixel data without additional lossy encoding or artificial 16K upscaling. 16K native photography and a photorealistic scanned garment model were not available. For a true production portfolio, replace these images with consented, high-resolution photographs of real garments, fabrics, and equipment. Confirm opening hours, services (including pico/zigzag), and WhatsApp availability with the owner before deployment. No invented years of experience, customer counts, prices or delivery guarantees are used.

## Verification
Chromium desktop (1440×900) and mobile viewport (390×844) browser checks passed for the Canvas 3D compatibility renderer, style controls, front/back view, generated WhatsApp messages, service selection, menu, review navigation and gallery dialogs. No JavaScript page errors were reported in those tests. The test environment disabled WebGL, so the hardware-accelerated shader path could not be runtime-verified here. Real mobile devices, Safari, live deployment and actual WhatsApp delivery were not tested. The existing Vercel deployment was not changed.
"# nandini-tailor-test" 
