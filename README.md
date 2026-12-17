# Don Miguel Taquerías: demo site

Demo website concept for **Don Miguel Taquerías**, 1911 S Austin Ave, Georgetown, TX 78626, (512) 521-1216. Breakfast taqueria, 4.9 on Google with about 100 reviews, and no website of its own.

Plain HTML, CSS and JS, no build step. Preview with `python3 -m http.server` and open http://localhost:8000.

## Built in
- **Live open/closed status** and today highlighted in the hours table, computed in Georgetown (Central) time. The owner edits one file: `data/hours.json` (holidays and a banner message go there too).
- **Motion:** staggered scroll reveals and count-up numbers, all switched off under `prefers-reduced-motion`.
- **Accessibility:** semantic landmarks, skip link, keyboard menu (Escape closes), labelled form with inline errors, AA contrast. axe-core scan: 0 violations on desktop and mobile.
- **Security:** strict Content-Security-Policy (no inline script/style, no third-party hosts), self-hosted fonts, headers in `_headers` (Netlify/Cloudflare) and `vercel.json`. Forms have a honeypot and client-side checks; they are demo-only and send nothing. Wire to a real endpoint and validate on the server before launch.
- **Images:** optimized WebP photos from the public Google Maps listing (contributor shots). Swap for the owner's own photos or get permission before launch.

## Pain points it answers
- No menu or prices anywhere online: a full menu with **breakfast / lunch / drinks tabs** that open on the right meal for the time of day.
- Nothing says what they serve or when: big "6 AM" message, live open/closed, hours table.
- Office and group orders mean phone tag: a **call-ahead order form** for dozens.

## Look
Unbounded (display) + Figtree (text). Cobalt, marigold and chile red, a sunrise feel for an early-morning taqueria.

## To confirm (marked * on the site)
- Every price is a placeholder. Menu items come from reviews (bacon, sausage, chorizo, chicken fajita; lunch menu mentioned).
- Lunch start time (11 AM) and items like barbacoa and carne guisada are guesses.
- Hours from the Google listing: Mon–Fri 6–3, Sat 7–1, Sun 8–1.
