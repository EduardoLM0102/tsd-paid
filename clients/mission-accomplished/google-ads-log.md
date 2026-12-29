# Mission Accomplished — Google Ads Log

**Client:** Mission Accomplished (HVAC — Mohave County tri-state: Lake Havasu City, Bullhead City, Fort Mohave, Mohave Valley AZ · Laughlin NV · Needles/Big River CA · Parker AZ)
**Account:** Mission Accomplished — Customer ID `8634274092` (under MCC Topservdigital `4155514468`)
**Platform:** Google Ads (PPC). A separate LSA account exists (`4904262993`) — out of scope for this log.

> Running log of paid-search work on this account. Newest entry on top. One entry per work session: what we looked at, what we found, what we changed, and what's still open. Meta Ads work lives in `meta-ads-log.md` in this same folder.

---

## ⚡ Quick access (read this first — don't re-discover the account)

- **Customer ID (no hyphens):** `8634274092`
- **MCC / login-customer-id:** `4155514468` (Topservdigital)
- **Skill:** `google-ads-ratos` — scripts at `~/.claude/skills/google-ads-ratos/scripts/`
- **Interpreter on this machine:** `python` (NOT `python3` — that alias isn't installed)
- **CRM / conversion source of truth:** ServiceTitan. Account is **call-driven** (phone leads are the primary KPI).

**Ready-to-run commands** (from `~/.claude/skills/google-ads-ratos/`):
```bash
python scripts/read.py campaigns    --customer-id 8634274092
python scripts/insights.py account  --customer-id 8634274092 --date-range LAST_30_DAYS
python scripts/insights.py campaign --customer-id 8634274092 --date-range LAST_30_DAYS
python scripts/read.py search-terms --customer-id 8634274092        # not campaign-filterable; filter by GAQL
python scripts/read.py quality-scores --customer-id 8634274092
```

**Key campaign IDs (only 2 are live — everything else is paused):**
| Campaign | ID | Channel | Status |
|---|---|---|---|
| TSD_04.07_PMAX_Evergreen_HVAC (the workhorse — ~91% of spend) | `22319188947` | PERFORMANCE_MAX | ENABLED |
| TSD_04.08_Search_Branded_Evergreen_Mix | `23731240233` | SEARCH (branded) | ENABLED |
| Mission Accomplished // All Services // Google Build (PMax) | `—` | PERFORMANCE_MAX | PAUSED |
| ~70 legacy "Levergy \| … \| City" campaigns + newer TSD builds (BOF Search CBO, NonBranded, Display) | — | SEARCH/DISPLAY | PAUSED |

**GAQL gotchas:** `LAST_90_DAYS` is NOT a valid date literal — use `segments.date BETWEEN 'YYYY-MM-DD' AND 'YYYY-MM-DD'`. `search_term_view` has no campaign-id flag in the skill script → write a custom query filtered by `campaign.id = <id>`. `segments.conversion_action_name` can't be selected alongside `cost_per_conversion` (PROHIBITED_SEGMENT error) — drop the cost metric.

---

## 2026-10-05 — Weekly 7-day check (Agency Titan tasks): PPC still fully paused

**Read-only, no account changes.** Pulled `8634274092`: no ENABLED campaigns, $0 spend 09-28 → 10-04. Still paused since
07-07 at the client's request (LSA runs in its own account).

**Agency Titan:** two 7-Day Google Search Ads tasks were open (09-28 and 10-05, the 09-28 one never got closed before the
next cycle created a duplicate). Both closed 10-05 with a note. KPI - Google Search entry 10-05: $0 / 0 leads, Account
Health "Unclear", note "N/A - Client's PPC is paused until further notice".

---

## 2026-09-16 — Verified Google PPC status (live pull) + flagged stale contas.yaml note

**Scope:** PPC account (`8634274092`). Read-only, live pull via `google-ads-ratos` (`tsd.sh`). No account changes.

**What we checked:** Daily account spend since the 7/7 pause, and current status of every campaign, to answer "when did Google PPC stop."

**Findings:**
- Daily spend ran normally through 2026-07-07, then drops to exactly $0 and stays at $0 straight through today (2026-09-16) — confirmed via `insights.py daily`, not just the log narrative.
- Current campaign statuses confirm the pause is still total: **every campaign in the account is PAUSED**, including the two `contas.yaml` calls "Live" — `TSD_04.07_PMAX_Evergreen_HVAC` (`22319188947`) and `TSD_04.08_Search_Branded_Evergreen_Mix` (`23731240233`). Both are `PAUSED` with $0 spend, not `ENABLED`.
- **`contas.yaml` is stale** — its note ("Live: PMax Evergreen HVAC + Branded Search; resto pausado") describes a pre-pause or planned state that isn't what's actually live. Should be corrected to reflect the account is 100% paused since 7/7.

**Answer delivered:** Google PPC has been fully stopped since **2026-07-07** (Brian's pause from the review call — see entry below), with zero spend and zero enabled campaigns ever since.

*Reversibility: no account changes made.*

---

## 2026-07-07 → 07-16 — Client escalation (Brian paused spend) + ServiceTitan Marketing Pro thread

**Full write-up: [`servicetitan-marketing-pro-escalation.md`](./servicetitan-marketing-pro-escalation.md)** — read that, not this summary, before touching the account or replying to leadership.

- **7/7 review call** (Mia Kelly, Eduardo, Brian C.) went badly. Brian: "all my PPC calls are spammers." He **paused spend**. His numbers: $28k spent / 36 opportunities since January (~$1,000 per real opportunity).
- **Root cause = configuration, not tracking depth.** ServiceTitan was already sending Booked Job / Completed Jobs / JVP into Google Ads as conversion actions — **none set to Primary**. The only signal live for bidding was *"any unbooked call over 60s, not marked Excused"* → every spam call Brian hung up on trained Smart Bidding to find more. Completed Jobs has been live since December and fed **1** counted conversion in 8 months.
- **Second, separate layer:** Marketing Pro does **not** send hashed identity (Enhanced Conversions). It sends GCLID + revenue via offline upload; call-extension clicks have no GCLID at all and fall back to a phone+timestamp proxy match. Ads Optimizer's "daily customer list" is **Customer Match**, not Enhanced Conversions. Goal depth and identity matching are independent problems.
- Other findings: 99% of clicks land on the homepage (0.69% CVR vs 9–27% on service pages); non-branded leakage ("rv ac repair near me", "auto ac servicing near me"); branded search is the account's best asset (12 conv / 42 clicks / $79 CPA).
- **Client plan drafted, NOT sent:** shift budget to LSA, keep branded-only search, fix conversion config + negatives during the pause window.
- **Leadership escalation open:** Ryan meeting (Friday), Marketing Pro audit checklist, ownership decision, CS playbook, audit of other ServiceTitan clients for the same issue, + add ServiceTitan conversion verification to the 14-day post-launch checklist.

*Reversibility: no account changes made.*

---

## 2026-07-02 — Deep analysis (live data refresh) + priority fix plan → PDF

**Scope:** PPC account (`8634274092`). Read-only, live pull via `google-ads-ratos`. **No account changes.** Second pass over the same day's data, going deeper than the morning audit.

**Deliverables (this folder):**
- `google-ads-deep-analysis.md` — full written analysis (11 sections)
- `mission-accomplished-google-ads-deep-analysis.pdf` — same, formatted (5 pp)

**What the live pull refined vs the morning audit:**
1. **Conversion signal is cleaner than first stated (correction).** The counted `conversions` (bidding signal) is **~74% real ServiceTitan inbound calls** (Website 36 + Extension 34). The junk web micro-events (`phone_link_click` 53.7, Local actions, `buy_air_filter`) land in **all_conversions, NOT in counted `conversions`** — so Smart Bidding is largely optimizing to real calls. The earlier "chases junk" framing was too harsh.
2. **Real inflation = call double/triple-counting**, not junk: same call counted via `Calls from ads` (14) + `ServiceTitan Inbound Call – Extension` (34) + `JVP call-ext` (3); website side ST Inbound Call Website (36) + JVP Website (2). This inflates the 94 and understates true CPA.
3. **Config still needs cleanup:** 29 actions enabled, **23 Primary / 6 Secondary**; the two best signals (ST Inbound Call Website/Extension) are mislabeled **Secondary**; all MANY_PER_CLICK.
4. **New finding — PMax buys heavy competitor-brand queries:** top categories `ambient edge` (5 conv), `air control home services` (4), `ac pro lake havasu` (5), `the weatherman`, `comfort air solutions`, + equipment-brand terms. Good conquesting, no query control.
5. **PMax structure confirmed:** single asset group "Services", Ad Strength EXCELLENT (52 headlines / 45 videos / 31 images), lifetime 388 conv / $18,325. IS 46% — **36.3% lost to rank vs 17.7% to budget** (rank-limited, not budget-limited).
6. Cities confirmed: Lake Havasu City + Fort Mohave (volume), Needles CA (efficient), Mohave Valley + Parker (thin).
7. Branded leak: EXACT `mission accomplished heating and cooling` = **$343 / 0 conv**; all 6 branded conv came from EXACT `mission accomplished` (QS 8).
8. Budget: both live campaigns show **$70/day**, June PMax pace ~**$170/day** — verify in UI.

**Priority fix plan (delivered):** (1) fix conversion config — one source of truth per lead type, dedup call pipes, demote Local/micro-clicks, ONE_PER_CLICK; (2) re-baseline true CPA (likely > $57); *then* (3) restructure PMax into 4 service-line asset groups + audience signals; (4) launch Non-Branded Search PAUSED (~$30–50/day BOF); parallel hygiene: (5) verify $70 vs $170 budget, (6) fix branded leak, (7) archive ~70 dead Levergy campaigns; ongoing (8) seasonality — shift to heating/furnace Sept+, don't panic-cut when summer CPA regresses. **#1→#2 gate all spend/scaling; budget moves need written client approval via AM ticket.**

*Reversibility: no account changes were made this session.*

---

## 2026-07-02 — Full account deep-dive + optimization plan

**Scope:** Whole PPC account (`8634274092`). Read-only audit — **no changes made to the account.** LSA account reviewed separately and excluded per client's request to focus on PPC.

### What we researched
- Account + campaign KPIs (LAST_30_DAYS), monthly trajectory (Apr–Jun), daily trend.
- Conversion-action configuration (primary/secondary, category, counting type).
- Device split, geo/city breakdown, impression-share loss reasons.
- PMax asset-group structure + Ad Strength; branded-campaign keyword list; search terms.

### Performance snapshot (LAST_30_DAYS, PPC)
- **Spend $5,376 · 94 conv · CPA $57 · 3,195 clicks · CTR 2.33% · avg CPC $1.68 · Search IS 46.5%.**
- **PMax Evergreen HVAC** = $4,884 (91% of spend), 88 conv, **CPA $55.50** — the whole account rides this.
- **Branded Search Mix** = $491, 6 conv, CPA $82. Genuinely branded-only (all `mission accomplished *` kw); 98.3% IS, tiny volume → low priority.
- **Trajectory:** Apr 33 conv / CPA $104 → May 37 / $117 → **Jun 100 / $56.** Jump = PMax maturing **+ peak desert-summer AC season** (Lake Havasu/Bullhead 110°F+). Expect CPA to rise as heat fades.
- **Device:** ~94% mobile (correct for a call business). Desktop CPA good but negligible volume.
- **Geo:** 🟢 Needles CA (CPA **$25**), Lake Havasu (CPA $56, volume driver), Fort Mohave/Laughlin OK · 🔴 Mohave Valley (CPA **$138**), Big River/Parker (spend, ~0 conv).

### Key findings
1. **Conversion tracking is polluted — THE top issue.** ~30 conversion actions enabled, ~24 marked **Primary**, and both live campaigns auto-bid → Smart Bidding is optimizing to a dirty blended signal:
   - **Google Business "Local actions" counted as Primary** (Website visits, Directions, Menu views, Other engagements) — those are profile/map taps, **not leads**.
   - **Micro web-clicks set Primary** (`button_click_buy_air_filter`, `phone_link_click`, `book_now_link_click`, page-view actions).
   - **Same phone call counted 3–6×** across `Phone Call`, `Clicks to call`, `click_to_call`, `phone_link_click`, `Calls from ads`, `ServiceTitan Calls`.
   - **Three overlapping systems** un-deduped: native GTM web events + **GoHighLevel** (`ghl_*`) + **ServiceTitan**.
   - **Inconsistent hierarchy:** the two best real signals — *ServiceTitan Inbound Call – Website (36 conv)* and *– Extension (34 conv)* — are marked **Secondary**, while page-views are Primary.
   - All actions are **MANY_PER_CLICK** → repeat callers inflate further.
   - ⇒ The "94 conv / $57 CPA" is inflated & unreliable; bidding chases cheap junk.
2. **PMax is rank-limited, not budget-limited:** loses **36% impr. share to Ad Rank** vs 18% to budget. But Ad Strength is already **EXCELLENT** — the constraint is that there's **only ONE asset group ("Services")** covering all service lines (can't bid up high-value install queries).
3. **Non-branded Search is entirely OFF** — every non-branded Search campaign is paused. PMax is the *only* non-brand engine (a black box with almost no search-term control/negatives).
4. **Budget vs spend mismatch — verify in UI:** both live campaigns show **$70/day**, yet PMax has been spending ~$120–180/day recently. Either budget was just trimmed or a shared-budget quirk. Confirm before any budget move.
5. **Clutter:** ~70 paused legacy Levergy campaigns + stale April TSD builds make the account hard to read (no perf impact — hygiene only).

### What we did
- Nothing on the account (read-only deep-dive). Delivered the prioritized plan below.

### Recommendations — priority order (delivered to Edu)
1. **Fix conversion tracking FIRST (foundational).** Pick ONE source of truth for calls = **ServiceTitan connected call**; make ServiceTitan call + genuine form lead the only **Primary** goals; demote everything else (Local actions, micro-clicks, GHL/native call duplicates) to **Secondary**; switch lead actions to **ONE_PER_CLICK**. *(Not in the script toolkit — UI change.)* Do this before scaling budget.
2. **Restructure PMax by service line** — split the single "Services" asset group into **AC Repair / AC Install & Replace / Heating & Furnace / Maintenance & Tune-up**, each with tailored copy + **search themes** + **audience signals** (upload ServiceTitan customer list, in-market HVAC). Recovers rank-lost impressions cheaper than adding budget.
3. **Launch a controlled Non-Branded Search campaign** (paused for review) on bottom-funnel intent (`ac repair near me`, `emergency ac repair`, `ac not cooling`, `hvac repair <city>`), ~$30–50/day on tCPA against the cleaned goal. Gives query-level control + negatives + diversification off the single PMax.
4. **Rebalance by city:** scale Needles CA ($25) + Lake Havasu; trim Mohave Valley ($138), Big River/Parker.
5. **Hygiene + seasonality:** archive the ~70 dead Levergy/stale builds; as summer fades, pivot messaging to **heating/furnace** (keywords already exist) and don't panic-cut budget when CPA rises.

### Open items / next steps
1. **Conversion-action cleanup (Edu, UI):** produce the exact list of which actions to flip Primary→Secondary as a copy-paste job.
2. **Build the Non-Branded Search campaign PAUSED** (script-side) for review.
3. **Archive dead Levergy/stale campaigns** (script-side, safe) once approved.
4. **Verify the $70/day vs ~$150/day spend discrepancy** directly in the UI.
5. **Re-audit after conversion cleanup** — re-baseline true CPA once Smart Bidding is on a clean signal.

*Reversibility: no account changes were made this session.*

---

## 2026-07-21 — Conversion goal cleanup EXECUTED (campaign-level)

**Account:** 8634274092 · **Changed by:** Edu (via Claude, google-ads-ratos scripts) · **Approval:** Edu, verbally in-session; no AM ticket (Edu: "it's all approved")

### State found (corrects earlier entries in this log and §3.2 of the escalation doc)
- **All 12 campaigns PAUSED.** Brian's pause is total; nothing was spending.
- **ServiceTitan deep actions were ALREADY Primary** — Completed Jobs, Call Extension Completed Job, JVP (Website), JVP (Call Extension). Completed Jobs has **13 conv / $26,790.78 in 2026**, not "1 conversion in 8 months". Cause of the discrepancy unknown; conversion-action edits don't appear in change history.
- 22 conversion actions carried `primary_for_goal = true`, incl. Local actions (Directions, Menu views, Website visits, Other engagements) and click-proxies (phone_link_click = 251 conv YTD, click_to_call, GHL button events).

### Key mechanic learned (important for every ServiceTitan/TSD account)
This account runs Google's **conversion goals** model. **`conversion_action.primary_for_goal` is NOT the lever** — biddability is set by `customer_conversion_goal` / `campaign_conversion_goal` rows, one per (category, origin).
- Mutating `primary_for_goal` on web actions **returns success and silently does nothing**. Verify every write with a read-back; do not trust "mutate accepted".
- Google-hosted actions (Local actions) reject the mutate outright with INVALID_ARGUMENT — but they were **already non-biddable** (`PAGE_VIEW`/`GET_DIRECTIONS`/`CONTACT`/`ENGAGEMENT` + `GOOGLE_HOSTED` all biddable=None), so they never polluted bidding. Earlier "Primary sprawl" read overstated this.
- Junk and legitimate web forms share one row (`DEFAULT / WEBSITE`), so **account-level goals cannot separate them.** Hence the campaign-level approach below.

### What was actually changed
`campaign_conversion_goal` set on the only two campaigns with impressions in LAST_30_DAYS:
- **TSD_04.07_PMAX_Evergreen_HVAC** `22319188947` — 125,055 impr / 2,477 clicks / $1,684.86 / 67.8 conv
- **TSD_04.08_Search_Branded_Evergreen_Mix** `23731240233` — 43 impr / 6 clicks / $36.36 / 6.0 conv

| Goal (category / origin) | Biddable |
|---|---|
| PHONE_CALL_LEAD / WEBSITE · CALL_FROM_ADS | **yes** |
| BOOK_APPOINTMENT / WEBSITE · CALL_FROM_ADS | **yes** (Booked Job, JVP) |
| CONVERTED_LEAD / WEBSITE · CALL_FROM_ADS | **yes** (Completed Jobs) |
| SUBMIT_LEAD_FORM / WEBSITE | **yes** |
| DEFAULT / WEBSITE | **no** |
| OUTBOUND_CLICK / WEBSITE | **no** |
| PURCHASE / WEBSITE | **no** |

**Verified by read-back of `campaign_conversion_goal` on both campaigns.**

### Trade-off accepted
Turning off `DEFAULT / WEBSITE` removes the junk (phone_link_click, book_now/button clicks, GHL click events) **but also** Phone Call, Form Capture, web `form` and `contact_form_submission`, which share that category. Accepted because PHONE_CALL_LEAD carries the real call volume (~36/mo: ST Inbound Call Website 131 + Extension 120 + ST Lead Extension 38 + ST Calls 36 + Calls from ads 36 YTD). To keep those web forms biddable later, they must be **re-categorized** out of DEFAULT.

### Volume reality vs. the 30-in-30 rule (matters for the CS message)
Over ~7 months: Completed Jobs **13** (~2/mo), JVP both **23**, Booked Job both **23**, ServiceTitan inbound calls both **251** (~36/mo). **Mission Accomplished cannot support Completed Jobs as its bidding goal** — by Edu's own rule it's a call-level account. The message sent to Eve covers this ("calls or form fills only on the accounts too small for that"), but Brian may read "Completed Jobs" as applying to him.

### Not done / still open
- The other 10 paused campaigns still inherit account-level goals — set their campaign goals before any relaunch.
- `phone_link_click` still Primary at action level (cosmetic, distorts headline conversion counts; only fixable by re-categorizing).
- Account-level `customer_conversion_goal` untouched — `DEFAULT / WEBSITE` and `OUTBOUND_CLICK / WEBSITE` remain biddable there.
- Nothing was unpaused. No budget touched.

*Reversibility: re-run the same mutate with the biddable flags inverted to restore.*

### CORRECTION + final state (same session, 2026-07-21)

**Two errors in the entry above, both now fixed:**

1. **`protobuf_helpers.field_mask(None, pb)` silently drops fields whose value equals the proto default** — so `biddable = False` was never sent. Only the `True` flips ever applied. The "off" rows reported in the first pass (DEFAULT, OUTBOUND_CLICK, PURCHASE) were **already off at campaign level**; that entry wrongly credited them to this session. **Always use an explicit `field_mask_pb2.FieldMask(paths=[...])` for boolean-to-False writes.**
2. Edu then called out that **PHONE_CALL_LEAD was the core of Brian's complaint** — `Calls from ads`, `ServiceTitan Calls Conversion Action`, `ST Inbound Call - Website/Extension` all fire on a call *occurring*, not on it being worth anything. That is the exact signal that trained bidding toward spam calls. Turned **off**.

**FINAL VERIFIED STATE — both `22319188947` (PMax Evergreen HVAC) and `23731240233` (Search Branded Mix):**

| Goal | Biddable |
|---|---|
| BOOK_APPOINTMENT / WEBSITE · CALL_FROM_ADS | **yes** — Booked Job + JVP |
| CONVERTED_LEAD / WEBSITE · CALL_FROM_ADS | **yes** — Completed Jobs |
| SUBMIT_LEAD_FORM / WEBSITE | **yes** |
| PHONE_CALL_LEAD / WEBSITE · CALL_FROM_ADS | **no** |
| DEFAULT / WEBSITE · OUTBOUND_CLICK / WEBSITE · PURCHASE / WEBSITE | no |
| PAGE_VIEW · GET_DIRECTIONS · CONTACT · ENGAGEMENT (GOOGLE_HOSTED) | no |

**VOLUME RISK — read before relaunch.** Biddable events now run roughly **6–9/month** (Booked Job ~3.3/mo, JVP ~3.3/mo, Completed Jobs ~2.7/mo, forms ~0). That is far under the ~30-in-30 Smart Bidding threshold. The signal is finally *honest*, but it is thin. At relaunch: expect a real learning period, start on Maximize Conversions without a tCPA (or tROAS against JVP value, which carries $ and fires earliest), and do not judge the account on the first weeks. This is also part of why ~80% of budget going to LSA is the right short-term call.

## 2026-10-19 — Weekly 7-day pass + 14-day (Agency Titan tasks, Gui): read-only

PPC 8634274092: still 100% paused, $0 (Edu touched AI Max/asset settings on the paused campaigns 10-16, no status change). 14-day = N/A.
**LSA 4904262993:** $0, 0 leads 10-12..10-18 despite 189 impr / 97% top (prev week 5 leads, $340.52) → flagged for AM heads-up, recheck next week.
**Meta 79203382:** awareness only, $206.49, reach 22,800, freq 1.78 (under 3x), ARL no cap = to standard. Lead gen still paused (GHL→Hatch gate).
AT tasks 2fede09e / d3bdc8d9 / b2ec4bf7 / eb99461d left open for Gui's review.

## 2026-10-26 — AT optimization tasks (Gui, via Claude)

**PPC 8634274092:** still 100% off. $0 / 0 impr 10-19..10-25, 09-26..10-25 and 07-28..10-25 (prior 90d 04-29..07-27 = $10,522.88). All 82 non-removed campaigns PAUSED. Changes: 10-16 Edu AI Max/asset automation off; **10-22 the client (brianchristenson2022@gmail.com) uploaded 5 image assets** to the library, not linked to any campaign/ad group/asset group. 7/30/90-day tasks = N/A. KPI - Google Search row 1db64b1e (Unclear, N/A note). Tasks: https://app.agencytitan.com/tasks/instance/0be2f526-3e07-4e7b-a062-d11c75cdda8e · https://app.agencytitan.com/tasks/instance/551f0e49-e8c5-4cb8-a623-584af88902d5 · https://app.agencytitan.com/tasks/instance/bf508b77-017e-4890-9903-a010471fd179
- **LSA 4904262993:** 7d $252.77, 4 charged leads (3 calls, 1 msg), CPL $63.19, top 98.61% (prior week $0 / 0 leads). 30d $988.11, 15 leads (13 calls / 2 msg, 14 charged), CPL $70.58, 6 Booked (40%), 8 Declined (7 charged, only 1 disputed, PENDING), 0 credited. Budget $1,142.86/day in API (≈$8k/wk), spend ≈3% of cap = not budget-limited. Staged: AM/client review the 6 charged Declined leads w/o dispute (09-28, 10-01, 10-09, 10-20 x2, 10-21) for dispute, oldest first. KPI - LSA row 9f098177 (weekly + 30d keys). Tasks: https://app.agencytitan.com/tasks/instance/a6968352-3920-4010-9413-f98bcdd2f213 · https://app.agencytitan.com/tasks/instance/40bc253b-a471-4608-8bb1-323f7746256b
- Read-only, no account changes. All 5 stages completed.

## 2026-11-03 — AT optimization tasks (Gui, via Claude)

**PPC 8634274092:** still 100% off. $0 / 0 impr 10-27..11-02, 10-20..10-26 and 14d 10-20..11-02 (prev 14 also $0). No enabled campaigns. No new changes since the 10-22 client image upload. 7-Day + 14-Day = N/A (14-day checklist ticked as reviewed / not applicable, it is required for completion). KPI - Google Search row 565a7a43 (Unclear, N/A note). Tasks: https://app.agencytitan.com/tasks/instance/93d3c5b8-b4fc-4319-9402-75c0f2e8773f · https://app.agencytitan.com/tasks/instance/826c17cf-8b7a-4a5c-86eb-ecd64bb083cc
- **LSA 4904262993:** 7d $265.32 (prior $338.04), 4 charged leads (3 calls + 1 booking request; +1 uncharged call 10-27), CPL $66.33 (prior $67.61), 204 impr, top 95.31%. Underspending vs the $1,142.86/d API cap (3%), not budget-limited. Week status: 2 Booked, 2 Active, 1 Declined (10-30, charged). **Charged Declined w/o dispute now 8** (09-28, 10-01, 10-09, 10-20 x2, 10-21, 10-26, 10-30); oldest 33-36 days, check in UI if still disputable. 30d 10-04..11-02 $943.88 / 16 leads / 14 charged. KPI - LSA row ba31cfcc. Task: https://app.agencytitan.com/tasks/instance/667e8f70-4275-4c2b-b534-7b0362f05487
- Read-only, no account changes. All 4 stages completed.

## 2026-11-09 — AT optimization tasks (Gui, via Claude)

**PPC 8634274092:** still 100% off. $0 / 0 impr 11-02..11-08 and 10-26..11-01, all 82 campaigns paused, no changes since 10-26. 7-Day Google = N/A. KPI - Google Search row 8d30b5cd (Unclear, N/A note). Task: https://app.agencytitan.com/tasks/instance/a924c2e1-870b-4de1-a083-5c1a31468e7e
- **LSA 4904262993:** 7d $80.79 (prior 10-26..11-01 $269.80, -70%), 1 charged call (11-02, duct cleaning, Active) + 1 uncharged call (11-06), CPL $80.79 (prior $67.45 on 4). Impr 213 (prior 201), clicks 26, top 97.10%, abs top 31.16%: visibility held, drop = fewer charged calls. All spend on 11-02, 0 charged leads 11-03..11-06. **No impressions on any Sat/Sun since at least 09-01** (weekday-only schedule, long-standing). Underspending vs $1,142.86/d API cap (~1%), not budget-limited. 30d 10-10..11-08: $603.36, 12 leads (10 calls / 1 msg / 1 booking), 9 charged; 2 Booked, 4 Active, 6 Declined (5 charged: 10-20 x2, 10-21, 10-26, 10-30), none with a dispute/credit state; older 09-28, 10-01, 10-09 per 11-03 pass. Staged: AM/client dispute the charged Declined oldest first; AM confirm weekday-only schedule is intended. KPI - LSA row 6c645d58. Task: https://app.agencytitan.com/tasks/instance/ab25dc94-0e81-4bf3-a9a9-6ce566dc930f
- Read-only, no account changes. All 3 stages completed.

## 2026-11-12 — Strategy Review report drafted (Gui, via Claude)

**AT Client Strategy Review "Oct/Nov Review"** (cycle 10-09..11-07, AM call was 11-09): Performance Reporting text written to `additional_paid_ads_notes`, stage NOT completed (Gui reviews first). Task: https://app.agencytitan.com/tasks/instance/dbc1b73e-438c-4444-b0fa-d80fe1f5e32a
- **LSA 4904262993 (only lead source):** $790.83, 15 leads (12 calls / 2 msg / 1 booking), 12 charged ($65.90 each), 5 Booked, 10 Declined (3 uncharged). $158 per booked job; $285 counting Meta. Prior 30d 09-09..10-08: $1,119.97 / 21 leads / 16 charged / 8 booked. Impr 893 vs 1,381, top 97%. Weekday-only (no Sat/Sun). 10-09 Declined message CREDITED. **5 charged Declined still undisputed and inside ~30-day window: 10-20 x2, 10-21, 10-26, 10-30 (~$345); 10-20 ones expire ~11-19.** 3 new Active leads 11-10..11-12.
- **Meta 79203382:** awareness ARL 52605605054542 $635.44 10-09..10-30, reach 46,907, freq 2.61 (cycle), 2,070 est. recallers ($0.31), 2,497 ThruPlays, 0 leads (by design). Paused 10-30 by Jonathan Bannister via MCP, reason still unlogged; no activity since except billing.
- **PPC 8634274092:** $0, no enabled campaigns.
- Recommendation in report: no increase; restart Meta awareness at prior $30/d (~$900/mo) with heating creative if client OKs in writing (Brand Builder program, brand channel dark). Questions for Angela: who declines LSA leads and why, weekend answering, did client ask to stop Meta, Hatch phone fix, ServiceTitan bookings/revenue for the 5 booked jobs.
- CallRail not checked: agency account at its daily 429 cap today, and Mission Accomplished isn't in the CallRail client map (LSA uses Google's own tracking). Read-only, no account changes.

