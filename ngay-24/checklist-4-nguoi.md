# Checklist công việc nhóm 4 người · Day 24

- **Nhóm:** DTH (`K5-L2B-DAY24-DTH-CuboidChain`)
- **Thành viên & bí danh:**
  - `huudang-de` (M1 · phần việc `L1`)
  - `hungvu208` (M2 · phần việc `L2`)
  - `hungnv0903` (M3 · phần việc `L3`)
  - `Tuan-Bachuv` (M4 · phần việc `L4`)
- **Tổng số frame:** 24 frame (6 frame × 4 phần việc `L1`–`L4`)

---

## 0. Chuẩn bị trước khi bắt đầu (14:00)

- [ ] **GitHub & Repo (`huudang-de`):** Đổi tên fork Public thành `K5-L2B-DAY24-DTH-CuboidChain`, mời `hungvu208`, `hungnv0903`, `Tuan-Bachuv` làm collaborator. Cả 4 người clone về máy.
- [ ] **TEAM.md (`huudang-de`):** Đã điền sẵn trong `TEAM.md` (nhớ chép sang `ket-qua/TEAM.md` trước khi nộp).
- [ ] **Môi trường CVAT local (cả 4 người):** Bật CVAT (`http://localhost:8080`), kiểm tra `/api/server/about`, cài `cvat-sdk` khớp 2 số đầu và chạy kiểm tra:
  ```sh
  python check_setup.py --cvat-url http://localhost:8080 --cvat-user TEN_DANG_NHAP --data-vf "DUONG_DAN_DATA_VF"
  ```
- [ ] **4 đầu mối trách nhiệm xuyên suốt buổi:**
  - [ ] **`huudang-de` — Guideline & mã lỗi:** Soạn `guideline_v0.md`, `cr_form.csv`, `guideline_v1.md`, kiểm tính nhất quán mã lỗi.
  - [ ] **`hungvu208` — Gom audit & snapshot:** Theo dõi đủ `snapshots/` qua từng lượt, gom `audit_log_r1.csv`, `audit_log_r2.csv`, chạy `labkit`.
  - [ ] **`hungnv0903` — Sprint script:** Phụ trách `ket-qua/checks.py` (≥ 6 luật), chạy `script_eval.py`, `bev_viz.py`, `audit_report.py`, viết `script_report.md`.
  - [ ] **`Tuan-Bachuv` — Nghiệm thu QC 5 & Gold:** Tổ chức lấy mẫu QC 5, gom `qc5.csv`, `qc5-frames.csv`, chốt `decision.md`/`qc5.pdf`, ghi `gold_report.md` và ghép `present.pdf`.

---

## 1. Chặng T1–T2 · Chia lượt, Guideline v0 & Pre-label (14:00–14:45)

- [ ] **`hungvu208` (chạy lệnh chia lượt):** Lưu 24 mã frame Coach cấp vào `local/frames.txt`, tạo lịch vòng 1:
  ```sh
  python scripts/session.py local/frames.txt huudang-de hungvu208 hungnv0903 Tuan-Bachuv --out ket-qua/schedule.csv
  ```
- [ ] **`hungvu208`:** Ghi SHA256 danh sách frame (in ở terminal), mã nhóm `DTH`, SEED vào `ket-qua/session.md`.
- [ ] **`huudang-de`:** Viết `ket-qua/guideline_v0.md` (tối đa 1 trang, có ít nhất 5 Rule ID đo được).
- [ ] **Từng tác giả (`huudang-de` làm `L1`, `hungvu208` làm `L2`, `hungnv0903` làm `L3`, `Tuan-Bachuv` làm `L4`):**
  - [ ] Tạo/mở task CVAT 3D trên máy mình với đúng 6 frame được giao, kiểm ảnh camera.
  - [ ] Chạy PointPillars ở repo Day 14, chuyển CSV và đẩy pre-label vào task trống (`prelabel.py to-csv` → `prelabel.py push`).
  - [ ] Xuất snapshot gốc: `ket-qua/snapshots/r0_L1.csv` … `r0_L4.csv`.

---

