# Napps (Knapp's) — LSA Call Wins Log (Oct 1–15, 2026)

Scope: Google Local Services Ads leads only. These calls don't go through CallRail. Lead list, status, and recordings were pulled from the Google Ads LSA API (LSA account 9239407401, `local_services_lead` + `local_services_lead_conversation`) and transcribed locally. One line per lead; leads with several calls are merged into one line.

**Caveat:** names and spelled details come from an auto-generated transcript on phone-quality audio. "Google status" is what the business marked in the LSA dashboard, and the outcome tag is what the calls show.

**Patterns to flag:**
- **Existing customers call through LSA.** Property managers, a parks department, and repeat customers use this number for ongoing work. Some of those leads are charged even though they aren't new business.
- **Four message leads on 10-14 got only the after-hours auto-reply.** They are a clogged septic line (sent twice), gas line leaks with the meter pulled, and a broken hose with a large water bill. Nothing after the auto-reply is visible.
- **Dispute candidate:** the septic message came in twice (04:13 and 10:26) and was **charged both times**.
- **The LSA account isn't in the team's LSA report script** (`lsa_report.py` lists no Napps account), so Napps LSA has been invisible in the weekly LSA pull.

**Outcome legend:** ✅ Booked · ⏳ Open/follow-up needed · ❌ No contact / not a lead · 🔁 Duplicate of a lead already counted

---

## 2026-10-01

- **11:09 · 241s · LSA · (commercial kitchen)** — Existing commercial customer complaining that fryer hoses were installed backwards on an earlier job. Lead plumber sent the same afternoon to fix it. Google status: Booked (not charged). ❌ Not a new lead (rework on an earlier job).
- **11:40 · 2 calls (353s, 307s) · LSA** — Customer (Erin) setting up an AC maintenance plan after a recent visit. Booked Wednesday, first slot 8:30–9am. Also asked for help with a water-heater warranty claim through another installer. Google status: Booked (charged). ✅ Booked.

## 2026-10-02

- **10:06 · 3 calls (200s, 528s, 52s) · LSA · Gilmer** — Apartment property manager (existing account) opening no-cool tickets for five units (183, 184, 225, 072, 215). Scheduled for that afternoon and the next day. Google status: Booked (not charged). ✅ Booked (multiple service tickets).
- **11:39 · 597s · LSA** — Existing customer asking for a manager about an ongoing job that had to be redone. The office will move forward once the customer sends specs for a table. Google status: Booked (not charged). ⏳ Open — existing-job issue.
- **17:07 · 33s · LSA** — Reached the after-hours answering service; caller said they'd call back Monday. Google status: Declined. ❌ No contact.

## 2026-10-05

- **13:52 · 226s · LSA · Winona** — New homeowner (moved from Colorado) with a clogged kitchen sink. Wants all the plumbing checked. Booked for the next morning. Google status: Booked (charged). ✅ Booked.
- **14:09 · 123s · LSA** — Parks and Recreation department checking on parts lead time for an existing repair. Google status: Booked (not charged). ❌ Not a new lead (status check).

## 2026-10-06

- **08:30 · 160s · LSA · Longview** — Rehab hospital, patient shower not getting hot water. Plumber will head over as soon as one is free. Google status: Booked (charged). ✅ Booked (same-day dispatch).
- **12:40 · 187s · LSA · Tatum** — Business with a drink fridge in the dining area that isn't cooling. Scheduled for the next day. Google status: Booked (charged). ✅ Booked.
- **13:38 · 88s · LSA** — Job seeker asking about HVAC openings (not certified yet). Google status: Declined (not charged). ❌ Not a lead (job seeker).

## 2026-10-08

- **19:42 · 126s · LSA · Longview** — Apartment complex maintenance asking for an on-call plumber after hours, because another company was tied up. Answering service reached the on-call plumber, who agreed to call right back. Google status: Booked (not charged). ✅ Booked (after-hours dispatch).

## 2026-10-09

- **10:13 · 147s · LSA · Gladewater** — Assisted-living building with sewage backing up into sinks in several rooms. Someone scheduled for that afternoon. Google status: Booked (not charged). ✅ Booked.

## 2026-10-10

- **17:15 · 153s · LSA** — Weekend call: wiring on a water heater, found through Google as "nearest water heater replacement." Answering service tried to reach the on-call tech; the outcome isn't in the recording. Google status: Booked (charged). ⏳ Open — confirm.

## 2026-10-14

- **04:13 · message · LSA · Gilmer** — Septic line clogged; laundry backs up into the tub. Only the after-hours auto-reply was sent. Google status: Active (charged). ⏳ Open — reply owed.
- **10:26 · message · LSA · Gilmer** — Same septic message sent again. Google status: New (charged). 🔁 Duplicate of 04:13. **Dispute the second charge.**
- **12:22 · message · LSA** — Four gas-line leaks; the gas company pulled the meter. Google status: New (charged). ⏳ Open — **urgent**, reply owed.
- **17:17 · message · LSA** — Broken water hose pipe, water bill over $1,000, customer on SSI. Only the auto-reply was sent. Google status: Active (charged). ⏳ Open — reply owed.

