# King's Window Services — Meta Ads log

Account 483679897962388.

## 2026-11-19 — Client Video Audit: 9 finished video ads never reached Paid

9 finished ads from Oct 13 sit in Sara's 'KINGS ADS' folder (copied 10-27); no task to Paid, no approval task. Meta still runs old AD I-IV (video 31% of $445/14d); lead ad static. Next: AM confirms client approval, then launch same day (fu-187).
Full audit + readiness plan: `paid/relatorios/client-video-audit-2026-11/README.md`.

## 2026-10-26 — AT optimization tasks (Gui, via Claude)

Read-only, nothing changed in Meta.

**7d 10-19..10-25:** $69.90, 0 leads, only the awareness campaign TSD_02.26_TOF_AWARENESS_CBO_Creatives ($10/d, REACH, freq 1.96, CPM $3.67, CTR 0.15%). Prior week $294.65 / 6 leads / $49.11.
**⚠ Lead campaign dark since 10-17:** Guilherme Farias paused both ABO lead ad sets (Power Editor) and turned on the new DCT ad set Richlandtx_Broad_18.65_M.F_Dynamic ($30/d), but its only ad GlassReplace_Ads1,2,3_Dynamic_callform_FO (120254214546330721) failed to create ("Unknown Error When Creating Ad", WITH_ISSUES). 0 impressions since.

**Update 2026-10-26 (later):** the creation failure was a **Meta-side bug**, not a setup error (issue code 2465018, ad stuck in "Update Required"). Gui resubmitted the ad in Power Editor at 5:43 PM: status Update Required → Pending Process; `ads_get_errors` returns 0 errors on the ad and on the ad set (ad set ACTIVE, $30/d, waiting on its only ad). Not serving yet. Recheck 10-27 for impressions and leads; if still pending, turn the old GlassReplace ad set back on as a stopgap.

**Recheck 2026-10-27: NOT fixed.** At 5:51 PM on 10-26 (8 min after the resubmit) the ad fell back to WITH_ISSUES with the same error ("Unknown Error When Creating Ad: Something went wrong when creating your ad. Please try creating your ad again."). 0 impressions, $0 on 10-27. Resubmitting the same ad does not clear it: create a new ad in the DCT ad set and delete the broken one, or re-enable the old GlassReplace ad set as a stopgap. AT 7-Day + 30-Day Meta notes corrected.
**30d 09-26..10-25:** lead campaign $945.54 / 28 leads / $33.77. Winner GlassReplace_Image_callform_FO $627.38 / 24 / $26.14 (control); mirror ad $318.16 / 4 / $79.54. Awareness ad set $301.37, reach 24,103, freq 3.53, hook 16.81%, retention 6.72%, no ARL (REACH + cap 3/7d).

**Staged, not applied:** recreate the DCT ad (or reactivate the GlassReplace ad set as stopgap); lead campaign to CBO; awareness rebuild as ARL no cap (from 10-19); refresh awareness videos (running since 02-26); 2nd angle test (same-day broken glass) as its own DCT ad set.