## 2026-11-16 — AT optimization tasks (Gui, via Claude)

**PPC 8634274092:** still 100% off. $0 / 0 impr 11-09..11-15 and 11-02..11-08; 14d 11-02..11-15 and prior 14 also $0. All 82 campaigns paused, no PMax/LSA migration, no changes since the 10-22 client image upload. 7-Day + 14-Day = N/A (14-day checklist left unticked, completion accepted without it). KPI - Google Search row abc3f79b (Unclear, N/A note). Tasks: https://app.agencytitan.com/tasks/instance/b2bf09be-b3a0-49d5-88d8-62450ab1b224 · https://app.agencytitan.com/tasks/instance/33b0c1e2-e780-4c4c-b834-159204316f89
- **LSA 4904262993:** 7d $191.69 (prior $80.79), 3 charged leads (calls 11-10 + 11-12 duct cleaning, message 11-11 AC maintenance), all still Active, CPL $63.90 (prior $80.79). Impr 226 (prior 213), clicks 31, top 97.97%, abs top 31.08%. Underspending vs the $1,142.86/d API figure (~2.4%), not budget-limited. 30d 10-17..11-15: $795.05, 15 leads (12 calls / 2 msg / 1 booking), 12 charged ($66.25), 4 Booked / 3 Active / 8 Declined (5 charged), 0 credited. Charged non-leads per the 11-12 call review: 10-20 refrigeration + 10-30 IVR (rated, not credited, closed 11-12), 10-26 labor-only. Rating this week's 3 leads = TSD's job (fu-161), not done in this read-only pass; not transcribed. KPI - LSA row cabcf530 (lead_quality now has to go as a list ["Good"], plain string rejected). Task: https://app.agencytitan.com/tasks/instance/ebf686ea-54a0-4e67-8aaa-3a33625fb660
- Read-only, no account changes. All 4 MA stages completed (Meta in meta-ads-log.md).

