# Proud Pops: Client Strategy Review "November Review" (cycle 2026-11-06 to 2026-12-05)

AT task: https://app.agencytitan.com/tasks/instance/f2fde363-f0d3-46de-a6a4-28fb4e6a369f (auto-created 11-28, Schedule & Intake completed by Angela 11-30 14:23 UTC).
Stage: Performance Reporting (Gui, 7f88768a), NOT submitted. Call 2026-12-07. No twin task seen.
Built 2026-11-30 by Gui via Claude. **PROVISIONAL: data through 11-29.** Refresh after the cycle ends (12-05), before the 12-07 call.
Pulls (scratchpad r1130, read-only): `pprev_pull.py` (spend by campaign, daily, conv by action+date, call_view, change_event, budgets, IS), `pprev_ce.py` (change_event old/new 11-23..11-30), `pprev_mtd.py` (Nov 1-29). LSA: `call-wins/pull_lsa.py` into `_pessoal/call-wins/proud-pops-1130-{main,elec,hvac}/` + local faster-whisper small.en (22 recordings).

## KPI row (Client Performance KPIs) = record 2dd37edd-9878-44e0-b511-73f3e06fe32f

Linked to the client field c72c4f7e (relationship f68ade70). Dupe check first: no Proud Pops row for 11-06 existed (last PP rows: 73060891 10-16..11-14, bbedb9e0 10-02..10-31).

| Field | Value |
|---|---|
| period_start_date / end | 2026-11-06 / 2026-12-05 |
| ad_spend | 18709.36 (data 11-06..11-29) |
| agency_fees | 5000 (carried from the earlier AM-filled rows) |
| total_spend | 23709.36 |
| qualified_leads | 93 = Search 57 + LSA 36 |
| cpl | 201.18 (Search $234.74, LSA $80.81) |
| recommend_budget | 25000 (keep the cap; Edu 11-20 "o budget planejado e 25k"; fu-054 11-12 "budget stays") |

budget_rationale (as written):
> PROVISIONAL: data through Nov 29, refreshed before the Dec 7 call. Keep the $25k/mo cap. Nov 6 to 29: $18,709 ad spend (Search $13,380, Local Services $2,909, YouTube awareness $2,420 since Nov 18) and 93 qualified leads at $201 each: Search 57 ($235), Local Services 36 ($81, every call and message reviewed, 8 non-requests removed, 4 existing customers kept). Search calls from Nov 15 on are counted as tracked until their call review is added. Plumbing and HVAC Search were paused Nov 23 (Plumbing $1,983 for 3 leads, HVAC $1,152 for 2); Local Services carries plumbing. Electrical ($269 per lead, $200 target from Nov 30) and Branded ($52) carry Search. November lands about $21.5k; at current settings December runs about $22k to $23k, under the cap.

`additional_paid_ads_notes` written to Angela (applied 11-30), text = scratchpad `r1130/pprev_notes.txt`: headline, spend, leads, LSA review, changes, pacing, 2 asks (LSA text requests no inbox reply; Dilley customer complaint).

## Spend 11-06..11-29 (3 accounts) $18,709.36

- PPC 1051843378 $18,055.95: Search Electrical $9,147.64 (362 clk, CPC $25.27, IS 49%, lostB 18, lostR 33), Plumbing $1,982.99 (137 clk, IS 25%, paused 11-23), HVAC $1,151.81 (56 clk, IS 25%, lostR 75, paused 11-23), Branded $1,097.93 (152 clk, CPC $7.22, IS 81%); in-account LSA $2,255.72; YouTube NB $1,210.01 + SA $1,209.85.
- LSA electrician 7261668241 $314.96; LSA HVAC 6621969129 $338.45.
- Excluded: My Favorite Service 9815330464 $41.82 (Smart campaign paused 11-09).
- Halves: 11-06..11-14 Search $6,090.82 + LSA $1,152.71; 11-15..11-29 Search $7,289.55 + LSA $1,756.42 + YouTube $2,419.86.
- Nov 1-29 (3 accts) $20,715.43; 11-30 partial $732.35 (PPC) → November ≈ $21.5k.
- Live now: Branded $50/d (Target IS), Electrical $375/d (Max Conv, **tCPA $200 set by Edu 11-30 06:55** + PHRASE negs tesla, generator), YouTube SA + NB $100/d each, LSA main $714.29/d budget field.

## Qualified leads 93

