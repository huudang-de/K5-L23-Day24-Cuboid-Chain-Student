# QC5 decision for DTH ? Rework

QC lead Tuan-Bach. Review prepared on 2026-12-10 (Vietnam time) for team sign-off.

The frozen lot is commit `49a5220b15c4fac131705e96ce25433dd00bdbd6`, with the four `r2_L*_K2.csv` snapshots, `schedule_r2.csv`, and `guideline_v1.md`. The lot covers 24 frames and has 206 eligible cuboids within 50 m. The logs use those frozen files and the matching Data-VF camera images and LiDAR.

## Finding that determines the decision

Severe E5 omissions were verified on **2 of 4 scanned frames**. The L2 SUV on `s01f22` is about 26.2 m away. The L3 pedestrian on `s03f33` is about 11.3 m away. Both are within 30 m. Rework takes precedence over the sampling shortfall once an in-scope severe E5 is verified. The possible scooter omissions on `s01f22` are pending adjudication and were excluded from the two confirmed findings.

## Sample and coverage

- Random seed `DAY24-DTH-L2B-QC5-49a5220`. Selected 60 unique boxes, 15 each from L1, L2, L3 and L4. A heavy vehicle and at least one box in the 30-50 m band per part were selected first. The rest were drawn without replacement within each part.
- The sample includes 14 boxes in the 30-50 m band and 2 Truck or Bus boxes.
- The preliminary camera and LiDAR screen found no confirmed major or severe defects among the sampled boxes. It retained 21 pending cuboid cases. A final major-defect rate is unavailable while these cases are open.
- The Coach-designated hard-frame list was unavailable. The minimum of six sample boxes from those frames remains unverified.
- The frame scan used the smallest in-scope frame count in each part, with ties resolved by frame ID. Scanned `s02f00`, `s01f22`, `s03f33`, and `s05f48`.

## Rework and recheck

L2 and L3 should correct the confirmed omissions in CVAT. Review the overlapping scooters, obtain the Coach's hard-frame list, and adjudicate the pending cuboids. Then freeze the corrected set and rerun QC5. Keep this first set of logs with the frozen commit for traceability.