## 2026-11-24 — AT tasks (Gui, via Claude)

**PPC 8634274092:** still 100% off. $0 / 0 impr 11-17..11-23 and 11-10..11-16. All 82 campaigns paused, no Pay-per-lead PMax, no changes since the 11-16 pass. 7-Day Google = N/A. KPI - Google Search row f5fdde44 (Unclear, N/A note). Task: https://app.agencytitan.com/tasks/instance/9c734fd0-e78c-4439-b34d-67f51d13cb05
- **LSA 4904262993:** 7d $164.67 (prior $191.69), 3 charged leads, all messages, CPL $54.89 (prior $63.90), + 2 uncharged calls 11-23 (45s each). Impr 243 (prior 235), clicks 29, top 92.73% (prior 98.10%), abs top 24.85%. Spend only 11-17 ($52.75) and 11-19 ($111.92); still no Sat/Sun impressions. Underspending vs the $1,142.86/d API figure (~2%), not budget-limited. Message text (local_services_lead_conversation): 11-17 heating + cooling maintenance quote (office DECLINED, only the auto-reply sent), 11-19 rooftop AC/heat pump blower wheel cleaning quote (AI scheduler "Tina" asked for a phone 4x through 11-21, no reply), 11-19 heating unit not pulling gas, system <5 yrs (AI asked for phone, no reply). All 3 read as real requests; the declined one looks like a real lead (status mismatch again). 11-11 charged message (DECLINED) now credit PENDING. Rating = fu-161, not done here; calls not transcribed. KPI - LSA row 8b41648c. Task: https://app.agencytitan.com/tasks/instance/b29b2030-bb09-45c0-a788-783ba6bbc63a
- Read-only, no account changes. All 3 MA stages completed (Meta in meta-ads-log.md).

