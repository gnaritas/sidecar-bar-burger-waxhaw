# DEPLOY — sidecar-bar-burger-waxhaw

- Project: onsmalltalk-fleet-5 (`d26b7ebe-7e42-4325-90b8-0d5a9c8479ff`), ws "Ramon Leon's Projects"
- Service: `sidecar-bar-burger-waxhaw` (`8c03fdb7-855f-41f9-9db6-624f04b75138`)
- Domain id: `79c82a7d-401b-40b5-b76e-dac14051b3db` → `sidecar-bar-burger-waxhaw-demo.up.railway.app`
- White-label demo: `https://sidecar-bar-burger-waxhaw.onsmalltalk.com` (wildcard-router, map entry added 2026-12-21, router deploy `11d926e6`, healthz `mapped:201`)
- Repo: github.com/gnaritas/sidecar-bar-burger-waxhaw (public, no secrets)
- Deploys: `37d241af` (initial, Brevo var auto-redeploy), `af748087` (final, h1 semantics fix)

## Env
- `BREVO_API_KEY` set from `~/.hermes/secrets/brevo_smtp_key.txt` line 2, from `xkeysib` onward (label-prefix trap avoided). Key value [REDACTED]. Setting the var auto-triggered the redeploy on the fleet project.

## Proofs (final container, 2026-12-21)
- `/open?t=…-fleetcheck` → 200, image/gif, 43B ✓
- `x-robots-tag: noindex, nofollow` on HTML responses ✓
- `/healthz` → 200 ✓
- relay proof: `POST /contact` → **303** → /thanks on first probe after key set (Brevo accepted; `MAILSENT` implies relay OK) — re-probed 303 after final deploy ✓
- live `style.css` md5 == local md5 (artifact identity) ✓
- `_verify.py` PASS (0 fails 0 warns); curl walk all pages 200 + content-type; /bogus → 404 ✓
- render-sweep 16/16 PASS @1280+@390; OpenRouter vision battery 14 CLEAN + 2 MAP-BLANK (artifact: embed resource `google.com/maps?q=…&output=embed` curl -L → 200; nav-gap claim disproven by rect: 6px uniform); map iframe count=1 ✓
- railpack.json provider=node pinned ✓

## Photos status (photos-first gate)
- shop_photos.py rc6 NOMATCH: GBP search window carried the shop name but detail resolved `Sip & Cinder` (different business) — 5-day-old shop has no own Google listing yet.
- No own FB/IG page indexed (search: only homonyms Philadelphia/Wilmington-NC-chain/SD/OKC/Charlotte bartending).
- Emmet's (sister) homepage: zero "sidecar" mentions. Emmet's IG/FB unverified (login walls).
- Consequence: gallery recheck card `Site gallery add` (wake 12-27 ET); pitch HOLD until ≥3 own photos on page (12-03 photos-first ruling).

## Photos status UPDATE 2026-12-27 (gallery card t_8101a4de)
- OWN GBP LISTING NOW LIVE: detail resolved `Sidecar Bar & Burger` (exact full-name match; fid 0x88542b00025fe783:0xdec472db4df813df; 401a E South Main St, Waxhaw NC 28173 — site facts carry 401, one-char unit-suffix drift, same block). 2 photos on listing, receipt sites/sidecar-bar-burger-waxhaw/photos/photos_receipt.json (sha256 verified).
- Signage vision-check: photo-1 = interior chalkboard "SIDECAR BAR & BURGER" (exact); photo-2 = exterior BEER & WINE board + circular SIDECAR logo (ring text illegible at full-res crop; no conflicting business name). No HOLD.
- Injected via scratch copy of shop_photos_inject.py with floor lowered 3→2 (canonical script hard-gates <3; card t_8101a4de step-3 contract says inject rc5 FEW-PHOTOS). Deploy 426fd094 SUCCESS, commit 7798d6b (gallery-sole), INJECT-OK: gph-sec live, 2/2 assets 200 image/jpeg on BOTH hosts (wildcard subdomain + -demo), robots OK, healthz 200, /open pixel 200 gif + Railway log line OK, _verify OK.
- Pitch STILL HOLD: 2 < 3 per photos-first ruling. 12-28 wake re-runs shop_photos.py first (listing is 11 days old and growing); ≥3 → inject + t1 per wake contract; still 2 → re-park +7d per contract step 5.