Tasks (completed): [7-Day Meta](https://app.agencytitan.com/tasks/instance/492ee1ff-e02b-42db-bb1a-28e106b96829), [30-Day Meta](https://app.agencytitan.com/tasks/instance/7f437bd5-fa5f-4cce-84fb-de0e383594af). KPI - Meta 594bfb89.

## 2026-11-03 — AT optimization tasks (Gui, via Claude)

Read-only, nothing changed in Meta.

**7d 10-27..11-02:** $71.83, 0 leads, awareness only (TSD_02.26_TOF_AWARENESS_CBO_Creatives: 21,893 impr, reach 11,195, freq 1.96, CPM $3.28, CTR 0.16%, hook 14.4%, retention 6.2%). Prior week $70.12 / 0.
**⚠ Lead campaign STILL DARK (17 days, since 10-17):** ad GlassReplace_Ads1,2,3_Dynamic_callform_FO (120254214546330721) still WITH_ISSUES, 'Unknown Error When Creating Ad' (code 2465018). Activity log: no change since the 10-26 5:51 PM fallback. DCT ad set ACTIVE ($30/d) but $0; old ABO ad sets PAUSED.

**Staged, not applied:** create a NEW ad in the DCT ad set and delete the broken one, or re-enable the old GlassReplace ad set as stopgap (urgent); lead campaign to CBO; awareness as ARL no cap; refresh awareness creative.

Task (completed): [7-Day Meta](https://app.agencytitan.com/tasks/instance/40dbd800-414f-49b4-9d1e-ea9fb3570d8e). KPI - Meta cde68bf8.

## 2026-11-09 — AT optimization tasks (Gui, via Claude)

Read-only, nothing changed in Meta.

**7d 11-02..11-08:** $66.97, 0 leads, awareness only (TSD_02.26_TOF_AWARENESS_CBO_Creatives: 23,754 impr, reach 12,358, freq 1.92, CPM $2.82, CTR 0.14%, $5.42 per 1,000 reached, hook 14.1%, retention 6.9%). Prior week $72.16 / 0.
**⚠ Lead campaign STILL DARK (23 days, since 10-17):** ad 120254214546330721 still WITH_ISSUES (code 2465018, last update 10-26 17:51). Activity log since 11-01: only a billing event, nobody touched it. Old ABO ad sets paused.

**Staged, not applied:** NEW ad in the DCT ad set (delete the broken one) or re-enable the GlassReplace ad set as stopgap (urgent, 3rd week); lead campaign to CBO; awareness as ARL no cap; refresh awareness creative.

Task (completed): [7-Day Meta](https://app.agencytitan.com/tasks/instance/f4c80451-60b9-4cdb-8e9e-46302cab1b64). KPI - Meta 553e77bd.

## 2026-11-16 — AT optimization tasks (Gui, via Claude)

Read-only, nothing changed in Meta.

**7d 11-09..11-15:** $316.48, 8 leads, $39.56 per lead on all spend, CPM $10.53, CTR 0.44% (prior $66.98 / 0). Lead ad set Richlandtx_Broad_18.65_M.F (back ON 11-10, Edu): $246.41 / 8 leads / $30.80 CPL, CTR 1.37%, freq 1.80, only ad GlassReplace_Image_callform_FO (control). Awareness TX_Broad_Homeowners_18.65_M.F (REACH, cap 3/7d): $70.07, reach 11,553, freq 1.95, CPM $3.11, CTR 0.13%, creative since 02-26.
**⚠ Broken DCT ad set Richlandtx_Broad_18.65_M.F_Dynamic (120254214478390721) still ACTIVE at $30/d**, $0; ad 120254214546330721 still WITH_ISSUES. Activity log since 11-09: only the 11-10 re-enable. Not touched.

**Staged, not applied:** pause the DCT ad set (or delete its ad) so it can't double lead spend if Meta clears the error, rebuild from scratch without the Willis TX pin; lead campaign to CBO; awareness as ARL no cap + creative refresh; same-day broken glass angle test; ask AM how the 8 leads turned out.

Task (completed): [7-Day Meta](https://app.agencytitan.com/tasks/instance/6e65176c-a2a6-4450-a70c-64545f4f49c2). KPI - Meta 045c490c.


## 2026-11-16 (later) — APPLIED: broken DCT ad set PAUSED (Gui's go)

Ad set 120254214478390721 'Richlandtx_Broad_18.65_M.F_Dynamic' (campaign TSD_04.29_BOF_Leads_Evergreen, $30/d, ad stuck WITH_ISSUES since 10-17, $0 spend last 7d) set PAUSED via Meta MCP (live pause, is_draft false), read back PAUSED/PAUSED. Live lead delivery stays on the re-enabled ABO ad set Richlandtx_Broad_18.65_M.F. Prevents the $30/d doubling if Meta ever clears the creation error. A rebuild without the Willis TX pin stays a staged rec.

## 2026-11-24 — AT tasks (Gui, via Claude)

Read-only, nothing changed in Meta.

**7d 11-17..11-23:** $290.08 / 11 leads / $26.37 per lead on all spend, CPM $10.72, CTR 0.45%, freq 2.01 (prior $342.04 / 9 / $38.00). Lead ad set Richlandtx_Broad_18.65_M.F: $220.32 / 11 / $20.03 CPL (best week since the 11-10 re-enable), CTR 1.58%, freq 1.80, only ad GlassReplace_Image_callform_FO. Awareness TX_Broad_Homeowners_18.65_M.F (REACH, cap 3/7d): $69.76, reach 10,242, freq 2.03, CPM $3.35; IMAGE_..._V3 takes 83%. Activity since 11-16: only Gui's DCT ad set pause + billing 11-18.

**Staged, not applied:** keep lead ad set as is; awareness ARL no cap + creative refresh folds into the Growth Engine brand build (1496977c, fu-196); lead campaign to CBO + 2nd angle DCT rebuilt without Willis pin; ask AM how the Meta form leads since 11-10 turned out.

Task (completed): [7-Day Meta](https://app.agencytitan.com/tasks/instance/943187a2-dbee-4326-b490-ee63ec35bd21). KPI - Meta 8ee752bb.

## 2026-11-25 — AT tasks (Gui, via Claude)

Read-only, nothing changed in Meta.

**30d 10-26..11-24 vs 09-26..10-25:** account $820.00 / 20 leads (prior $1,246.92 / 28). Lead ad set Richlandtx_Broad_18.65_M.F (ABO $30/d, only spent from the 11-10 re-enable): $521.47 / 20 / $26.07 CPL, CTR 1.47%, freq 2.15 (prior 30 same ad $627.38 / 24 / $26.14); 7d 11-18..11-24 $214.23 / 9 / $23.80. Awareness TX_Broad_Homeowners_18.65_M.F (REACH, cap 3/7d): $298.53, reach 28,259, freq 3.33/30d (~2/wk, 7d 2.06), CPM $3.17, hook 14.80% (was 16.81%), retention 6.90% (was 6.72%), V3 = 73% of spend, creatives since 02-26. No ARL campaign. Activity since 10-26: only the 11-10 re-enable (Edu), 11-16 DCT pause (Gui), billing.

**Staged, not applied:** ask AM how the 20 form leads since 11-10 turned out; lead campaign to CBO + same-day broken glass DCT ad set rebuilt without the Willis pin; awareness → ARL no cap 3x+/wk with the Oct 13 videos inside the Growth Engine build (1496977c, fu-196, approval fu-187); backup static for the control.

Task (completed): [30-Day Meta](https://app.agencytitan.com/tasks/instance/5082fc65-b15f-40b5-9242-75ed0e0a12da). 30-day keys added to KPI - Meta 8ee752bb (hook 14.8, retention 6.9, reach 28,259, freq 3.33, no ARL).

## 2026-11-30 — AT tasks (Gui, via Claude)

Read-only, nothing changed in Meta.

**7d 11-23..11-29 vs 11-16..11-22:** $288.16 / 13 leads / $22.17 per lead on all spend, CPM $11.40, CTR 0.52%, reach 12,939, freq 1.95 (prior $278.00 / 8 / $34.75). Lead ad set Richlandtx_Broad_18.65_M.F: $217.93 / 13 / **$16.76 CPL** (best week since the 11-10 re-enable; prior $207.81 / 8 / $25.98), CTR 1.76%, freq 1.85, only ad GlassReplace_Image_callform_FO. Awareness TX_Broad_Homeowners_18.65_M.F (REACH, cap 3/7d): $70.23, reach 9,408, freq 2.04, CPM $3.66; V3 80% of spend. Activity log since 11-23: empty. **Nov 1-29:** lead $672.15 / 29 leads ($23.18) + awareness $291.67 = $963.82.

**Staged, not applied:** keep lead ad set, add a backup static for the control; lead campaign to CBO + same-day broken glass DCT ad set without the Willis pin; awareness → ARL no cap 3x+/wk inside the Growth Engine build (waits on AM answers + video OK); ask AM how the 29 November form leads turned out.

Task (completed): [7-Day Meta](https://app.agencytitan.com/tasks/instance/1b4cd262-8ea7-4f30-9fe4-a6dda902c745). KPI - Meta 2f2aa7dd.

## 2026-12-07 — AT tasks (Gui, via Claude)

Read-only, nothing changed in Meta by this pass.

**7d 11-30..12-06 vs 11-23..11-29:** $431.07 / 13 leads / $33.16 per lead on all spend, CPM $7.63, CTR 0.39%, reach 29,257, freq 1.93 (prior $288.16 / 13 / $22.17). Lead ad set Richlandtx_Broad_18.65_M.F: $204.08 / 13 / **$15.70 CPL** (prior $16.76), CTR 1.75%, freq 1.81, control only.
**KELLER BUILD LIVE 12-02 (Edu, Power Editor, 'Jonathan Bannister' actor):** old awareness ad set TX_Broad_Homeowners PAUSED; awareness CBO TSD_02.26_TOF_AWARENESS_CBO_Creatives budget $10 → $44/d; new ad set TSD_12.02_Keller-76248_18.65_M.F_Cap4 (120255001921160721: ZIP 76248, Reach, cap 4/7d, feeds/stories/reels only), 4 image ads V1-V4 (V4 paused, never ran). = Option B Meta line (~$1,327/mo); no YouTube/TikTok/OTT in the Google account. 12-02..12-06: $202.98, reach 23,218 of the 30,043 fence, freq 1.90 in ~4.5 days, CPM $4.61. **12-07 (Edu's login via MCP):** Keller V3 PAUSED; Willis TX pin REMOVED from the lead ad set (ads re-reviewed, control Active).
**Dec 1-6 Meta:** $387.75 (leads $170.20 / 10, awareness $217.55).

**Staged, not applied:** video-first per plan once Lee approves the Oct 13 videos; backup static for the control; lead campaign to CBO + same-day broken glass DCT (Willis blocker gone); ask AM how form leads turned out. Doctrine note only: Keller = Reach + cap 4/7d per plan, not ARL no-cap.

Task (completed): [7-Day Meta](https://app.agencytitan.com/tasks/instance/f4268760-b4b4-428d-aeb0-adac34a245b5). KPI - Meta 791981aa (Health Good).

## 2026-12-21 — AT tasks (Gui, via Claude)

Read-only, nothing changed in Meta by this pass.

**7d 12-14..12-20 vs 12-07..12-13:** $518.18 / 5 leads / $103.64 per lead on all spend, CPM $7.10, CTR 0.35%, reach 37,413, freq 1.95 (prior $515.67 / 8 / $64.46). Lead ad set Richlandtx_Broad_18.65_M.F ($30/d): $208.11 / 5 / **$41.62 CPL** (prior $26.25), CTR 1.63% (up), freq 1.97, control only (since 11-10), no backup. Keller awareness ($44/d, ZIP 76248, Reach, cap 4/7d): $310.07, reach 34,400 (above the ~30k fence estimate), freq 1.96/wk, CPM $4.61; video now 41% of Keller spend.
**12-11 (Edu, ads MCP, 'Jonathan Bannister'):** 9 VIDEO_KingsStory ads added to the Keller ad set; SB01/SB03/SB05 kept live, SB02/04/06/07/08/09 set inactive. Activity since 12-13: billing only ($799.09 on 12-18).
**Dec 1-20 Meta:** $1,421.62 (lead $588.29 / 23 = $25.58; awareness $833.33).

**Staged, not applied:** backup static for the control; lead campaign to CBO + same-day DCT (carried); fresh creative test if lead CPL stays >$40 next week; Keller 3x/wk needs ~$66/d or tighter fence (Edu/AM, client OK); ask AM how December form leads turned out.

Task (completed): [7-Day Meta](https://app.agencytitan.com/tasks/instance/a502f6ed-6bed-401c-a7b9-fbfd2d9e2254). KPI - Meta 2adb96a3 (Health Mixed; cost per result = lead ad set CPL).

## 2026-12-29 — AT tasks (Gui, via Claude)

Read-only, nothing changed in Meta. Christmas week.

**7d 12-22..12-28 vs 12-15..12-21:** $514.56 / 12 leads / $42.88 per lead on all spend, CPM $6.13, CTR 0.39%, reach 42,045, freq 2.00 (prior $531.64 / 5). Lead ad set Richlandtx_Broad_18.65_M.F: $212.56 / 12 / **$17.71 CPL** (prior $41.99), CTR 1.97% (up), freq 2.13, control only. Keller ($44/d, ZIP 76248, Reach, cap 4/7d): $302.00, reach 38,128, freq 2.02, CPM $3.92. Activity log: nothing since 12-19.
**30d 11-29..12-28 vs 10-30..11-28:** account $2,114.91 / 42 leads (prior $928.58 / 25). Lead ad set $910.27 / 42 / $21.67 (prior $629.60 / 25 / $25.18), CTR 1.72%. Keller $1,168.61, reach 83,299, freq 3.16/30d (~2/wk), CPM $4.44, hook 14.10%, retention 8.24% (prior TX_Broad 14.60% / 6.96%); statics V1 $674.94 (58%), videos SB01 $222.95 / SB05 $50.20 / SB03 $31.00 = 26%. No ARL campaign.
**Dec 1-28 Meta:** $2,017.02 (lead $833.84 / 35 = $23.82; awareness $1,183.18).

**Staged, not applied:** backup creative for the 7-week-old control; lead campaign to CBO + same-day DCT (carried); push Keller toward the KingsStory videos (SB01); Keller 3x/wk needs ~$66/d or a tighter fence (Edu/AM, client OK). Lead outcomes not verified.

Tasks (completed): [7-Day Meta](https://app.agencytitan.com/tasks/instance/5ffed408-b366-476d-9cbe-a20c1a574fb3) + [30-Day Meta](https://app.agencytitan.com/tasks/instance/e194132b-fca2-4f19-b66e-b0f43debeb6c). One KPI - Meta row 0ce9ca70 with 30-day keys (hook 14.1, retention 8.24, reach 83,299, freq 3.16, ARL blank; cost per result = lead ad set CPL).
