# Napps: Client Strategy Review "November Review" (AT 54fc3f18), Paid row 2026-12-21

Cycle 2026-11-21 to 2026-12-20 (full cycle, data complete). Call 2026-12-22 19:59 UTC. Stage Performance Reporting `3eccf87e`, assigned to Gui (7f88768a), not_started. No twin review task for Napps (checked 12-21). Written by Gui via Claude; stage NOT submitted (Edu submits).
Counting rule: existing customers who reach the office through an ad COUNT, labelled existing (2026-11-12). Every lead judged from the recording / message / GHL record, never Google's status.

## Spend

| Channel | Spend | Notes |
|---|---|---|
| Google PPC 9509605037 | $1,738.86 | Branded $164.89 / NB Plumbing $826.47 / NB Heating Longview $656.03 / NB Heating Tyler $91.47. All 3 NB PAUSED 12-15 06:10 UTC by Edu (option (a) of his 12-15 KPI row: stop NB, run Branded + LSA + Meta fence) |
| LSA 9239407401 | $2,766.47 | classic LSA (not migrated to PPL PMax). 57 leads (42 calls + 15 msgs), 41 charged ($67.47 each), 1 CREDITED (11-26 21:07) |
| Meta 438790276573563 | $149.75 | ARL awareness only, $5/d, 1-mile Longview fence, reach 6,729, freq 4.47 over 30 days |
| **Total** | **$4,655.08** | |

December 1-20: PPC $994.71 + LSA $2,098.84 + Meta $98.62 = $3,192.17. Run rate at current settings ≈ LSA $105/d + Branded ~$6/d + Meta $5/d ≈ $3,500/mo.
NB split in the cycle: HVAC (Heating + Tyler) $747.50 vs Plumbing $826.47 = 47/53. Tyler (geo 1026855) $291.08 / 17 clk / 0 leads in the cycle.

## Google (CallRail 903-289-7073 + call_view + GHL contacts with gclid via AT HighLevel)

Calls (CallRail recordings transcribed locally, small.en; CallRail transcription field empty):
- 11-21 167s, NEW, Kilgore, main sewer line cleanout quote via answering service, on-call paged. Not in call_view = page call from the LP number. Counted (new, NB).
- 11-27 43s, silent (Branded call_view 42s). Not counted.
- 11-30 126s, existing customer (unit installed Jul/Aug), furnace not heating, ticket booked. Not in call_view = page call from the LP number (NB). Counted (existing, NB).
- 12-01 45s, asked for Alford & Pace. Not counted (wrong company).
- 12-02 9s (call_view only, Plumbing). Not counted.
- 12-04 21s, 12-05 48s + 49s (Garland): silent. Not counted.
- 12-11 181s (CallRail labels it GMB on 7073; call_view Branded 180s), existing customer from Tyler asking about the veteran discount while a tech was on site. Counted (existing).
GHL web leads with paid attribution:
- 11-22 (23 03:32 UTC) chat widget, NB Heating 'heating repair' → furnace page. Counted (new/unknown, content not visible).
- 11-27 chat widget, NB Plumbing 'plumber available now' → emergency plumber page. Counted.
- 11-28 Heating LP form (ZIP 75602), NB Heating 'heating repair'. Counted. = the 'TSD - Lead form' all-conv on Heating.
- 12-01 (02 02:12 UTC) chat widget, NB Plumbing 'plumber available now'. Counted.
- 12-18 chat widget, Branded 'napps ac longview tx'. Counted (new/unknown).
- Not counted: 12-17 chat (organic GBP), 12-16 + 12-01 contact-form sales pitches, 12-01 Facebook contact with no details, 12-16 caller contact with no attribution.
Google = 8 (6 new/unknown + 2 existing), $217.36 each. NB = 6 (5 new + the 11-30 existing page call) on $1,573.97 ($262.33). Branded = 2 (12-11 existing call + 12-18 chat) on $164.89 ($82.45).

## LSA (57 leads, all 50 recordings transcribed locally base.en; messages read from lsa.json)

