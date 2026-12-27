Site gallery add: Sidecar Bar & Burger — own photos not yet indexed; re-verify GBP 12-27

Origin: build card t_96b7ea93 (site BUILT + DEPLOYED 2026-12-21; banked, NOT pitched — photos-first gate 2026-12-03 ruling). Slug: sidecar-bar-burger-waxhaw. Demo: https://sidecar-bar-burger-waxhaw.onsmalltalk.com (mapped:201) + https://sidecar-bar-burger-waxhaw-demo.up.railway.app. Deploys row exists (service 8c03fdb7-855f-41f9-9db6-624f04b75138, project fleet-5 d26b7ebe-7e42-4325-90b8-0d5a9c8479ff) — shop_photos_inject.py order is satisfied.

WHY THIS CARD: t1 pitch HOLDs until >=3 own photos on the demo pages (food shop; zero-photo demos = stated reason owners won't pay). As of 2026-12-21 own photos exist nowhere:
- shop_photos.py --slug sidecar-bar-burger-waxhaw --biz "Sidecar Bar & Burger" --city "Waxhaw NC" -> rc6 NOMATCH (window carried the name; detail resolved 'Sip & Cinder' fid=0x88542bf655d2ba4b:0xd2cca2da00f84ed3 — DIFFERENT business, fail-closed correct; 5-day-old shop, own GBP listing not yet live).
- Web search: no Waxhaw Sidecar FB/IG page (only homonyms: @thesidecarbar Philly, ssg_sidecarbar Wilmington NC chain, sidecarbarsd, sidecarfw, sdcrbar OKC, facebook.com/p/Sidecar-100064995874931 = Charlotte bartending service).
- emmetsnc.com homepage: zero "sidecar" mentions. Emmet's IG/FB: login-walled anonymous, unverified.

WAKE = 2026-12-27T07:30:00-05:00 (shop-local ET; owner: Jason Teller, email info@emmetsnc.com):
1. Re-run shop_photos.py (same flags; allow up to 240s). If rc0/rc5 with count>=3: verify receipt detail_name overlaps 'Sidecar Bar & Burger' FULL name (generic-token homonym trap: treat mismatch fail-closed even at rc0), vision-check storefront signage BEFORE inject (signage reading a different business name = HOLD, log rebrand-verify).
2. If good: python3 ~/.hermes/profiles/websites/skills/websites-build/scripts/shop_photos_inject.py --slug sidecar-bar-burger-waxhaw (it commits+pushes+redeploys itself, <=4 photos <=150KB each + gph-sec gallery + /open fleetcheck pixel). Prove gph-sec + >=3 /assets/shop/ refs + every asset 200 image on BOTH demo hosts. Comment receipts on t_96b7ea93 and unblock/park-adjust so its 12-28 wake can pitch (its body already carries the pitch recipe). Complete this card.
3. If rc5 FEW-PHOTOS (1-2): inject what exists but flag on t_96b7ea93 that count<3 still HOLDs the pitch per ruling; complete with receipts.
4. If still rc6 NOMATCH: comment 'own photos still absent 12-27' on t_96b7ea93 and complete — the build-card wake (12-28) decides the owner-ask path (photo-ask as first touch via info@emmetsnc.com, or park 7d per photos-first doctrine; NEVER inject Emmet's-storefront or press-copyrighted photos without explicit ruling).
Never send any owner mail from this card except the none case — t1 pitch belongs to t_96b7ea93's send wake.
