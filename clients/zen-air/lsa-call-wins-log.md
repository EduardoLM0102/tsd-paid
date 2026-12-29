# Zen Air — LSA Call Wins Log

Scope: Local Services Ads account 3740502923, leads created 2026-10-10 → 2026-11-08 (Client Strategy Review Oct/Nov). 10 phone leads, 10 recorded calls, pulled with `pull_lsa.py` straight from Google Ads (Zen Air has no CallRail) and transcribed locally with faster-whisper (small.en). Names and streets can come out misspelled; treat them as leads to verify, not records. Google's status (BOOKED/DECLINED/ACTIVE) is what the office tapped in the LSA app and is shown beside the transcript outcome, never instead of it. Audio and full transcripts stay in `_pessoal/call-wins/zen-air/` (gitignored).

Legend: ✅ Booked · ⏳ Open/follow-up needed · ❌ Not a lead · ⚠️ IVR-only

## 2026-10-15
- **09:10 · 79s · LSA · DECLINED ("hiring??") · not charged** — 20-year-old asking about helper/entry-level HVAC openings; sent to the Join Our Team page. ❌ Job seeker.
- **16:16 · 168s · LSA · BOOKED (returning customer) · not charged** — existing customer in Milton, HVAC unit leaking, tech scheduled for the next day (door code arranged). ✅ Booked (existing customer, counted per the 11-12 rule).

## 2026-10-16
- **08:17 · 52s · LSA · DECLINED (tech application) · not charged** — applicant checking on his HVAC technician application. ❌ Job seeker.

## 2026-10-19
- **09:23 · 130s · LSA · DECLINED · not charged** — furnace stopped overnight, 40°F; office had no tech that day (emergencies + one tech out), booked next day 12:00–2:30 with a callback if a slot opened. ✅ Booked, new heating repair (LSA mark is wrong).

## 2026-10-20
- **11:22 · 106s · LSA · DECLINED (fleet services) · not charged** — auto shop offering fleet services, got Eddie's email. ❌ Vendor.

## 2026-10-21
- **13:00 · 28 min · LSA · BOOKED (2 addresses, both paid) · not charged** — existing member with two properties: booked a maintenance visit for Nov 12 and a next-day visit for a rental unit with no heat, paid on the call. ✅ Booked (existing customer). Transcript contains spoken card details: never copy them.

## 2026-10-22
- **13:32 · 284s · LSA · DECLINED · not charged** — upstairs heat stopped a few days earlier; Steve (alone in the office, crane job going on) scheduled Landon for ~9:00 next morning, text confirmation sent. ✅ Booked, new heating repair (LSA mark is wrong).

## 2026-10-28
- **14:04 · 87s · LSA · ACTIVE · CHARGED $62.40** — caller in Astoria NY looking for "David" about a job at his house; wrong number. ❌ Not a lead. Rate bad in the LSA inbox (ours, credit is Google's call).

## 2026-11-04
- **10:28 · 85s · LSA · DECLINED · not charged** — existing customer paying for the previous day's service with the card on file. ⏳ Existing customer, admin call (counted as existing per the 11-12 rule; weakest of the 4).

## 2026-11-05
- **15:57 · 223s · LSA · DECLINED · not charged** — existing customer: salesman Hugh quoted her a replacement for a second (upstairs) unit, too much for now, she wants him to call her friend who is shopping a 4-ton unit. ⏳ Existing customer + referral of a new prospect (counted as existing per the 11-12 rule).

## Running tally (10-10 → 11-08)

| Outcome | Count | Detail |
|---|---|---|
| ✅ Booked, new | 2 | 10-19, 10-22 (both heating breakdowns, next-day visits; both show DECLINED in LSA) |
| ✅ Booked, existing customer | 2 | 10-15 PM (Milton, leaking unit), 10-21 (two properties, paid on the call) |
| ⏳ Existing customer, other | 2 | 11-04 payment, 11-05 referral request |
| ❌ Not a lead | 4 | 2 job seekers (10-15 AM, 10-16), 1 vendor (10-20), 1 wrong number (10-28, charged $62.40) |

Counted as qualified in the strategy review: 6 (2 new + 4 existing). LSA spend in the cycle $124.80 (charges 10-10 and 10-28). **Flag for Edu:** the only charged call of the period is the wrong number; 2 real bookings are marked DECLINED by the office so Google's booked rate understates reality; 3 of the 10 calls were job seekers or a vendor (LSA is showing on "Zen Air" searches by job hunters too).

## 2026-12-15
- **11:01 · 291s (+ 12:39 · 101s callback) · LSA (Pay-per-lead PMax) · ACTIVE · CHARGED $62.40** — existing commercial customer (Alpharetta) confirming the tech visit that day, then booked an HVAC inspection for a house they're selling in Kennesaw, Friday 2–4 pm ($200 quoted, asked for a discount); callback moved it to 1–3 pm after the gas is turned on. ✅ Booked (existing customer, counted per the 11-12 rule).

## 2026-12-16
- **12:02 · 809s · LSA (Pay-per-lead PMax) · ACTIVE · not charged** — past customer, 15–20 yr old Honeywell furnace, control board not sending 24V to the gas valve. Tech quoted $1,089 part + labor (+$99 diagnostic if wanted) and the $119/yr plan (10% off, 2-yr labor warranty); caller wants the board replaced and likely the plan. Transfer back to the CSR for scheduling dropped to voicemail; he left a message asking to schedule. ⏳ Open, hot repair job: confirm the office called back.

Tally 12-14 → 12-20: 2 leads, 2 real (1 booked existing customer, 1 open repair from a past customer), 0 junk. Transcribed locally with faster-whisper (small.en + base.en). Flag: the 12-16 dropped transfer.

## 2026-12-22
- **09:28 · ~210s · LSA (Pay-per-lead PMax) · ACTIVE · CHARGED $62.40** — new customer in Alpharetta, next-door neighbor of a current Zen Air customer, no service in a couple of years; signed up for the yearly maintenance membership, first visit booked Mon 12-28, 8-10 am. ✅ Booked, new customer.

## 2026-12-28
- **13:37 · LSA (Pay-per-lead PMax) · same lead as 12-15, no new charge** — the 12-15 commercial customer calling back to pay an invoice. ⏳ Existing customer, admin call (payment details on the recording, not logged).
- **15:56 · message · LSA (Pay-per-lead PMax) · ACTIVE · CHARGED $41.43** — Lawrenceville homeowner, Lennox heat pump shuts down after ~30 min of heating, fuses replaced three times this year, asked for a quote, prefers text. Reply sent 3 min later through an integration ("Would you like to schedule for tomorrow?"). ⏳ Open repair lead, confirm booked.

Tally 12-21 → 12-28: 2 new leads, 2 real (1 booked new customer, 1 open repair), 0 junk; plus 1 existing-customer admin call. 30d (11-29 → 12-28): 4 leads, 4 real (2 booked, 2 open), $166.23, true CPL $55.41. Transcribed locally with faster-whisper (small.en).
