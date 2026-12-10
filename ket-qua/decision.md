# DTH QC5 after rework

**Hold.** Prepared for team sign-off on 2026-12-10 (Vietnam time).

Frozen commit `5794437d621fee6bffabddd223a632687228c198`. The lot covers 24 frames with 210 eligible cuboids within 50 m. It uses the four Round 2 K2 snapshots, `schedule_r2.csv`, and `guideline_v1.md`.

## Rework verified

| Finding | Result |
| --- | --- |
| L2 `s01f22`, white SUV | Restored Car `17056` from the original prediction. Its camera projection and 140 LiDAR returns support the box. |
| L2 `s01f22`, two occupied scooters | Added Cyclist `17245` and `17246`. Camera and distinct LiDAR depth clusters support the two boxes, with 59 and 93 returns inside. |
| L3 `s03f33`, pedestrian | Pedestrian `3755` remains present and aligned in cam08, with 183 in-box returns. |

The L2 additions were made to the CSV because the author's CVAT task was unavailable locally. The two scooter IDs are snapshot IDs. The L2 author should apply the corrections in CVAT and reconcile the generated IDs before any future export replaces this file.

## Decision basis

No remaining E5 omissions were confirmed in the four rescanned frames `s02f00`, `s01f22`, `s03f33`, and `s05f48`. The team QC script flagged no new boxes for the three L2 additions.

Rechecked the same 60 randomly selected boxes across L1-L4 (15 each) using seed `DAY24-DTH-L2B-QC5-49a5220`. All sampled measurements matched the prior pass. The sample includes 14 boxes in the 30 to 50 m band and at least one Truck or Bus. Hold because the Coach-designated hard-frame quota is unverified and 21 sampled cuboids still need adjudication. A final major-defect rate is unavailable while those cases remain open.

Obtain the Coach's hard-frame list, check at least six boxes from those frames, and adjudicate the pending sample cases before signing a release decision. The initial Rework remains available at commit `b6c6fc4`.
