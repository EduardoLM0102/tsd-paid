# Mission Accomplished: November Review (LOCAL DRAFT, nothing written to AT)

AT task e7b88ae9-b5fc-48d6-8152-4a772393879e "November Review", stage Performance Reporting (Gui), status not_started. Cycle 2026-11-13 to 2026-12-12, call 2026-12-14 13:30 UTC (6:30 AM Arizona). AM stage completed 11-30 14:31 UTC, no intake notes.
Built 2026-11-30 (Gui, via Claude) with data through 2026-11-29: the cycle is only about half done (17 of 30 days), so the KPI row is NOT created yet.
**Refresh before the call:** pull 11-13..12-12 on 2026-12-13 (or 12-12 evening with data through 12-11), run the LSA call transcript pass and the GHL check of the Meta leads, then write the KPI row + `additional_paid_ads_notes` (Edu submits). Existing rows on the client: only 63ad875f (10-09..11-07); no row for this period yet.

## Data 11-13..11-29 (provisional)

| Channel | Spend | Leads | CPL | Source |
|---|---|---|---|---|
| Meta (Brian's acct 2671066020034494) | $1,406.40 | 12 form leads (platform count) | $117.20 | Meta MCP, campaign level |
| LSA (4904262993) | $400.94 | 6 charged (3 messages + 3 calls), + 2 uncharged 45s calls | $66.82 per charged lead | GAQL daily cost + local_services_lead |
| Google PPC (8634274092) | $0 | 0 | n/a | all campaigns paused since 2026-07-07 |
| **Total** | **$1,807.34** | **18 provisional** (12 Meta + 6 LSA) | **$100.41** | |

Old Meta account 79203382: $0 in the cycle (awareness paused 10-30).

**Meta by campaign (11-13..11-29):**
- TuneUp-35 120250401886560094 (now $40/d): $451.30 / 7 leads / $64.47, reach 3,693, freq 2.93, 60 link clicks.
- Replacement 120250401885960094 ($60/d): $827.87 / 5 leads / $165.57, reach 4,409, freq 2.20, 190 link clicks (many clicks, few form completions: Higher Intent form with 3 questions).
- Retargeting-Proof 120250401887000094: $127.23 / 0 leads, freq 5.15 on ~360 people, PAUSED by Edu 11-24.
- Delivery gaps from card declines: 11-13 and 11-15 $0, dark 11-16 10:36 AM to late 11-17; billing stable since 11-19. Brian raised budgets to $100/d himself on 11-17; Edu 11-24 moved Retargeting's $15 + $10 into TuneUp ($25 to $40), total still $100/d.
- Leads land in GHL (mapping verified 11-19, tags fb-ma-tuneup / fb-ma-replacement). Outcomes (booked or not) NOT checked yet.

**LSA leads in the cycle (calls not transcribed yet):**
| Date | Type | Charged | Google status | What we know |
|---|---|---|---|---|
| 11-17 | Message | yes | DECLINED | heating + cooling maintenance quote; office declined, only the auto-reply went out. Reads as a real request |
| 11-19 | Message | yes | ACTIVE | rooftop AC / heat pump blower wheel cleaning quote; AI bot asked for a phone 4x, no reply |
| 11-19 | Message | yes | ACTIVE | heating unit not pulling gas, system under 5 yrs; AI bot asked for a phone, no reply |
| 11-23 | Call 45s | no | ACTIVE | unknown, not transcribed |
| 11-23 | Call 45s | no | ACTIVE | unknown, not transcribed |
| 11-24 | Call 149s | yes | ACTIVE | AC repair |
| 11-24 | Call 114s | yes | ACTIVE | AC repair, 27 min after the previous one (maybe the same caller) |
| 11-25 | Call 290s | yes | ACTIVE | HVAC maintenance |

Spend by day: 11-17 $52.75, 11-19 $111.92, 11-24 $205.72, 11-25 $30.55, all other days $0 (weekday-only schedule, Thanksgiving 11-26/27). The 11-11 declined message (prior cycle) credit is still PENDING. 11-30 charged message = hotel asking about commercial kitchen refrigeration (outside this window so far; same type as the 10-20 non-lead): rate it under fu-161.
Provisional LSA qualified count = 6 (3 messages read as real requests + 3 charged calls). Could drop to 5 if the two 11-24 calls are one person, and the 2 uncharged 11-23 calls could add up to 2. Existing customers count (labelled) once transcribed.

## Draft row (fill at refresh, NOT written)
- period_start_date 2026-11-13, period_end_date 2026-12-12
- ad_spend = Meta + LSA (PPC $0); today $1,807.34 through 11-29
- agency_fees / total_spend blank (as on 63ad875f)
- qualified_leads = verified count after the transcript + GHL pass; today 18 provisional
- cpl = ad_spend / qualified_leads; today $100.41
- recommend_budget: blank unless Brian gives a written December number (see open questions)
- budget_rationale: "Data through <date>, refreshed before the call." + short version of the notes

## Notes draft (for additional_paid_ads_notes, written TO Angela at refresh)
- Facebook relaunch: first full cycle in Brian's own ad account. $35 tune-up ads are the cheapest leads (~$64 each), replacement leads cost ~$165 each. [refresh numbers]
- LSA: weekday-only, low volume; message leads where the AI scheduler asked for a phone number and nobody followed up by hand. [refresh after transcripts]
- Asks to Angela (only what is still open at refresh): Brian's written December budget; how the Facebook leads turned out (booked or not, from ServiceTitan / GHL); human follow-up on LSA message leads the bot can't close.

## Open questions
1. **December budget needs Brian's written OK.** Approval on file = $1,500 for Nov 9-30 (60/25/15, AT 94b40e4b). Brian raised it to $100/d himself on 11-17 (~$3k/mo) but nothing is written for December. From 12-01 every day at $100/d is spend without written approval: Edu decides whether to hold, cut or pause until Brian answers (via Angela).
2. **Replacement decision is Edu's (12-01 hold rule).** Replacement $165.57/lead this cycle ($135.85 last week) vs TuneUp $64.47 (but $93 last week at $40/d). Options staged: lighter Replacement form (fewer questions) at the same total, or shift Replacement money to TuneUp. Retargeting stays paused.
3. Financing ad set 120250401888610094 still paused with 0 ads (needs Hector's winter $125/mo static); ServiceTitan "Marketing Pro Ads" dataset still not on the account.
4. Lead outcomes: none of the 12 Meta leads or the LSA leads have a booked/not booked outcome we can see. Check GHL opportunities before the row; ask Angela for ServiceTitan bookings only if GHL doesn't show it.