## 2. Chặng T3 · Kiểm chéo Vòng 1 (14:45–15:30)

> Chuyền trực tiếp trên máy tác giả, xuất snapshot ngay sau khi lưu, ghi audit ngay khi kiểm.

| Phần việc | Tác giả (T) | K1 vòng 1 | K2 vòng 1 | Snapshot cần có |
| :--- | :--- | :--- | :--- | :--- |
| **L1** | `huudang-de` | `hungvu208` | `hungnv0903` | `r1_L1_T.csv`, `r1_L1_K1.csv`, `r1_L1_K2.csv` |
| **L2** | `hungvu208` | `hungnv0903` | `Tuan-Bachuv` | `r1_L2_T.csv`, `r1_L2_K1.csv`, `r1_L2_K2.csv` |
| **L3** | `hungnv0903` | `Tuan-Bachuv` | `huudang-de` | `r1_L3_T.csv`, `r1_L3_K1.csv`, `r1_L3_K2.csv` |
| **L4** | `Tuan-Bachuv` | `huudang-de` | `hungvu208` | `r1_L4_T.csv`, `r1_L4_K1.csv`, `r1_L4_K2.csv` |

- [ ] **Cả nhóm:** Hoàn thành đủ 12 snapshot vòng 1 trong `ket-qua/snapshots/` và điền `ket-qua/audit_log_r1.csv` (≥ 90% dòng có mã lỗi, mức và bằng chứng).
- [ ] **`hungvu208`:** Chạy kiểm tra mốc Vòng 1:
  ```sh
  python -m labkit --checkpoint round-1
  ```

---

## 3. Chặng T4–T5 · Sprint Script & Duyệt thay đổi (15:30–16:30)

- [ ] **`hungnv0903`:** Chép `scripts/checks_starter.py` thành `ket-qua/checks.py` và viết thêm **ít nhất 3 hàm `rule_*`** (tổng ≥ 6 luật).
- [ ] **`hungnv0903`:** Chạy đánh giá script vòng 1 và báo cáo audit:
  ```sh
  python scripts/script_eval.py ket-qua/checks.py ket-qua/audit_log_r1.csv --snapshots ket-qua/snapshots --schedule ket-qua/schedule.csv --data-vf "DUONG_DAN_DATA_VF" --round 1 --flags-out ket-qua/flags_eval_r1.csv --out ket-qua/script_eval_r1.json
  python scripts/audit_report.py ket-qua/audit_log_r1.csv --schedule ket-qua/schedule.csv --out ket-qua/audit_report_r1.json
  ```
- [ ] **`hungnv0903`:** Với cờ `khop_audit=0`, dùng `scripts/bev_viz.py` kiểm tra trên ảnh BEV (không commit ảnh BEV) rồi viết `ket-qua/script_report.md` (nêu rõ recall/precision kèm tử số, mẫu số, giải thích `null` nếu có).
- [ ] **`huudang-de` & cả nhóm:** Tổng hợp điểm yếu vòng 1 vào `ket-qua/member_report_v0.md`. Mỗi thành viên chốt **1 chỉ số và mục tiêu cải thiện** cho vòng 2.
- [ ] **`huudang-de`:** Lập `ket-qua/cr_form.csv` (mã đề xuất đổi guideline), duyệt thay đổi và cập nhật `ket-qua/guideline_v1.md` (có changelog ghi rõ mã đề xuất đã duyệt).

---

## 4. Chặng T6 · Kiểm chéo Vòng 2 có cổng QC (16:30–17:10)

- [ ] **`hungvu208`:** Tạo lịch vòng 2 (giữ T và frame, đổi chỗ K1/K2):
  ```sh
  python scripts/session.py local/frames.txt huudang-de hungvu208 hungnv0903 Tuan-Bachuv --round 2 --out ket-qua/schedule_r2.csv
  ```