**Search 57** (Google tracked 60 = First Time Phone Call 27 + Calls from ads 19 + Website lead 14 incl. 3 Branded forms that sit in all_conversions only).
- Forms 14: Electrical 10, Branded 3, Plumbing 1 (careers excluded). Not verifiable by transcript, counted as is.
- 11-06..11-14 calls, from the October review transcripts (call-wins-log.md): 9 recorded first-time 60s+ calls → 7 counted (6 new: 11-06 dryer outlet open, 11-09 radio caller booked 11-12, 11-10 generator inlet booked, 11-10 breaker open, 11-12 water heater booked, 11-13 smoke detectors open; 1 existing: 11-08 warranty callback) + 2 removed (11-10 job seeker, 11-12 Power Home admin). Plus 7 call-button calls 60s+ (call_view) unrecorded, counted.
- 11-15..11-29 calls: **NOT transcribed** (17 First Time Phone Call + 12 call-button 60s+ per call_view), counted as tracked. Reason: Gui's CallRail key gets 403 on the Proud Pops account 533681324 and `.env.callrail.proudpops` exists only on Edu's machine; AT has no CallRail integration for the client.
- Not counted: TSD - Website Call taps (61), Repeat Phone Call (13), GBP/organic.
- By campaign (Google real-lead count): Electrical 34 ($269), Branded 21 ($52), Plumbing 3 ($661; incl. the 11-10 job seeker), HVAC 2 ($576; 11-16 calls, unreviewed).

**LSA 36 of 44 leads** (main 34 / electrician 5 / HVAC 5; 38 charged). Detail in lsa-call-wins-log.md (2026-11-30 section).
- 4 new booked (11-06 P-trap + WH flush, 11-06 duct cleaning, 11-12 two toilets, 11-25 Dilley drain + camera), 4 existing customers (11-17 member backflow cap, open; 11-23 filter change booked 11-24; 11-23 member accepts $303 toilet repair for 11-30; 11-23 check of a unit installed last week, booked same day), 28 open new requests, 8 removed.
- Removed: 11-11 review-seller spam (not charged), 11-19 appointment confirmation (charged), 11-25 appointment-time check (not charged), 11-18 wrong company (not charged), 11-17 5s no conversation (not charged), 11-07 Saturday-fee hang-up (charged), 11-11 Christmas lights car wash (charged, already rated), 11-17 property manager the company won't serve (charged).
- Messages: 27 of 44; all 15 message leads since 11-16 (14 main + 1 electrician) have NO advertiser reply in the LSA inbox; all show NEW.

## Notes for Edu (not in the AM notes)
- **Transcript pass incomplete:** Search calls 11-15..11-29 (Website pool first-time 60s+) need Edu's CallRail key (`fields=transcription`); call-button 210-225-5767 recording was OFF as of 11-13 (12 calls 11-15..11-29 unreviewable if still off). Refresh with 11-15..12-05 transcripts before the 12-07 call. Oct review verified rate on Search calls was ~80%, so Search 57 may drop by ~5-8.
- **fu-161 rating candidates (charged non-leads):** main 352712453 (11-19 appointment check), electrician 350310158 (11-07 Saturday fee), 352778511 (11-17 property manager; company-policy decline = SERVICE_RELATED per the rating map, not bad). 351353602 already rated (FAIL_OVER_THRESHOLD 11-19).
- Recommended budget 25000 = the cap Edu confirmed 11-20. The 11-23 HVAC/Plumbing pause and 11-30 tCPA $200 were not logged with a reason; if Edu wants December below $25k (e.g. match the ~$22-23k run rate) change recommend_budget before submitting.
- Dilley complaint: lead 354316320 (calls 3418772531, 3418658800, 3418660360, 3419924018 on 11-30): told no payment at the visit, tech pushed $800/financing, no camera report, Mike Munoz never called back. Put in the AM notes as a client-ops item.
- Overlap: AT cycle 11-06..12-05 overlaps the October cycle 10-16..11-14 by 9 days (11-06..11-14 counted in both rows); said in the notes.

## Status
- [x] KPI row 2dd37edd created + linked (11-30)
- [x] additional_paid_ads_notes written (11-30), read back applied
- [ ] Stage NOT submitted (Edu submits). Still not_started in AT after the writes.
- [ ] Refresh row + notes with 11-06..12-05 and the Search transcript pass, 2026-12-06 (before the 12-07 call)