## 2026-10-15

- **08:17 · 269s · LSA** — Existing customer; an appliance installer knocked off the ice-maker water connection when installing a new fridge. Ticket scheduled. Google status: Active (not charged). ✅ Booked.


## 2026-10-16

- **07:46 · 90s · LSA · Longview area** — Not a customer: a driver reporting one of Napps' vans (plate ending 9441) tailgating every car on Highway 259 from Kilgore to Longview. No callback wanted. Google status: Active (not charged). ❌ Not a lead. *Pass to the owner as a driver-safety complaint.*

---

## Running tally (Oct 1–15, 18 leads)

| Outcome | Count | Detail |
|---|---|---|
| ✅ Booked | 8 | Maintenance plan, five apartment units, Winona sink, rehab hospital shower, Tatum fridge, after-hours apartment plumber, assisted-living sewage, ice-maker line |
| ⏳ Open | 5 | Existing-job issue, weekend water heater, septic message, gas leaks message, hose leak message |
| 🔁 Duplicate | 1 | Septic message sent twice (charged twice) |
| ❌ Not a lead | 4 | Rework complaint, parts status check, job seeker, after-hours no-contact |

*Google's dashboard shows 11 booked. Several of those are existing-customer calls or rework that this log doesn't count as new wins.*

*Oct 16–17 calls added 2026-10-17 (day sections above); the tally table covers Oct 1–15.*

---

# Week 2026-12-14..12-20 (added 2026-12-21, Gui via Claude, 7-Day LSA task)

16 recorded LSA calls + 3 messages from `pull_lsa.py` (9239407401), transcribed locally (faster-whisper small.en + base.en). Names/streets may be mis-transcribed. Google status and charge shown beside the outcome. Category = Google's label, not the job.

## 2026-12-14
- **11:14 · 212s · LSA HVAC · Longview** — Heat not working at a friend's house, address not in their system (new), cash, Spanish-speaking tech requested. Booked. Google: ACTIVE, charged. ✅ Booked (new).

## 2026-12-15
- **08:25 · 262s · LSA "bathroom remodeling"** — Existing customer, toilet seal leaking + faucet swap, tech same morning. Google: ACTIVE, charged. ✅ Booked (existing customer, ad still caught them).
- **08:57 · 119s · LSA "bathroom remodeling"** — Existing job: moved a pipe install to Thursday morning. Google: ACTIVE, not charged. ✅ Existing customer scheduling, not new pipeline.
- **10:21 · 169s · LSA "bathroom remodeling"** — Customer asking about an unbilled generator service from early December. Google: ACTIVE, not charged. ❌ Not a lead (billing).
- **22:13 · message · LSA HVAC** — Central system under 5 years old, service request; only the after-hours auto-reply shows. Google: ACTIVE, charged. ⏳ Open.

## 2026-12-16
- **10:28 · 155s · LSA "bathroom remodeling"** — Heat pump outdoor fan running slow, on emergency heat; email already on file. Booked same afternoon. Google: ACTIVE, charged. ✅ Booked (existing customer).
- **11:23 · 326s · LSA "bathroom remodeling"** — Existing quote for attic duct insulation, booked that afternoon. Google: ACTIVE, not charged. ✅ Booked (existing estimate).
- **13:52 · 374s · LSA "bathroom remodeling"** — Wants an estimate to replace the whole heat pump system; free estimate booked with the HVAC department head. Google: ACTIVE, charged. ✅ Booked (replacement estimate).
- **15:19 · 63s · LSA plumber** — Realtor asking the price of a sewer scope ($200 first hour). Google: ACTIVE, charged. ⏳ Open (became the 12-17 11:06 booking).

## 2026-12-17
- **08:24 · 464s + 08:36 · 47s · LSA plumber** — Leaky toilet + 2 clogged toilets, tech later that morning; caller rang back 12 minutes later to cancel "for now". Google: ACTIVE, charged. ⏳ Open (cancelled).
- **10:41 · 246s · LSA "bathroom remodeling"** — Commercial site, about 240 ft of natural gas + oxygen piping to run; techs who already know the site sent that afternoon / next morning for a quote. Google: ACTIVE, not charged. ✅ Booked (estimate).
- **11:06 · 497s · LSA "bathroom remodeling"** — Same realtor as 12-16 15:19, option period, sewer scope booked same day. Google: ACTIVE, charged. ✅ Booked (same job charged twice).
- **14:26 · message · LSA plumber (unclog drain)** — "today if possible", also messaged other businesses. No reply visible. Google: NEW, charged. ⏳ Open.
- **17:03 · 66s · LSA "bathroom remodeling"** — After-hours answering service, line breaking up, unintelligible. Google: ACTIVE, not charged. ⚠️ No usable contact.

## 2026-12-18
- **09:59 · message · LSA HVAC** — Ductless mini-split under 5 years old, quote request. No reply visible. Google: NEW, charged. ⏳ Open.
- **13:05 · 170s · LSA "bathroom remodeling"** — Commercial customer's mailed payment came back, asked for the PO box. Google: ACTIVE, not charged. ❌ Not a lead (billing).

