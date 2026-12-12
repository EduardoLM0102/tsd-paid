# All Seasons AC: Client Strategy Review "Nov Review" (AT 0e1041fe), Paid row FINAL 2026-12-08

Cycle 2026-11-08 → 2026-12-07, call 2026-12-09 (14:26 UTC). Stage Performance Reporting `36cdf97e`, assigned to Gui (7f88768a). Row + notes written, stage NOT submitted (Edu submits).
⚠ Twin: "November Review" 233f0783 (same cycle, call 12-09 13:27 UTC). **Edu worked the review there on 2026-12-07**: he rewrote row 4b1a6665 (20:53 UTC, data through the afternoon of Dec 7) and wrote his own notes on 233f0783, which is now at Host Review Call with Angela. 0e1041fe is the leftover copy: close one of the two in the UI.
Counting rule: 2026-11-12 (existing customers who reach the office through an ad COUNT, labelled existing). Every lead judged from the transcript / message text, not Google's status.

| Field | Value | Source |
|---|---|---|
| KPI row | **4b1a6665-77c6-41ff-b969-30ff74cbf08a** (linked to client field c72c4f7e) | AT |
| period | 2026-11-08 → 2026-12-07 | task |
| ad_spend | **2849.02** = Google PPC 4467722415 $1,052.49 (LeadGen $411.65, MiniSplit 24050402045 $510.84, Branded 24202454875 $130.00; 122 clicks) + LSA 8655979348 $1,796.53 + Meta $0. Edu's 12-07 value was 2842.19 (PPC $1,045.66, Dec 7 partial) | Google Ads API 12-08 (`r1208/asrev_pull_1208.py`) |
| agency_fees / total_spend | blank (not on record) | |
| qualified_leads | **25** = 17 new + 8 existing (Edu's count, kept): LSA 17 (13 new, 4 existing), Google 8 (4 new, 4 existing). My own pass gives 26-28, see "Count check" | Edu 12-07 + transcripts below |
| cpl | **113.96** overall (was 113.69). LSA $106, Google $132 | |
| recommend_budget | **2900** (Edu): the current pace LSA $64/d + MiniSplit $24/d + Branded $8/d = $96/d, same daily total as before; above the $2,500 cap, needs the client's OK | Edu 12-07 |

Old provisional (11-30): 1,194.90 / 17 = 10 new + 7 existing / $70.29 / rec 2500, data through 11-29.

**Edu 12-04 11:02 (unlogged until 12-08, change_event):** LeadGen 11803942938 PAUSED; MiniSplit schedule Mon-Sat 7-20 → Mon-Fri 8-18, Max Clicks ceiling $12, 16 PHRASE/EXACT install + repair keywords (mini split installation, ductless mini split installation, mini split installers near me, mitsubishi mini split installer, heat pump installation, ductless heating installation, mini split repair, ductless mini split repair); call asset (631) 212-8021 moved MiniSplit → Branded with a Mon-Fri 8-17:30 schedule; Branded budget $5 → $8 + PHRASE neg 'climate pros'; LSA budget $50 → $64/d. On 12-08 Edu renamed MiniSplit + Branded (match by ID).
**Pacing:** Dec 1-7 all platforms $1,311.86 (PPC $250.47, LSA $1,061.39, Meta $0); November final $2,380.98. LSA billed ~$152/d vs its $64/d budget, so it will likely reach its monthly charge limit (~$64 x 30.4 = ~$1,946) mid-December and then go quiet.

Spend by day: PPC $0 on 11-08 (Sunday), $4-88/d after; LSA $0 on 11-08, 12, 15, 17, 19-24, 27-29 (bills charged leads only).

## Google 11-08..11-29 (provisional pass: 7 = 2 new + 5 existing)

CallRail agency acct, company COM63c9d59c0dfe493cbfcf088ab3d84213, `transcription` field (`r1130/asrev_cr_1130.py`, 115 calls 11-08..11-29, 16 Google Ads source / gclid) matched to `call_view` (10 ad-asset calls). Days 11-10..11-17 and 11-23..11-29 were already classified in `call-wins-log.md`; new this pass: 11-18 and 11-19 (added to the log).
- New (2): 11-18 11:18 116s call extension (MiniSplit, Floral Park, Umesh Prasad): never a customer, wants a split AC install estimate, asked to be transferred to installation, callback promised (open). 11-21 [TSD] Lead Form on Branded (GHL contact David Scupp, Paid Search + gclid, campaign 24202454875, service "AC Repair", 516 number; GHL opportunity open, activity 11-30). New vs existing not knowable from the form.
- Existing (5): 11-10 08:07+08:12 Shelley (furnace won't shut off, one contact); 11-10 10:08 reschedule; 11-10 13:30 tune-up ETA; 11-13 09:31 Robin (musty smell from an air intake, service call); 11-13 09:39 McMenamy visit ETA. The scheduling/ETA calls count the same way the Oct/Nov row counted them (row 1b309436 included reschedules/ETAs as existing); the 11-17 call log had marked McMenamy "admin, not a lead", changed here for consistency with the rule.
- Not counted (9): wrong company 11-12 Islandaire, 11-13 Nugent & Potter, 11-16 Hamptons Air, 11-19 Eagle Home Heating ("wrong number"), 11-23 Petro/Metro tech; wrong number 11-16; no contact 11-12 0s, 11-24 27s, 11-27 1s; confused 11-17 "you called me".
- Google counted 7 conversions in the window (11-10 x3, 11-17, 11-18, 11-21 form, 11-23): only 3 of them were real (11-10 Shelley, 11-18, 11-21).
- GHL (AT HighLevel contacts_search, location g1bnFuVtrOcoqhj5tUBm): 18 contacts 11-08..11-30; the only paid one is the 11-21 form. The other forms are direct/organic/ChatGPT/GBP traffic, many with Lagos/LA timezones (spam pattern), plus Facebook contacts with no form (organic social, Meta ads off).

## LSA 11-08..11-29 (provisional pass: 10 of 19 = 8 new + 2 existing)

`pull_lsa.py all-seasons-ac-lsa-nov 8655979348 2026-11-08 2026-11-29` (audio + transcripts in `_pessoal/call-wins/all-seasons-ac-lsa-nov/`, 10 new recordings transcribed small.en ~4 min; 11-11 and 11-17 reused from `lsa-call-wins-log.md`). Messages read from `message_details.text`. API shows `lead_feedback_submitted = true` on all 9 charged leads (already rated), credit_state unspecified on all.

| Created | Lead id | Type | Google status | Charged | What happened | Counted |
|---|---|---|---|---|---|---|
| 11-09 10:28 | 350866828 | message | ACTIVE | yes | Port Jefferson, boiler replacement quote (standard + high efficiency), National Grid said it leaks; office called back 11-09 + 11-18 | new |
| 11-10 08:16 | 351106884 | call 5m | ACTIVE | yes | Farmingdale, first-time customer, one of two systems dead after National Grid pipe work; booked same day 2-6 pm | new (booked) |
| 11-11 10:59 | 351372745 | call 2m | ACTIVE | yes | smart thermostat on an oil system, "we don't service oil" | no |
| 11-13 11:36 | 351972066 | message | NEW | yes | price for a residential oil burner cleaning | no (oil) |
| 11-14 13:54 | 352158970 | message | NEW | yes | gas furnace 5-10 yrs, not heating, no flame; no reply recorded | new |
| 11-16 08:51 | 352353930 | message | NEW | yes | boiler runs then stops; no reply recorded | new |
| 11-17 09:34 | 352631683 | call 2m | ACTIVE | no | Anthony, existing customer, guest house no heat, booked 1-4 pm | existing (booked) |
| 11-18 17:12 | 353017462 | message | NEW | yes | insurance restoration, HVAC wire cut, downstairs system off, needs diagnostic + written estimate; no reply recorded | new |
| 11-19 17:31 | 353221750 | call 26s | ACTIVE | no | after-hours IVR, no message | no |
| 11-23 11:14 | 353410688 | call 46s | ACTIVE | no | job seeker (Elio) | no |
| 11-23 12:53 | 353456423 | call 2m | ACTIVE | no | job seeker (HVAC tech) | no |
| 11-24 10:18 | 353643506 | call 12s | ACTIVE | no | greeting only | no |
| 11-24 15:03 | 354103965 | call 5m | ACTIVE | no | Tamika, existing maintenance-contract customer (last visit Jul 2024), pre-winter check booked Fri Dec 11 8-12, contract renewal | existing (booked) |
| 11-24 16:30 | 353766389 | call 3m | ACTIVE | no | Lincoln Tech placement office asking about hiring grads | no |
| 11-25 09:45 | 354209505 | message | NEW | yes | Benihana, Manhasset (commercial, via a contractor): vent fell from the ceiling, text/email only; no reply recorded | new |
| 11-26 09:43 | 354329755 | call 9s | ACTIVE | no | Thanksgiving closed message | no |
| 11-26 12:37 | 354354298 | message | CONSUMER_DECLINED | yes | Bay Shore boiler replacement this week, messaged other businesses too | new (consumer withdrew on Google's side) |
| 11-27 08:07 | 354085364 | call 12s | ACTIVE | no | Thanksgiving closed message | no |
| 11-27 10:04 | 354457509 | call 5s + message | ACTIVE | no | closed message, then message: Nest 4th gen on a boiler, needs a C-wire run; no reply recorded | new |

## Google 11-30..12-07 (8 Google Ads calls, CallRail transcripts `r1208/asrev_cr_1208.json` + call_view; same classification as the 12-08 entry in `call-wins-log.md`)

- New (2): 12-04 08:03 173s call extension (MiniSplit), never a customer, boiler tune-and-vac price, $195 + $240/h "a little high", will wait for her usual company in January (lost on price). 12-07 12:43 15.5 min Paid Search gclid (MiniSplit, ductless Mitsubishi page), West Babylon, Mitsubishi ductless for a 530 sq ft basement under renovation, free visit offered, caller will call back (open).
- Weak (not counted, same as Edu): 12-03 09:40 75s LeadGen, garbled, asks what the company is, gets the $195 rate.
- Not counted (5): wrong company 11-30 13:12 (Apple HVAC), 11-30 16:20 (Hartman's); oil tune-up 12-01; 5s no contact 12-02; wants to buy a furnace from a store 12-02.
- No [TSD] Lead Form conversions after 11-21 (GHL not rechecked this pass).

## LSA 11-30..12-07 (17 leads, 12 charged; `pull_lsa.py asrev-all-seasons-lsa-1208 8655979348 2026-11-30 2026-12-07`, 14 recordings transcribed small.en, messages from `message_details.text`)

| Created | Lead id | Type | Google status | Charged | What happened | Counted |
|---|---|---|---|---|---|---|
| 11-30 09:16 | 354826470 | call 4m43 | ACTIVE | no | Stack Electronics (existing commercial customer, two rooftop units installed), accounting-room thermostat sensor failing, service call put in | existing |
| 11-30 10:09 | 354477125 | call 20s | ACTIVE | no | oil burner tune-up | no (oil) |
| 11-30 11:07 | 354810781 | message | NEW | yes | replace a 275-gal oil tank | no (oil) |
| 11-30 14:19 | 354570614 | message | NEW | yes | has a quote for a Burnham Series X-2 105k BTU boiler install, wants a competing quote; no reply recorded | new |
| 11-30 15:10 | 354600551 | call 2m55 | ACTIVE | yes | landlord asking what was done on the Nov 18 no-heat visit at his rental (leak fixed, flares redone, recharged) | existing |
| 11-30 15:29 | 354606620 | call 1m07 | ACTIVE | yes | oil heat / extra hot water | no (oil) |
| 12-01 09:15 | 355083999 | message | NEW | yes | no heat in the whole home, pilot won't hold, small leak; no reply recorded | new |
| 12-01 10:07 | 355045039 | call 4m32 | ACTIVE | yes | Syosset, Aprilaire dehumidifier install plumbed to drain, survey booked Thu Dec 3 10-12 | new (booked) |
| 12-02 15:49 | 355474521 | call 1m25 | ACTIVE | yes | oil tank fill/gauge caps | no (oil) |
| 12-03 10:17 | 355594788 | call 1m37 | ACTIVE | no | wants to sell a new 6-ton Trane rooftop unit | no |
| 12-03 11:31 | 355627806 | call 15m | ACTIVE | yes | Mavis Discount Tire, Baldwin (bought Pep Boys), 12.5-ton gas rooftop down, no heat or AC, agreed to $340 first hour + card on file, service set up | new (booked, commercial) |
| 12-03 11:38 | 355560316 | call 59s | ACTIVE | yes | Bellmore, new water heater install, free estimate, "I will call you right back" | new (open) |
| 12-04 09:45 | 355757431 | call 2m45 | ACTIVE | no | ADP payroll sales | no |
| 12-04 11:29 | 355847928 | call 1m14 | ACTIVE | yes | oil heat | no (oil) |
| 12-04 13:22 | 355836706 | call 36s | ACTIVE | no | wanted King Quality (skylight leak) | no |
| 12-07 10:53 | 356242240 | call 1m20 | ACTIVE | yes | West Islip, gas furnace service call, heard $195 + $240/h, will call back | new (lost on price so far) |
| 12-07 11:36 | 356308521 | call 3m10 | ACTIVE | yes | Garden City commercial, fire alarm tie-in to HVAC shutdown, not something they do | no |

11-30..12-07: 8 real (6 new incl. 2 booked, 2 existing). Charged 12 at $1,345.19 (~$112 per charged lead); 6 charged were oil or fire alarm. `lead_feedback_submitted` true on the older charged leads; 12-04 11:29 and both 12-07 charged leads not rated yet (fu-161).

## Count check (full cycle)

- My pass: LSA 18 (14 new + 4 existing) + Google 9 (4 new + 5 existing) = 27, or 28 with the 12-03 weak call.
- Edu's 12-07 row: LSA 17 (13 new, 4 existing) + Google 8 (4 new, 4 existing) = 25. The gaps are judgment calls: Google one existing scheduling/ETA call (11-13 McMenamy or one of the 11-10 calls), LSA one new lead (likely the 11-26 Bay Shore message the consumer withdrew, or the 11-27 Nest C-wire message). Kept Edu's 25 (he wrote it and sent his notes to Angela); flagged to Edu.
- His charged-lead split checks out: 21 charged in the cycle, 7 not a fit (oil 11-11, 11-13, 11-30 x2, 12-02, 12-04; fire alarm 12-07).

## Written to AT (2026-12-08, Gui via Claude)

- **Row 4b1a6665** (update, not create): ad_spend 2842.19 → 2849.02, cpl 113.69 → 113.96, budget_rationale = Edu's text with "Provisional: data through the afternoon of Dec 7" → "Full cycle, Nov 8 to Dec 7" and Google $1,045.66 ($131) → $1,052.49 ($132). qualified_leads 25 and recommend_budget 2900 unchanged.
- **additional_paid_ads_notes** on 0e1041fe: replaced the 11-30 provisional notes with Edu's 233f0783 notes (final spend $2,849 / Google $1,052 / $132), a first line saying it is the same review, and one new ask: the 12-03 Bellmore water heater LSA caller promised a call right back. Dropped the 11-30 asks (Manhasset + Nest messages are inside Angela's Dec 4 request per Edu; 11-18 mini split callback dropped as Edu did).
- 233f0783 not touched. Stage 36cdf97e not submitted.