| Phần việc | Tác giả (T) | K1 vòng 2 | K2 vòng 2 | Snapshot cần có |
| :--- | :--- | :--- | :--- | :--- |
| **L1** | `huudang-de` | `hungnv0903` | `hungvu208` | `r2_L1_T.csv`, `r2_L1_K1.csv`, `r2_L1_K2.csv` |
| **L2** | `hungvu208` | `Tuan-Bachuv` | `hungnv0903` | `r2_L2_T.csv`, `r2_L2_K1.csv`, `r2_L2_K2.csv` |
| **L3** | `hungnv0903` | `huudang-de` | `Tuan-Bachuv` | `r2_L3_T.csv`, `r2_L3_K1.csv`, `r2_L3_K2.csv` |
| **L4** | `Tuan-Bachuv` | `hungvu208` | `huudang-de` | `r2_L4_T.csv`, `r2_L4_K1.csv`, `r2_L4_K2.csv` |

- [ ] **Cả nhóm:** Trước khi chuyền máy ở mỗi lượt, chạy cổng QC `python ket-qua/checks.py ...` trên bản vừa lưu; ghi nhận số cờ, cờ đã xử lý và lý do giữ lại.
- [ ] **Cả nhóm:** Hoàn thành đủ 12 snapshot vòng 2 và `ket-qua/audit_log_r2.csv`.
- [ ] **`hungnv0903` & cả nhóm:** Chạy lại `script_eval.py --round 2 --schedule ket-qua/schedule_r2.csv` và hoàn thành `ket-qua/member_report_v1.md` (đo lại đúng chỉ số đã chốt ở T4–T5 theo cùng định nghĩa/đơn vị).

---

## 5. Chặng T7–T8 · Nghiệm thu QC 5 & Đối chiếu Gold (17:10–17:35)

- [ ] **`hungvu208` & `Tuan-Bachuv`:** Khóa bộ snapshot v1 (`r2_L1_K2.csv` … `r2_L4_K2.csv`), `schedule_r2.csv` và `guideline_v1.md`.
- [ ] **`Tuan-Bachuv` & cả nhóm:** Lấy mẫu **ít nhất 60 cuboid** trong 50 m của cả nhóm (đủ hạn ngạch `L1`–`L4`) vào `ket-qua/qc5.csv` và quét frame tìm vật thiếu hộp vào `ket-qua/qc5-frames.csv`.
- [ ] **`Tuan-Bachuv`:** Mở `docs/qc5.html` nhập số liệu, chốt quyết định (**Release / Hold / Rework**) và lưu `ket-qua/decision.md` (hoặc `ket-qua/qc5.pdf`).
- [ ] **`hungvu208`:** Chạy kiểm tra mốc QC:
  ```sh
  python -m labkit --checkpoint qc
  ```
- [ ] **`Tuan-Bachuv`:** Khi Coach mở Gold, ghi số liệu đối chiếu vào `ket-qua/gold_report.md` (không lưu file Gold vào repo).

---

## 6. Chặng T9 · Trình bày, Exit Ticket & Nộp bài (17:35–18:00)

- [ ] **`Tuan-Bachuv` & cả nhóm:** Hoàn thiện `ket-qua/present.pdf` đủ **5 slide** (chỉ dùng bảng, biểu đồ, sơ đồ; **không** chèn ảnh camera, ảnh CVAT, ảnh BEV; mọi kết luận phải có số).
- [ ] **Từng thành viên (`huudang-de`, `hungvu208`, `hungnv0903`, `Tuan-Bachuv`):** Mở `docs/lab-day24.html#exit` làm bài **Exit ticket** cá nhân (3 câu).
- [ ] **`hungvu208`:** Soát toàn bộ hồ sơ nộp:
  ```sh
  python -m labkit --checkpoint submit
  ```
- [ ] **`hungvu208` & `huudang-de`:** Kiểm tra file trước khi commit (đảm bảo không lọt BIN/PCD, ảnh camera, ảnh BEV, Gold):
  ```sh
  git add -- ket-qua/
  git diff --cached --name-only
  ```
- [ ] **`huudang-de`:** Commit và `git push` lên fork Public `K5-L2B-DAY24-DTH-CuboidChain`.
- [ ] **Từng thành viên (cả 4 người):** Mở URL fork bằng cửa sổ ẩn danh kiểm tra truy cập được, rồi nộp link fork lên LMS trước hạn.
