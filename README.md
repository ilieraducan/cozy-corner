# Cozy Corner Finds

Shop-the-room pages for pinterest.com/cozycornerfinds_daily.

- `config.json` — brand, links, tag
- `looks.json` — all rooms
- `build.py` — regenerates index.html and every room page
- `collage.js` — canvas collage maker (run in a pinterest.com tab)

#ad As an Amazon Associate I earn from qualifying purchases.

## User decision 12.12.2026 — OVERRIDES older instructions
- amazon.com (store pages) is blocked for Claude in Chrome. Do NOT try to open Amazon product pages or check stock/ratings.
- Every item links to an Amazon **search** with the tag (`https://www.amazon.com/s?k=<q>&tag=...`). Each item in looks.json needs a `q` (generic search words, no brand); `build.py` builds the links.
- New rooms are built fully automatically: pick pieces from current trend ideas (web search), write `role` + `q`; the picture is a style example. Page says "Similar styles on Amazon"; never brand, price or rating claims.