## 2026-12-19
- **12:12 · 3s + 12:15 · 229s · LSA plumber** — Commercial building needs an estimate for a half-inch copper line repair behind tile (shopping 5 companies); weekend answering service took details for a technician. Google: ACTIVE, not charged. ⏳ Open.

## Running tally (week 12-14..12-20)
| Outcome | Count | Detail |
|---|---|---|
| ✅ Booked, charged | 5 | 12-14 new heating repair, 12-16 heat pump replacement estimate, 12-17 sewer scope (realtor), 2 existing customers |
| ⏳ Open, charged | 5 | 3 messages (2 with no visible reply), 12-16 price check (= the 12-17 booking), 12-17 cancelled toilets |
| ✅ Booked/scheduling, free | 3 | existing customers / existing estimates |
| ⏳ / ❌ / ⚠️ free | 4 | commercial copper estimate open, 2 billing calls, 1 unintelligible |

**Flag for Edu:** $727.99 / 10 charged = 9 distinct leads, 5 booked (~$146 per booked charged lead), 0 junk. Same sewer scope job charged twice (12-16 + 12-17) and the 12-17 cancelled booking are the items to rate (fu-161). 2 charged messages (12-17 drain, 12-18 mini-split) show no reply. "Bathroom remodeling" is a catch-all label here: this week it held plumbing, HVAC, billing and commercial piping calls.

# Week 12-22..12-28 (Christmas week, pulled 2026-12-29 by Gui via Claude)

8 recorded LSA calls + 4 messages from `pull_lsa.py` (9239407401), transcribed locally (faster-whisper small.en). Names/streets may be mis-transcribed. Office closed 12-24 noon + 12-25 (answering service). Category = Google's label, not the job.

## 2026-12-22
- **13:30 · 135s · LSA HVAC** — Quote for a dryer vent run through the wall (fabrication); callback promised. Google: ACTIVE, charged. ⏳ Open.

## 2026-12-23
- **12:41 · 158s · LSA "bathroom remodeling"** — Existing customer, hospital walk-in refrigerator not cooling; tech same afternoon. Google: ACTIVE, not charged. ✅ Booked (existing customer, ad still caught them).

## 2026-12-24
- **03:28 · message · LSA plumber** — Outside faucet leaking; only the after-hours auto-reply shows. Google: ACTIVE, charged. ⏳ Open.
- **11:58 · 93s · LSA "bathroom remodeling"** — Personal call to staff. Google: ACTIVE, not charged. ❌ Not a lead.

## 2026-12-25
- **09:00 · 136s · LSA plumber · Kilgore** — Commercial: motel washer drain backing up; answering service, plumber to call back. Google: ACTIVE, charged. ⏳ Open.

## 2026-12-26
- **21:04 · message · LSA plumber** — Kitchen sink not draining; only the auto-reply shows. Google: ACTIVE, charged. ⏳ Open.

## 2026-12-27
- **15:27 · 104s · LSA "bathroom remodeling" · Longview** — Mall store AC out (earlier 06:08 attempt, no recording); service booked for the next morning. Google: ACTIVE, not charged. ✅ Booked (new, commercial).

## 2026-12-28
- **07:28 · message · LSA plumber** — Commercial cast iron line replacement quote; only the auto-reply shows. Google: ACTIVE, charged. ⏳ Open.
- **08:21 · 64s · LSA "bathroom remodeling"** — Existing customer, washer drain stopped up again; tech sent. Google: ACTIVE, not charged. ✅ Booked (existing customer).
- **08:33 · 265s · LSA plumber · Waskom** — New customer, clogged sink; booked same afternoon ($139 trip fee quoted). Google: ACTIVE, charged. ✅ Booked (new).
- **13:48 · message · LSA "bathroom remodeling"** — Review-posting spam. Google: NEW, not charged. ❌ Not a lead.
- **16:31 · 253s · LSA "bathroom remodeling"** — Existing customer approved a heat kit quote. Google: ACTIVE, not charged. ✅ Approved (existing customer).

## Running tally (week 12-22..12-28)
| Outcome | Count | Detail |
|---|---|---|
| ✅ Booked, charged | 1 | 12-28 Waskom sink clog (new) |
| ⏳ Open, charged | 5 | 12-22 dryer vent quote, 12-25 Kilgore motel drain, 3 messages with auto-reply only |
| ✅ Booked/approved, free | 4 | 3 existing customers (hospital fridge, washer drain, heat kit) + 1 new commercial (mall store AC) |
| ❌ Not a lead, free | 2 | personal call, review spam message |

**Flag for Edu:** $428.71 / 6 charged = 6 real requests (no junk charged), 10 qualified incl. free leads (~$43 each), 5 booked/approved on the call. 3 charged messages (12-24, 12-26, 12-28) show only the auto-reply, and the 12-17/12-18 messages are still NEW: callback ask already with Angela. Still to rate under fu-161: the 12-16/12-17 duplicate sewer scope charge.