## 2026-11-27 — AT tasks (Gui, via Claude)

**PPC 8634274092:** still 100% off. 30 days 10-28..11-26 and 09-28..10-27: $0 / 0 impr. 0 enabled campaigns, change_event since 10-29 empty, 32 conversion actions still enabled (26 primary), 0 conv (expected). 30-Day Google = N/A notes, no KPI row change (KPI - Google Search has no 30-day keys). Task: https://app.agencytitan.com/tasks/instance/fe4cbd4b-f8d9-4917-9823-614f1abb7684
- **LSA 4904262993, 30 days 10-28..11-26 vs 09-28..10-27:** $857.95 (prior $1,073.38), 16 leads (11 calls / 4 msg / 1 booking; prior 16 calls / 2 msg), 13 charged (prior 15), $66.00 per charged lead (prior $71.56). 5 Booked / 16 (31%, prior 44%), 4 Declined (3 charged), 7 still Active. Credits: 11-11 declined message credit PENDING, 0 credited → true CPL $66.00. Service ids: duct/vent cleaning 3 (all booked), HVAC maint 4, AC maint 2, AC repair 2, heating maint 1, none 4. Impr 972 (prior 1,090), top 95.74%, abs top 28.57%. Spend weekdays only (11-26 Thanksgiving $0). ~$29/d vs $1,142.86/d API figure = not budget-limited.
- **LSA week 11-20..11-26:** $236.27 (all on 11-24 $205.72 + 11-25 $30.55), 3 charged calls (11-24 x2 AC repair 149s/114s, 27 min apart, maybe one caller; 11-25 HVAC maint 290s), all Active; + 2 uncharged 45s calls 11-23. The two 11-19 message leads: AI bot asked for a phone 3-4x through 11-21, no reply. Rating = fu-161, not done; calls not transcribed.
- KPI - LSA row 8b41648c (11-24) UPDATED with 30-day keys: true CPL 66, credits 0, booking 31.25, credit requests 1, credited 0 (weekly keys untouched). Task: https://app.agencytitan.com/tasks/instance/363ca181-b6d4-440f-90dd-6f9688e5edc5
- 7 leads still Active; TSD will rate/mark leads under fu-161. Staged, not applied: TSD rates + marks the 7 Active leads 11-19..11-25 (fu-161); AM confirm weekday-only schedule. (Corrected 11-27: removed an ask for the office to keep LSA statuses current; marking is TSD's job.) Read-only, no account changes. All 3 MA stages completed (Meta in meta-ads-log.md).

## 2026-11-30 — AT tasks (Gui, via Claude)

**PPC 8634274092:** still 100% off. $0 / 0 impr 11-23..11-29 and 11-16..11-22, 0 enabled campaigns, no change_event since the 11-24 pass. 7-Day Google = N/A. KPI - Google Search row 6a6d7cd4 (Unclear, N/A note). Task: https://app.agencytitan.com/tasks/instance/080fa63f-f948-4f9b-917a-bf2935c953fc
- **LSA 4904262993, week 11-23..11-29 vs 11-16..11-22:** $236.27 (prior $164.67), 3 charged calls (prior 3 messages), CPL $78.76 (prior $54.89), + 2 uncharged 45s calls 11-23. Same 11-24/11-25 leads as the 11-27 entry (11-24 AC repair 149s + 114s, 11-25 HVAC maint 290s), all Active. Spend only 11-24 ($205.72) + 11-25 ($30.55); 11-26 Thanksgiving / 11-27 Black Friday $0; no Sat/Sun impressions. Impr 198 (prior 237), clicks 21, top 94.59%, abs top 29.73%. Underspending vs the $1,142.86/d API figure (~3%), not budget-limited.
- **LSA November 11-01..11-29:** $673.42, 13 leads (9 calls / 4 msg), 10 charged ($67.34), 3 Booked / 3 Declined / 7 Active (all 7 since 11-19 unmarked); 11-11 declined msg credit still PENDING.
- ⚠ For fu-161: 11-30 charged message (outside window) = hotel asking about commercial kitchen refrigeration, same type as the 10-20 refrigeration non-lead; AI bot "Tina" asked for a phone. Rating = TSD's job, not done here; calls not transcribed.
- KPI - LSA row 93e5f8bf ($236.27 / 3 calls / $78.76 / Underspending / top 94.59 / Good). Task: https://app.agencytitan.com/tasks/instance/fa927e83-13c4-43bf-8e5b-18ee2fd41d46
- Read-only, no account changes. All 3 MA stages completed (Meta in meta-ads-log.md).


## 2026-11-30 — November Review DRAFT (local only, Gui via Claude)

AT Client Strategy Review e7b88ae9 "November Review" (cycle 11-13..12-12, call 12-14 13:30 UTC, Performance Reporting on Gui). Cycle half done, so NO KPI row and nothing written to AT. Local draft `strategy-review-nov-2026-DRAFT.md` with data through 11-29: Meta (Brian's 2671066020034494) $1,406.40 / 12 form leads (TuneUp $451.30 / 7 / $64.47, Replacement $827.87 / 5 / $165.57, Retargeting $127.23 / 0, paused 11-24) + LSA $400.94 / 6 charged (3 messages + 3 calls, not transcribed; + 2 uncharged 45s calls 11-23) + PPC $0 = **$1,807.34 / 18 provisional / $100.41**. Refresh on 12-13 (data through 12-12) with the LSA transcript pass + GHL lead outcomes, then the row + notes. Open: Brian's written December budget (from 12-01 the $100/d runs unapproved), Edu's 12-01 Replacement decision. Read-only, no account changes.

## 2026-12-07 — AT tasks (Gui, via Claude)

**PPC 8634274092:** still 100% off. $0 / 0 impr 11-30..12-06 and 11-23..11-29, 0 enabled campaigns, no change_event. 7-Day Google = N/A. KPI - Google Search row 8cb108fc (Unclear, N/A note). Task: https://app.agencytitan.com/tasks/instance/7e26b5d5-a660-458f-8d29-bc3e0a548744
- Context only (no LSA/Meta task today): LSA 4904262993 wk $193.81 / 3 charged (11-30 msg, 12-02 call, 12-02 msg) = $64.60 (prior $236.27 / 3), all Active; the 11-11 declined message credit is now CREDITED. Meta (Brian's 2671066020034494) wk $705.00 / 7 leads ($100.71): TuneUp $279.11 / 4 ($69.78) at $40/d, Replacement $425.89 / 3 ($141.96) at $60/d, still $100/d total in December. Lead statuses: TSD rates/marks under fu-161. Read-only, no account changes.

## 2026-12-17 — AT tasks (Gui, via Claude)

**PPC 8634274092:** still 100% off. $0 / 0 impr in 14d 12-03..12-16 and 11-19..12-02, 0 enabled campaigns, no change_event. 14-Day Google = N/A (fields filled, checklist left unticked, completed). Task: https://app.agencytitan.com/tasks/instance/0fefd5bc-b0b2-4c75-b472-3623a5b4f640
- Context: ⚠ LSA 4904262993 MIGRATED to Pay-per-lead PMax 24618661423 (old LocalServicesCampaign PAUSED; PMax $82.40 in 12-03..12-09, $180.67 in 12-10..12-16). Week 12-10..12-16: $180.67 / 3 charged (2 calls 12-11 + 12-15, 1 msg 12-11) + 1 uncharged call 12-16, all Active (TSD rates/marks under fu-161). Count it as LSA in weekly tools.
- Meta (Brian's 2671066020034494) 12-10..12-16: $737.23 / 10 leads ($73.72): Replacement $463.57 / 7 at $75/d, TuneUp $273.66 / 3 at $25/d (was $60 / $40 on 12-07: budgets moved, same $100/d total; not checked who). Read-only, no account changes. The Nov review is the marev group's.

## 2026-12-17 — November Review WRITTEN to AT (Gui, via Claude)

AT Client Strategy Review e7b88ae9 (cycle 11-13..12-12, call was 12-14), stage NOT submitted (Edu submits). KPI row **79545dfe** created + linked: **$3,787.62 / 32 (29 new + 3 existing) / $118.36**, recommend_budget blank (no written December number from Brian). Meta (Brian's 2671066020034494) $2,680.42 / 20 GHL-verified in-area (Meta counts 26: 2 out-of-state ZIPs, 4 never reached GHL), TuneUp $87.40 vs Replacement $176.87 per verified lead; LSA $1,107.20 / 12 of 17 ($92.27) after transcribing all 11 recordings + 6 messages (lsa-call-wins-log.md); PPC $0. ⚠ LSA migrated by Google to Pay-per-lead PMax **24618661423** ~12-08 (old LSA campaign 21160819856 PAUSED); 12-12 Brian added 6 account-level sitelinks. ⚠ GHL: no Facebook contact since 12-08 (Meta 10 leads 12-10..12-16), and since 11-25 FB contacts arrive without fb-ma tags/opportunity → ask 2 to Angela (Mo). Notes to Angela in additional_paid_ads_notes: December budget in writing, GHL sync, FB lead outcomes from ServiceTitan, unanswered LSA message leads + 12-02 Blythe replacement candidate, AI phone receptionist FYI. Meta 12-16 4:40 AM (Edu, ads MCP): TuneUp $40 → $25, Replacement $60 → $75. Detail: strategy-review-nov-2026-DRAFT.md (content final). Read-only, no account changes.

## 2026-12-21 — AT tasks (Gui, via Claude)

**PPC 8634274092:** still 100% off. $0 / 0 impr 12-14..12-20 and 12-07..12-13, 0 enabled campaigns, no change_event; Dec 1-20 $0. 7-Day Google = N/A. KPI - Google Search row c49c0306 (Unclear, N/A note). Task: https://app.agencytitan.com/tasks/instance/8df14192-108e-4550-8575-de0400c32f48
- **LSA (PPL PMax 24618661423 in 4904262993), week 12-14..12-20 vs 12-07..12-13:** $182.36 / 4 calls / 3 charged = $60.79 per charged lead (prior $421.38 = old LSA $255.36 + PPL $166.02 / 6 leads / 6 charged / $70.23). Charges 12-15 $97.05 + 12-18 $85.31 (12-17 charged call has no cost yet); 12-16 call uncharged. Impr 293, clicks 32, Mon-Fri only. Underspending vs the $1,142.86/d API figure (not budget-limited). 30d 11-21..12-20 $1,124.89 / 18 leads / 15 charged / $74.99, all Active (TSD rates/marks under fu-161); calls not transcribed this pass. Dec 1-20 LSA $828.01. KPI - LSA ccb351e6. Task: https://app.agencytitan.com/tasks/instance/9a6e133f-7fa8-4ab7-b33d-c909cb2ae6c1
- Dec 1-20 all-in: LSA $828.01 + Meta $2,034.22 + PPC $0 = $2,862.23. Read-only, no account changes. Meta in meta-ads-log.md.

## 2026-12-29 — AT tasks (Gui, via Claude)

**PPC 8634274092:** still 100% off. $0 / 0 impr in 7d 12-22..12-28 (and 12-15..12-21), 14d 12-15..12-28 (and 12-01..12-14), 30d 11-29..12-28 (and 10-30..11-28); 0 enabled campaigns, change_event since 11-30 empty, 32 conversion actions enabled with 0 conv. 7-Day / 14-Day / 30-Day Google = N/A, all completed. KPI - Google Search row 3839d08d (Unclear, N/A note). Tasks: https://app.agencytitan.com/tasks/instance/91c4d12e-ac2c-4c18-b765-04b299fbe486 · https://app.agencytitan.com/tasks/instance/e2d2ceff-2cd0-415e-abd1-f68c95041ede · https://app.agencytitan.com/tasks/instance/dc295230-cf43-48e9-844f-d7cd63c4572a
- **LSA (PPL PMax 24618661423 in 4904262993), week 12-22..12-28 vs 12-15..12-21 (Christmas week):** $248.85 / 3 leads (2 calls + 1 msg) / 3 charged = $82.95 (prior $182.36 / 4 calls / 3 charged / $60.79). Charges 12-24 $98.77 + 12-28 $150.08; 12-25 served (33 impr) at $0; Mon-Fri only. Underspending vs the $1,142.86/d API figure (not budget-limited); PPL campaign tCPA $310 (not changed in change_event since 11-30; only Brian's 12-12 sitelinks). Transcribed locally (lsa-call-wins-log.md): 12-24 Fort Mohave Christmas Eve heat pump out, same-day tech ✅; 12-28 Havasu loud compressor (2001 system) booked next morning ✅; 12-28 Needles message, team texted back ⏳. 3 of 3 real. KPI - LSA row 4c93b800 (weekly + 30-day keys). Task: https://app.agencytitan.com/tasks/instance/4340a68b-a46a-437f-852f-aa14313d2451
- **LSA 30d 11-29..12-28 vs 10-30..11-28:** $1,137.47 ($540.24 old LSA to 12-08 + $597.23 PPL) / 16 leads (11 calls / 5 msg) / 15 charged / $75.83 (prior $776.48 / 15 / 12 charged / $64.71). No credit states → true CPL $75.83, credits 0, credit requests 0; booking rate blank (all 16 ACTIVE). By transcript: 7 booked, 5 open (4 msgs + 12-02 Blythe = likely same homeowner who booked 01-13 on 12-17), 1 lost on price (12-18 wanted free diagnostic), 3 not leads (11-30 refrigeration, 12-07 hang-up, 12-16 delivery uncharged) → 13 real = $87.50. Charged non-leads for fu-161: 11-30 refrigeration msg, 12-07 hang-up. Task: https://app.agencytitan.com/tasks/instance/9570d5cf-7afc-4caa-a008-9371c060835c
- **Dec 1-28 all-in:** LSA $1,076.86 + Meta $2,839.26 + PPC $0 = $3,916.12 (no written December budget from Brian). Read-only, no account changes. Meta in meta-ads-log.md.
