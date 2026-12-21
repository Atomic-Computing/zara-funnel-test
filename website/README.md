# zara-alhayat.com – site structure (draft)

- `/` – main website (index.html, img/)
- `/going-viral/` – VIRAL funnel (opt-in + thank-you with Masterclass offer); `/viral/` redirects there (query kept)
- `/monetization/` – Creator Money Toolkit opt-in (draft; freebie PDF and webhook not built yet) + Masterclass thank-you
- `/dubai/` – Dubai opt-in (10 Mistakes freebie) + thank-you; webhook and paid offer not connected yet
- `/shop/` – today's site from zara-alhayat.com, moved unchanged (not in this repo; Sarim's code)

Not live. Settings are the consts at the bottom of each page's script.

Go-live: remove the `noindex` meta from `/`, `/going-viral/`, `/monetization/`, `/dubai/` opt-in pages (keep it on thank-you pages), set PREVIEW_DEMO=false, fill the webhook/checkout consts.
