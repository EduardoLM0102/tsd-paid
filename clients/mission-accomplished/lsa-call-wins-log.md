# Mission Accomplished — LSA Call Wins Log

Scope: every Google Local Services lead on the dedicated LSA account 4904262993 from 2026-10-09 to 2026-11-07 (the Oct/Nov strategy review cycle). That's 15 leads: 12 calls (all recorded), 2 messages and 1 online booking. Calls were pulled with `pull_lsa.py` and transcribed locally with faster-whisper (small.en). Names and streets may come out wrong in the transcription, so street addresses and emails are left out on purpose.

The Google status (what the client's team marked in the LSA inbox) and whether the lead was charged are shown next to the transcript outcome, never in place of it.

Legend: ✅ Booked · ⏳ Open/follow-up needed · ❌ Not a lead · ⚠️ IVR-only

## 2026-10-09
- **10:10 · 211s · LSA call · Lake Havasu (Charles)**: AC fan runs outside but no cold air, unit trying to start and failing. Booked same day, Jose 2 to 5 PM. Unit age unknown, maybe ~15 years. ✅ Booked (repair visit). Google: BOOKED, charged. Possible replacement opportunity if the unit is old.
- **10:25 · 55s · LSA call**: Asked if they service portable roll-around AC units. Team said no, replace it instead. ❌ Not a lead (service not offered). Google: DECLINED, **charged**.
- **18:46 · LSA message**: "RV AC not working, pump not working, just motor", quote request. ❌ Not a lead (RV). Google: DECLINED, charged then **credited**.

## 2026-10-20
- **09:39 · 61s · LSA call**: Restaurant "make line" (refrigerated prep table) not holding temperature. Team said they don't do refrigeration. ❌ Not a lead (service not offered). Google: DECLINED, **charged**.
- **11:08 · LSA message**: Quote request for a **new central AC unit**, 1,100 sq ft home, electric AC / gas heat. The client's AI scheduler ("Tina") replied twice asking for a phone number (11:09 and 12:09). No reply from the customer, no human follow-up visible. ⏳ Open, real **replacement** lead that went nowhere. Google: DECLINED, charged.

## 2026-10-21
- **09:55 · 79s · LSA call · apartment complex**: Maintenance person, AC keeps blowing transformers, they can't find the short. Team quoted the $99 diagnostic (waived if repairs are approved). Caller will check with the owner and call back. ⏳ Open, real repair lead (commercial/rental). Google: DECLINED, charged.

## 2026-10-23
- **14:18 · 226s · LSA call · Lake Havasu (John)**: Rental house, outdoor condenser not running, out for 1.5 to 2 months, already swapped the capacitor. Old Goodman, original to the house. Booked Monday 11 AM to 2 PM. ✅ Booked (repair visit). Google: ACTIVE (not marked booked), charged. Strong replacement candidate (old unit, out for months, landlord).

## 2026-10-26
- **09:10 · 78s · LSA call**: Wants a labor-only quote for two houses (5-ton + 4-ton systems, ~600 ft of ductwork), customer supplies the equipment. Team only prices full systems ($7k to $25k range given). ❌ Not a lead under the client's policy (labor-only). Google: DECLINED, **charged**. Note: that's ~9 tons of equipment; worth asking Brian if he'd quote the full systems.
- **12:30 · 14s · LSA call**: Went straight to "Your call has been forwarded to an automated voice messaging system." ⚠️ IVR-only, midday. Google: DECLINED, not charged.

## 2026-10-27
- **09:00 · 139s · LSA call**: Delivery driver (freight company) calling back about a delivery, said nobody answered last time. Put on hold, then "everybody is currently on the phone". ❌ Not a lead. Google: ACTIVE, not charged.

## 2026-10-29
- **11:04 · LSA online booking**: Booked through the LSA booking button, no details in the API. ✅ Booked per Google, can't be verified from here. Google: BOOKED, charged.

## 2026-10-30
- **09:20 · 22s · LSA call**: Only the IVR greeting played twice ("press 1..."), caller hung up before reaching anyone. ⚠️ IVR-only. Google: DECLINED, **charged**.
- **10:17 · 230s · LSA call · Ehrenberg AZ**: Park model RV, heat pump package unit under warranty, heating coil burned out. Team was honest: with the 3-hour round trip it would cost $200 to $400 in labor, so buy the part online. Caller will research and call back if needed. ⏳/❌ Open but unlikely. Google: **BOOKED** (the transcript shows nothing was booked), charged.

## 2026-11-02
- **18:03 · 112s · LSA call · Mohave County (Vince)**: Wanted dryer vent cleaning only. Team doesn't do dryer vents alone, offered a free whole-house duct cleaning estimate. Booked for the next day, 11 AM to 2 PM. ✅ Booked (free estimate, upsell from a small ask). Google: ACTIVE (not marked booked), charged.

## 2026-11-06
- **08:11 · 6s · LSA call**: Hung up during the IVR greeting. ⚠️ IVR-only. Google: ACTIVE, not charged.

## Running tally (2026-10-09 to 2026-11-07)

| Outcome | Count | Detail |
|---|---|---|
| ✅ Booked | 4 | 10-09 AC repair, 10-23 rental AC repair, 11-02 duct cleaning estimate (all three confirmed in the transcript), 10-29 online booking (Google only) |
| ⏳ Open | 3 | 10-20 new AC quote (message, no phone), 10-21 apartment complex (waiting on owner), 10-30 park model RV warranty (unlikely) |
| ❌ Not a lead | 5 | portable AC, RV AC message, commercial refrigeration, labor-only install, delivery driver |
| ⚠️ IVR-only | 3 | 10-26 (voicemail system), 10-30 (hung up at IVR), 11-06 (6s) |

Spend for the period: $790.83, 12 charged leads, 1 credited.

**Flag for Edu**
- **Real leads = 7 (4 booked + 3 open), same count as the AT row, but a different set than the "not declined" count.** The client's LSA statuses don't match what happened: 2 real leads are marked DECLINED (the new-AC quote and the apartment complex), 2 booked calls are still ACTIVE, and the RV call is marked BOOKED though nothing was booked. Their statuses can't be used as the lead-quality signal.
- **Dispute candidates (charged, not a lead):** portable AC (10-09), commercial refrigeration (10-20), IVR hang-up (10-30), maybe labor-only (10-26). The 10-09 one is probably past Google's 30-day dispute window already; the others still have time.
- **One out of three is a service they don't offer.** RVs show up twice (Lake Havasu / Parker / Ehrenberg have lots of RVs and park models), plus portable units and refrigeration. Worth checking the LSA job types and service-area settings, and asking Brian if he wants RV/park model work or not.
- **The only explicit replacement request was lost to the AI texting bot.** "Tina" asked twice for a phone number and nobody followed up by hand. Replacement is 60% of Brian's planned budget, so this is the lead type he cares about most.
- **Replacement signals on repair calls aren't being picked up.** The 10-09 (~15-year-old unit) and 10-23 (old Goodman, out for 2 months, rental) calls are classic replacement candidates. Nobody mentioned financing or replacement on the call; that's for the tech on site, but worth telling Brian.
- **Phone handling:** the person who answers is quick and books well with clear time windows. But every call starts with a ~15 to 20 second "press 1" IVR, and 3 of 12 callers never got past it (one at midday went to the voicemail system). Also, the AI texting bot gives **(928) 517-7775** while the old Meta ads used 928-517-7702: confirm which number goes on the new Meta lead forms.
- **No leads at all from Oct 10 to Oct 19.**

**Sent to the AM (2026-11-10):** AT Internal Request `3de43e31` "LSA lead review and Facebook payment method", submitted by Edu, Execution = Angela. Asked the office to fix the LSA statuses, follow up on the 10-20 replacement quote, say yes/no on RV and park model work, and confirm the phone number for the Meta forms. Told her we're disputing the 10-20 commercial refrigeration and 10-30 IVR hang-up calls (10-26 labor-only left out). Disputes not filed yet (fu-140).

**2026-11-12 dispute attempt (fu-140), via Cowork + API read:** both target leads show "Rating submitted" in the LSA UI (status Archive = API DECLINED) with no dispute option. API `credit_details.credit_state` = UNSPECIFIED for 347255880 (10-20 refrigeration) and 349098042 (10-30 IVR hang-up): a rating was given (likely by the office when they declined it) but NO credit was requested or granted. For comparison the 10-09 RV message 345281710 shows CREDITED (11-06), so that route works when the rating carries a credit-eligible reason. Nothing changed in the account. Windows close ~11-19 (10-20 lead) and ~11-29 (10-30 lead).

**2026-11-12 CLOSED (Edu):** there is no LSA dispute anymore. You rate a lead bad and Google refunds it or not. These two were rated and not refunded, so nothing more to do. fu-140 closed.

---

# November Review cycle (2026-11-13 to 2026-12-12)

Added 2026-12-17 (Gui, via Claude). 17 LSA leads on 4904262993 (11 recorded calls, 6 messages), pulled with `pull_lsa.py` and transcribed locally with faster-whisper (small.en). Google moved the profile into Pay-per-lead PMax 24618661423 around 12-08; leads keep coming through the same lead API. Names and streets left out on purpose.

## 2026-11-17
- **LSA message**: heating and cooling maintenance quote. Only the "got your message" auto-reply went out. ⏳ Open, real request. Google: DECLINED, charged.

## 2026-11-19
- **LSA message**: quote to clean the blower wheel on a rooftop AC/heat pump. AI scheduler asked for a phone number 4 times through 11-21, no reply. ⏳ Open. Google: ACTIVE, charged.
- **LSA message**: heater not pulling gas, system under 5 years. AI scheduler asked for a phone twice, no reply. ⏳ Open. Google: ACTIVE, charged.

## 2026-11-23
- **09:16 · 45s · LSA call**: freight delivery driver arriving with two units. ❌ Not a lead. Google: ACTIVE, not charged.
- **12:28 · 45s · LSA call**: body shop telling the owner his truck is done. ❌ Not a lead. Google: ACTIVE, not charged.

## 2026-11-24
- **17:31 · 148s + 17:58 · 113s · LSA calls · Blythe CA**: tenant with no heat, then his mother about the same job. Team needs the landlord to call to authorize. ⏳ Open (one request; the second charge is a duplicate). Google: ACTIVE, both charged.

## 2026-11-25
- **15:53 · 289s · LSA call · Ehrenberg AZ**: new property manager of a mobile-home park (existing customer in their system) wants replacement quotes for 2 units, maybe mini-splits. Estimate booked for 12-01. ✅ Booked (existing customer, replacement opportunity). Google: ACTIVE, charged.

## 2026-11-30
- **LSA message**: hotel asking about commercial kitchen refrigeration. ❌ Not a lead (service not offered, same as 10-20). Google: ACTIVE, charged.

## 2026-12-02
- **12:55 · 718s + 13:49 · 130s · LSA calls · Blythe CA**: homeowner, ~20-year-old unit, compressor out; the home warranty contractor wants to fit a non-matching compressor and charge ~$1,000 for tubing. Wants a second opinion; Brian explained repair vs replace (and that a new system with a 10-year warranty can cost less than the warranty plan). Will call back after talking to the warranty company. ⏳ Open, replacement candidate. Google: ACTIVE, charged.
- **LSA message**: AC tripping the breaker, "need someone to come check it out". Replied "Hi", bot asked for a phone, no human follow-up visible. ⏳ Open. Google: ACTIVE, charged.

## 2026-12-07
- **07:59 · 444s · LSA call · Kingman**: heater stopped, house at 65. AI receptionist "Tina" answered first; caller asked the price 4 times and asked for an agent, then a person booked Jose for 11 AM to 2 PM same day. ✅ Booked. Google: ACTIVE, charged.
- **16:29 · 39s · LSA call**: hung up after the IVR and the AI greeting. ⚠️ IVR-only. Google: ACTIVE, charged.

## 2026-12-08
- **LSA message**: diagnose no heat at a rental house, heat pump under 5 years. Only the auto-reply went out. ⏳ Open. Google: ACTIVE, charged.

## 2026-12-09
- **09:47 · 194s · LSA call · Fort Mohave**: two 4-ton rooftop units, heat out on both. Booked same day 11 to 2. ✅ Booked. Google: ACTIVE, charged.

## 2026-12-11
- **08:11 · 172s · LSA call · Lake Havasu**: duct cleaning plus plenum insulation coming apart, in town only this weekend. Booked same afternoon. ✅ Booked. Google: ACTIVE, charged.
- **LSA message**: duct cleaning after renovation/pests, 1,501 to 2,500 sq ft, "double wide in Salome, Arizona". ⏳ Open (Salome is at the edge of the area). Google: ACTIVE, charged.

## Running tally (2026-11-13 to 2026-12-12)

| Outcome | Count | Detail |
|---|---|---|
| ✅ Booked | 4 | 11-25 replacement estimate (existing customer), 12-07 Kingman heater, 12-09 Fort Mohave rooftop units, 12-11 Havasu duct cleaning |
| ⏳ Open | 8 | 11-17, 11-19 x2, 12-02 breaker, 12-08 rental (messages, no human follow-up), 11-24 Blythe tenant (landlord), 12-02 Blythe second opinion, 12-11 Salome duct cleaning |
| ❌ Not a lead | 4 | delivery driver, body shop, hotel refrigeration, 11-24 duplicate call |
| ⚠️ IVR-only | 1 | 12-07 39s |

Spend: $1,107.20 ($941.18 classic LSA + $166.02 pay-per-lead PMax), 15 charged leads, 12 qualified = $92.27 each.

**Flag for Edu**
- Every call answered by a person (or reaching one) that had a real need got booked the same day; the open pile is the messages, where the AI scheduler asks for a phone and nobody follows up by hand. 5 of 6 message requests went nowhere.
- AI phone receptionist now answers first (12-07): one caller fought it for a price before booking, another hung up. Told Angela as FYI.
- Charged non-leads for fu-161: 11-30 refrigeration, 12-07 hang-up, 11-24 duplicate call.

---

# Addendum 2026-12-29 (Gui, via Claude): leads 2026-12-12 to 2026-12-28

Pulled with `pull_lsa.py` (4904262993, now Pay-per-lead PMax 24618661423), 7 recordings transcribed locally (faster-whisper small.en). Same rules as above; names and streets left out.

## 2026-12-15
- **16:26 · 311s · LSA call · Bullhead City**: heat pump blows cool air only, system about 5 years old, thermostat batteries already changed. Booked next day 11 to 2. ✅ Booked. Google: ACTIVE, charged.

## 2026-12-16
- **09:01 · 57s + 12-23 11:15 · 51s · LSA calls**: freight driver with a compressor delivery, then a second delivery a week later. ❌ Not a lead. Google: ACTIVE, not charged.

## 2026-12-17
- **14:05 · 725s · LSA call · Blythe CA**: 20-year 5-ton unit, compressor out, insurance claim; the insurer's contractor wants ~$1,000 to $1,500 extra for piping and refuses a new unit, she wants her own replacement quote. Brian booked a visit for Wed 01-13 9 AM and asked for the claim paperwork. ✅ Booked (replacement opportunity). Reads like the same homeowner as the 12-02 Blythe "second opinion" call. Google: ACTIVE, charged.

## 2026-12-18
- **13:27 · 53s · LSA call**: heating problem, asked for a free diagnostic; told $99, waived if repairs are approved; caller declined. ⏳ Lost on price (real need, not booked). Google: ACTIVE, charged.

## 2026-12-24
- **10:49 · 298s · LSA call · Fort Mohave**: owner calling from California, tenants (older couple) with no heat on Christmas Eve, 2.5-year-old heat pump. Jose sent around 2 PM same day. ✅ Booked. Google: ACTIVE, charged.

## 2026-12-28
- **LSA message · Needles CA**: central AC 5 to 10 years old shuts off and only sometimes comes back, new thermostat already installed, several techs already looked at it. Auto-reply, then a human text 2 h later asking for name, address and time. ⏳ Open. Google: ACTIVE, charged.
- **16:03 · 227s · LSA call · Lake Havasu**: loud compressor hum in heat and cool, system likely original to a 2001 house. Booked next morning 8 to 9. ✅ Booked (replacement candidate). Google: ACTIVE, charged.

## Running tally addendum (2026-12-13 to 2026-12-28)

| Outcome | Count | Detail |
|---|---|---|
| ✅ Booked | 4 | 12-15 Bullhead City, 12-17 Blythe replacement quote (01-13), 12-24 Fort Mohave, 12-28 Havasu |
| ⏳ Open / lost | 2 | 12-18 price shopper (lost), 12-28 Needles message |
| ❌ Not a lead | 1 | 12-16/12-23 freight delivery (not charged) |

Spend 12-13..12-28 (PPL PMax): $431.21, 6 charged leads, 6 real = $71.87 each. 30 days 11-29..12-28: $1,137.47, 16 leads, 13 real ($87.50), 7 booked on the call.

**Flag for Edu:** every real caller reached Brian and booked, including Christmas Eve; the 12-17 Blythe insurance replacement (01-13) is the biggest open ticket. Messages still lag (12-28 got a human text after 2 h, better than before). No new charged non-leads this stretch.
