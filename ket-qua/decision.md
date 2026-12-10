# QC5 decision for DTH after rework

**Release.** Prepared for team sign-off on 2026-12-10 (Vietnam time).

Frozen commit `5794437d621fee6bffabddd223a632687228c198`. The lot covers 24 frames with 210 eligible cuboids within 50 m. It uses the four Round 2 K2 snapshots, `schedule_r2.csv`, and `guideline_v1.md`.

## Rework verified

| Finding | Result |
| --- | --- |
| L2 `s01f22`, white SUV | Restored Car `17056` from the original prediction. Camera projection and 140 LiDAR returns support the box. |
| L2 `s01f22`, two occupied scooters | Added Cyclist `17245` and `17246`. Camera and separate depth clusters support the two boxes, with 59 and 93 returns inside. |
| L3 `s03f33`, pedestrian | Pedestrian `3755` is present and aligned in cam08, with 183 in-box returns. |

The L2 additions were made to the CSV because the author's CVAT task was unavailable locally. The two scooter IDs are snapshot IDs; reconcile them in CVAT before a future export replaces the frozen file.

## Sample and frame adjudication

- Rechecked 60 unique cuboids, 15 per part, using seed `DAY24-DTH-L2B-QC5-49a5220`. All 21 previously pending cases were adjudicated against the camera overlays, LiDAR returns, and `guideline_v1.md`.
- Final sample: **58 pass; 2 major E3 size errors; 0 severe; 0 pending**. The major-error rate is `2/60 = 3.3%`, below the 5% decision limit.
- The sample includes 14 cuboids in the 30–50 m band and 2 Truck/Bus cuboids.
- Four frames were rescanned after rework. No remaining E5 omission was confirmed.

## Decision basis

Release because the sample has no severe errors or unresolved cases, the major-error rate is below 5%, and the post-rework frame scan found no E5 omission. The two E3 findings are `QC021` (Cyclist length outside the size tolerance) and `QC060` (Car van width outside the size tolerance); both are recorded in `qc5.csv`.

The initial Rework decision remains available at commit `b6c6fc4`; this record documents the QC5 rerun on the corrected lot.