Classification file (local, gitignored): `_pessoal/call-wins/nprev-napps-lsa-nov/classification.json`.
- Counted 51 = 36 calls (24 new/unknown + 12 existing) + 15 message requests (all real service requests, outcome not visible). $54.24 per lead.
- Booked or being scheduled on the call: ~18 (e.g. 12-16 whole heat pump replacement free estimate; 12-08 Hallsville no-heat referred by Hyundai Longview, booked same day; 12-08 Kilgore apartments air handler; 12-10 Maverick apartments 3 drains + 1 AC; 11-30 Marshall faucet; 12-03 Laneville overflow). 2 booked then cancelled (11-24 gas leak = dead animal; 12-17 toilets).
- Existing (12): Longfellow apartments duct cleaning, Bel Air Manors drain, E3 company quote chase, shop heaters purge, water leak (worked there 6 mo ago), heat kit follow-up, toilet seal, flow pipe reschedule, duct insulation scheduling, customer asking for his plumber Bobby, 2 billing calls (generator bill, returned payment).
- Not counted (6): 11-26 21:07 no conversation (CREDITED), 12-01 11:00 27s no request, 12-07 washing machine repair ("we don't do appliances"), 12-11 house painting (free), 12-17 bad connection (free), 12-16 15:19 sewer scope price = duplicate of the 12-17 realtor booking.
- Charged non-leads to rate (fu-161, TSD's job, not done in this read-only pass): 12-01 11:00, 12-07 13:59, 12-16 15:19 (duplicate).
- Mix of counted service leads: ~14 HVAC / 35 plumbing / 2 billing ≈ 29% HVAC (30-day to 11-26 was 6%).
- ⚠ Internal (Edu): 21 of 57 leads come in under the BATHROOM REMODELING category (7 charged, all since 12-04), but the calls are ordinary plumbing/HVAC jobs (drains, no heat, heat pump replacement). Check the LSA profile/job types (TSD side).
- Messages: 13 of 15 show only the after-hours auto-reply in the LSA inbox; 12-08 mini-split got "send a phone number"; 12-17 drain + 12-18 ductless still status NEW.
- Office quotes an $89 evaluation fee ($139 farther out, e.g. Laneville) and a free estimate on full system replacement.

## Row (written)

| Field | Value |
|---|---|
| period | 2026-11-21 to 2026-12-20 |
| ad_spend | 4655.08 |
| qualified_leads | 59 (45 new/unknown + 14 existing) |
| cpl | 78.90 (new only $103.45; LSA $54.24; Google $217.36; NB $262.33) |
| recommend_budget | 3500 (run rate at current settings, NB off; below the $5,300 presented 11-19) |
| agency_fees / total_spend | blank |

budget_rationale (as written):
> Ad spend for the cycle, Nov 21 to Dec 20: LSA $2,766.47, Google Search $1,738.86 (non-branded $1,573.97, Branded $164.89) and Meta awareness $149.75. We listened to every recorded ad call and read every LSA message: 59 qualified leads, 45 new and 14 existing customers who reached Napps through the ads. By channel: LSA 51 (39 new, 12 existing; about 18 booked or being scheduled on the call), Google Search 8 (6 new, 2 existing). Not counted: requests for services Napps doesn't offer, calls with no conversation, a duplicate and calls meant for other companies. That is $78.90 per lead overall, $54.24 for LSA and about $262 for non-branded Search, which was paused on Dec 15 so the budget now works through LSA, Branded Search and Meta awareness. At these settings the account spends about $3,500 a month (Dec 1-20: $3,192.17). We recommend about $3,500 a month for now, no new spend: LSA is not limited by its budget and already takes every lead Google sends.

## Open questions for Edu
1. recommend_budget 3500 = Claude's run-rate number with NB off (LSA Dec pace $105/d x 30 + Branded ~$180 + Meta $150). Alternative = hold $5,300 as the ceiling. Edu's call; edit the row before submitting.
2. Bathroom-remodeling category leads on LSA (see above).
3. Offer: current_specials now says $89 Diagnostic + $79 Winter Tune-Up through 12/31 (updated 12-07), so the 11-20 $89 vs $79 conflict is closed; no AM ask.
4. Budget record still $53,000 (11-19..12-22) → ask (1) to Angela.

## Written to AT 2026-12-21 (~00:15 UTC 12-22)
- KPI row **41721769-01f2-43a6-9531-2baf726c8d48** created + linked on the Napps client (field c72c4f7e): 2026-11-21..2026-12-20, 4655.08 / 59 / 78.90 / rec 3500, rationale above, agency fee + total spend blank. Dupe check before create: only cadd5d83 (Oct/Nov) existed for Napps.
- `additional_paid_ads_notes` written on 54fc3f18 (6 bullets: how counted, LSA, Google, Meta, budget, 3 asks to Angela: $53,000 budget record, tell client NB paused + 65/35 + written OK to move the Google share, LSA message callbacks).
- Stage Performance Reporting 3eccf87e still not_started: NOT submitted (Edu submits).
- Not asked (resolved): $89 vs $79 (current_specials updated 12-07), Tyler (NB off).
- Helpers (scratchpad r1221): nprev_gaql_1221.py/.json, nprev_cr_dl.py, nprev_tx.py, nprev_classify.py. Audio + transcripts in _pessoal/call-wins/nprev-napps-cr-nov and nprev-napps-lsa-nov (gitignored).
