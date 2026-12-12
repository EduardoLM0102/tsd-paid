---
name: tsd-carey-walsh
description: "Carey & Walsh (Briarcliff Manor NY, Westchester HVAC) — new TSD client 2026-10-05; media plan Nov 2026–Jan 2027 built; no ad accounts yet; GTM build exists unpublished"
metadata:
  node_type: memory
  type: project
  originSessionId: 3b8ab64a-2a67-431e-8463-e81dcb83964f
  modified: 2026-10-05T13:26:38.269Z
---

⚑ 11-30 Nov Review e69a2be7 (call 12-03): re-verified no MCC/Meta access; notes-only to Angela written (no TSD paid ads, winter plan 3 tiers from $4k, access first), no row, NOT submitted.
**⚑ 2026-11-09 NOT A PAID CLIENT:** Angela on AT Internal Request b0e7c86b ('Request Pending Accesses (Recovery Plan)'): "Spoke to Scott - they are not doing paid ads and will not be sharing access." Task closed. Media plan Nov–Jan is moot; don't count them in paid audits or chase ad access. SEO/social work continues.


Carey & Walsh Inc., HVAC, Briarcliff Manor NY, est. 1944 (careyandwalsh.com, 914-762-9600, 24/7 emergency (347) 508-9713). AM task 2026-10-05: start paid ads, target all of Westchester County. Client was supposedly signed a while back but never surfaced to Paid.

**Edu's call:** Meta = awareness only; Google Search + LSA carry lead-gen.

**State as of 2026-10-05:** no Google Ads account under MCC 4155514468, no Meta ad account, no LSA. TSD's GTM already has the container (account 6000900042 → container 31040482 GTM-M5DW5ZN, live on the site) with a full UNPUBLISHED build in workspace 6 (Google Ads, Meta pixel, GA4, CallRail, GHL listener); live version 5 only fires GA4 G-6J3K34P4W5 + GHL listener.

**Media plan built** in `topserv-workspace/clients/carey-walsh/` (Nov 2026–Jan 2027, 3 pages, ratios Search 49 / LSA 38 / Meta 13, tiers $4k/$6k/$9k). Pre-launch gates + research in `internal-notes.md` there. Follows [[tsd-media-plan-format]]; built with Playwright since Chrome isn't on this Mac.

**Why:** heating-first market (Keyword Planner: heating searches peak Oct, high through Feb); boiler/furnace repair terms show no bid data in Westchester.

**How to apply:** before building accounts, check open questions in internal-notes.md (budget, existing LSA profile, which phone number, Putnam/Rockland, commercial scope, stale federal tax-credit copy on their site). The unnamed LSA account 8655979348 is a Long Island HVAC business, NOT Carey & Walsh.

**Correction 2026-10-18:** live v5 of GTM-M5DW5ZN is NOT just GA4 + GHL listener. It runs the full set (GA4 G-6J3K34P4W5 page_view/phone_click/email_click/generate_lead, Meta, CallRail, Ads config + Lead), but the `{{Google Tag}}` variable is the placeholder `AW-CCC`, so the Google Ads tags send nowhere. Ryan Heating GTM-KKLGGT6 has the same AW-CCC placeholder (GA4 G-EM7YF7CHZ7).
