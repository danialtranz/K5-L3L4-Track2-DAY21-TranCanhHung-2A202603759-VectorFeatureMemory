# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Trần Cảnh Hưng · MSSV: 2A202603759 · Mã học viên (`--team`): hv2A202603759

Máy đo: CPU i5-11400H, số lõi 6 vật lý / 12 luồng, RAM 16 GB, hệ điều hành Windows 10, compose dùng (`compose.yaml` + `compose.small.yaml`)

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Nhận auth + validate / 3DS nhẹ | 15 | I/O mạng và kiểm tra sơ bộ; thường ổn định |
| Tra cứu rủi ro / rule engine | 25 | Nhiều rule đồng bộ; cần chỗ cho spike |
| Model điểm gian lận (tabular) | 20 | Infer nhỏ trên feature đã có |
| Tra vector (ANN) | ≤ 25 (p99) | SLO thành phần lab; phần còn lại cho queue |
| Ghi audit / phát hành quyết định | 15 | Ghi log và trả lời issuer |

Vì sao SLO đặt trên p99 chứ không phải trung bình: trung bình che đuôi dài; một giao dịch chậm vẫn làm khách chờ và làm bão hòa worker theo Little. p99 bắt buộc hầu hết yêu cầu nằm trong ngân sách đuôi.

**A2.** p50 và p99 của exact search trên PaySim (`results/fraud.csv`, dòng `index=none`): p50 = 18,332 ms · p99 = 24,547 ms. Ở ~70k hàng nhớ, exact gần chạm trần 25 ms nên ANN chưa bắt buộc cho SLO độ trễ, nhưng đã không còn lề. Từ khoảng vài trăm nghìn–triệu vector (linear scan tỉ lệ với N) thì ANN trở thành bắt buộc để giữ p99.

**A3.** Đầu gối trong `results/ramp.csv` / `ramp.png`: QPS tăng mạnh tới conc≈4–8 rồi bão hòa (~1400 QPS ở conc=8), sau đó p99 vượt 25 ms từ conc=16 (p99=29,48 ms). `L=X*R` bám sát `conc` (vd conc=8 → L=7,99; conc=16 → L=16,01) — closed-loop đúng Little. Điểm vận hành an toàn: conc≤8 (~1417 QPS, p99=13,09 ms). Số replica cho 2000 TPS: ⌈2000 / 1417⌉ ≈ **2 replica** (mỗi replica giữ điểm trước đầu gối).

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (kèm `results/pareto.png`):

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| pg-hnsw | (mặc định) | 141,0 | 371,1 | 893,8 | ef_search=20 | 0,9005 | 1704,8 |
| pg-vchordrq | (mặc định) | 26,8 | 394,4 | 855,4 | probes=10 | 0,9052 | 931,5 |
| qd-int8 | (mặc định) | 194,6 | 402,0 | 425,6 | ef=32 | 0,9039 | 2129,9 |

VectorChord so với HNSW: build nhanh hơn nhiều (26,8 s vs 141 s) nhưng tại recall≥0,90 QPS thấp hơn (931 vs 1704) — trả giá probe IVF/RaBitQ. `halfvec`: chưa đo trên máy này; lý thuyết float16 ~½ dung lượng cột vector, tăng mật độ cache/SIMD nên QPS có thể tăng nếu bottleneck là băng thông bộ nhớ.

**B2.** Ba lần chạy lại cùng một điểm (cấu hình: `pg-hnsw`, `ef_search=40`): QPS 1031,5 / 1062,5 / 1051,0 (dao động ~±1,5%); recall ổn định 0,9557. Khác biệt tối thiểu đáng tin giữa hai cấu hình: khoảng **≥3–5% QPS** (lớn hơn spread đo được) hoặc khác biệt recall rõ trên nhiều lần chạy; chênh lệch 1–2% QPS không đủ để kết luận.

**B3.** Bảng PaySim (`results/fraud.csv`):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| none | exact | 1,0000 | 1,00 | 0,8915 | 0,9796 | 24,547 |
| hnsw | ef_search=5 | 0,4736 | 0,50 | 0,8442 | 0,9602 | 1,671 |
| hnsw | ef_search=10 | 0,9418 | 1,00 | 0,8570 | 0,9740 | 1,996 |
| hnsw | ef_search=40 | 0,9578 | 1,00 | 0,8730 | 0,9756 | 1,754 |
| hnsw | ef_search=100 | 0,9671 | 1,00 | 0,8856 | 0,9780 | 2,573 |
| ivfflat lists=265 | probes=1 | 0,8813 | 1,00 | 0,8886 | 0,9783 | 1,494 |
| ivfflat lists=265 | probes=8 | 1,0000 | 1,00 | 0,8915 | 0,9796 | 2,675 |
| hnsw m=4,efc=16 | ef_search=5 | 0,4695 | 0,50 | 0,8725 | 0,9652 | 1,413 |
| hnsw m=4,efc=16 | ef_search=40 | 0,9330 | 1,00 | 0,8946 | 0,9793 | 1,785 |

- **B3a.** `fill` < 1 ở `hnsw.ef_search=5` (fill≈0,50): ef_search < k nên hàng đợi tìm kiếm không đủ để trả đủ k láng giềng — API vẫn trả ít hơn k, không exception. Metric production: theo dõi `result_count < k` / fill-rate và alert khi fill < 1.
- **B3b.** (i) ef_search=5 vs exact: recall giảm mạnh (1,0→0,47) trong khi catch@1% chỉ giảm 0,8915→0,8442 — đuôi xếp hạng vẫn bắt được nhiều fraud ở FPR cố định. (ii) m=4: đồ thị thưa hơn, recall@ef=40 = 0,933 (thấp hơn HNSW mặc định 0,958) nhưng catch@1% có lúc cao hơn (0,8946) — catch không tuyến tính với recall@k.
- **B3c.** Exact đạt catch/AUC cao nhất nhưng p99≈24,5 ms đã sát ngân sách ở 70k hàng; 100 triệu giao dịch exact không khả thi trong 25 ms → cần ANN + giám sát fill/catch chứ không chỉ recall.
- **B3d.** `fraud_rate_by_week` trong bank-prepare lệch theo tuần (tuần 0≈0,002 → tuần 4≈0,028): phân phối trôi → láng giềng cũ lệch khái niệm. Luật độ tươi (insert lag ≤2 s trong race) chỉ đảm bảo bản ghi mới có mặt; không thay thế việc refresh/retrain khi concept drift theo tuần.

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`) — trích yếu:

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 1 (9,78%) | post-filter | 0,39 | 0,3763 | 1,88 | 0 | HNSW |
| 1 (9,78%) | iterative-strict | 1,00 | 0,9427 | 2,48 | 0 | HNSW |
| 1 (9,78%) | exact-btree | 1,00 | 1,0000 | 17,85 | 0 | btree+sort |
| 18 (1,04%) | post-filter | 0,05 | 0,0467 | 1,60 | 0 | HNSW |
| 18 (1,04%) | iterative-relaxed | 1,00 | 0,9577 | 10,65 | 0 | HNSW |
| 18 (1,04%) | exact-btree | 1,00 | 1,0000 | 6,74 | 0 | btree+sort |
| 95 (0,20%) | post-filter | 1,00 | 1,0000 | 3,68 | 0 | btree+sort |
| 95 (0,20%) | qdrant | 1,00 | 1,0000 | 6,36 | 0 | payload exact |

- **C1.** Fill kỳ vọng post-filter ≈ ef_search × share: chi nhánh 1 → 40×0,0978≈3,9 trên 10 → fill≈0,39 (khớp đo 0,391); chi nhánh 18 → 40×0,0104≈0,42 → fill đo 0,048 cùng bậc suy giảm. `foreign_rows=0` chưa đủ: có thể không rò nhưng **thiếu k** (fill thấp) → recall nghiệp vụ sụt.
- **C2.** Chi nhánh nhỏ nhất (95, 0,2%): planner chọn **btree bitmap + sort** (exact trên tập đã lọc). Exact-btree ở chi nhánh ~10% đắt (p99≈17,9 ms). Luật: chi nhánh lớn → HNSW (+ iterative); chi nhánh rất nhỏ → exact trên bitmap/btree rẻ hơn ANN có filter.
- **C3.** `iterative-strict` dừng khi đủ k thỏa filter (fill=1, recall cao); `iterative-relaxed` nới điều kiện quét → recall có thể cao hơn một chút nhưng thứ tự khoảng cách trên tập đã lọc không còn đúng tuyệt đối nên **phải sort lại phía ngoài** theo distance.
- **C4.** Kết quả `leak` (`results/leak-20261207-201502.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| analyst + SET LOCAL branch | 1864 | 0 | đường an toàn |
| analyst quên SET branch | 0 | 0 | fail-closed |
| pool: request trước SET, sau quên | 17605 | 17605 | rò session pool |
| view superuser (invoker=false) | 180000 | 178136 | owner bypass RLS |
| view security_invoker=true | 1864 | 0 | sửa đúng |
| hàm SECURITY DEFINER | 10 | 8 | owner thấy cross-branch |
| hàm SECURITY INVOKER | 2 | 0 | sửa đúng |
| role BYPASSRLS (etl) | 180000 | 178136 | thiết kế ETL — cần audit |

  Sửa/CI (GUIDE 2.4): (1) pool — reset `SET LOCAL`/DISCARD mỗi checkout, test 2 request liên tiếp trên một connection; (2) view — bắt buộc `security_invoker=true`, CI grep DDL; (3) hàm — mặc định INVOKER, cấm DEFINER trên top-k trừ allowlist; (4) BYPASSRLS — allowlist + audit log, CI kiểm tra role membership.
- **C5.** Qdrant: bắt buộc payload filter `branch_id` (+ payload index); không có RLS SQL. Cái giá: ở chi nhánh nhỏ chuyển sang exact payload scan; ở chi nhánh lớn là filtered HNSW — phải tự enforce filter ở mọi API path vì không có lớp SQL fail-closed.

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất: `results/leaderboard.csv` team=hv2A202603759, engine=qd-int8, params=ef=48, qps=1423,6, p99=22,67, recall=0,9385, slo_met=True (lượt 20:41:17; `results/race-hv2A202603759-qd-int8-*.json` tương ứng). `submission/race-config.json`: team=hv2A202603759, engine=qd-int8, opt="", set=ef=48.

`insert_lag_p99_s`: 0,127 · `erasure_lag_p99_s`: 0,133 · `write_ratio`: 0,996

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. Chọn điểm trước đầu gối ramp (conc race=16 sát ngưỡng p99; A3 cho thấy conc=16 đã p99≈29 ms trên pg-hnsw) nên ưu tiên engine ghi nhanh — Qdrant int8 — thay vì chỉ tối đa hóa QPS đọc.
2. Sweep B1: qd-int8 đạt recall≥0,90 với QPS cao hơn pg ở cùng mức; ef=48 nằm giữa ef=32 (recall sát sàn) và ef=64 (p99 dễ vượt 25 ms dưới conc=16).
3. Churn/race pg-hnsw: insert_lag p99 hàng chục giây (>>2 s) dù p99 đọc ổn — SLO freshness loại pg trên máy 2 lõi compose.small.
4. B3: catch@1% giảm chậm hơn recall khi ef nhỏ → giữ recall≈0,94 (ef=48) đủ cho nghiệp vụ mà không cần ef quá lớn làm phình p99.
5. C4/C5: cô lập chi nhánh với Qdrant dựa vào payload filter bắt buộc; race không thay thế leak tests — vẫn cần CI cho pool/DEFINER nếu dùng Postgres song song.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

**Đề xuất: kiến trúc kết hợp.** Đường nóng “tìm giao dịch tương tự” chạy trên **Qdrant scalar-int8** (`ef=48`, cấu hình race). **PostgreSQL** giữ sổ cái giao dịch, audit, RLS chi nhánh và là nguồn sự thật khi tắt ANN. Lý do: trên máy lab, pg-hnsw đọc được p99 nhưng **insert_lag** dưới ghi đồng thời vượt SLO 2 s; Qdrant giữ được freshness + erasure trong ngân sách race.

1. **Số đo (lab).** Race tốt nhất (`leaderboard` / `race-*-qd-int8`): p99 = **22,67 ms**, QPS = **1423,6**, recall = **0,9385**, ghosts = 0, `insert_lag_p99_s` = **0,127**, `erasure_lag_p99_s` = **0,133**, `write_ratio` = **0,996**. Sweep: qd-int8 rẻ nhất recall≥0,90 là `ef=32` (QPS ≈ 2129). Fraud PaySim: catch@1% HNSW `ef_search=40` ≈ **0,873** (`fraud.csv`). Chi nhánh ~1%: post-filter fill ≈ **0,05** → bắt buộc iterative scan (PG) hoặc payload filter/index (Qdrant), không chỉ “0 foreign row”.

2. **Cô lập chi nhánh.** PG: RLS (+ iterative). Qdrant: **bắt buộc** filter `branch_id` + payload index ở mọi API. Đã chạy đủ 8 phép `leak` (C4): fail-closed khi thiếu ngữ cảnh; lộ rõ pool tái sử dụng session, view `SECURITY DEFINER`, hàm DEFINER, role `BYPASSRLS`. Rủi ro còn lại: Qdrant không có RLS SQL — thiếu filter là lỗi ứng dụng. Mitigation: middleware bắt buộc filter, CI leak suite, reset connection pool, cấm DEFINER/BYPASSRLS ngoài allowlist có audit.

3. **Dữ liệu nhạy cảm và quyền xoá.** Bộ nhớ tra cứu chứa trên lịch sử giao dịch → theo NĐ 356/2025 **Đ.4 khoản 1 điểm k** thuộc **dữ liệu nhạy cảm** (phân quyền hạn chế, quy trình, biện pháp bảo mật — Đ.4 khoản 2). Chủ thể có quyền yêu cầu xoá (Luật 91/2025 **Đ.4**, thực hiện theo **Đ.14**); **Đ.19** liệt kê trường hợp xử lý không cần đồng ý (gồm phòng chống tội phạm) — *hội đồng/pháp chế quyết định khi nào được giữ hồ sơ; memo không kết luận ngoại lệ cụ thể*. Cơ chế kỹ thuật: xoá theo `customer_id` (lineage); lab đo `erasure_lag_p99_s` ≈ 0,13 s — **nút thắt so với hạn NĐ 356 Đ.5 khoản 4 (ngày làm việc) là quy trình/pháp chế, không phải engine**. Sau xoá: VACUUM (PG) / optimizer (Qdrant) để giảm ghost trên đĩa; “xoá an toàn, chặn khôi phục trái phép” (Đ.14 khoản 3) cần thêm kiểm soát backup/replica. Embedding **không** mặc định hết là dữ liệu cá nhân (Luật 91 Đ.2 / Đ.12: mã hoá vẫn có thể là dữ liệu cá nhân nếu giúp nhận dạng).

4. **Vận hành TT 09/2020** (*tự xác minh hiệu lực sửa đổi sau 2020*). Lập luận đề xuất: bước tra trong luồng phê duyệt thẻ **cấp độ 3** (Đ.5 — phục vụ khách 24/7). Vector gắn giao dịch khách → xếp **thông tin cá nhân** theo Đ.4 khoản 3 (giao dịch); áp dụng kiểm soát truy cập tối thiểu và biện pháp bảo vệ khi lưu/trao đổi; nếu nội bộ xếp thêm “bí mật” thì Đ.8 khoản 3 (mã hoá/bảo vệ) áp dụng đầy đủ — **đề xuất mã hoá at-rest cho collection Qdrant và volume PG**. Thêm Qdrant = hệ thống thứ hai cùng cấp: quy trình vận hành/tách env (Đ.20), sao lưu 24h + offsite + thử khôi phục năm (Đ.22), log đăng nhập/cấu hình/truy cập/hiệu năng (Đ.26), tài khoản dịch vụ gắn người chịu trách nhiệm + hạn chế admin (Đ.28, 30), kiểm thử/rollback trước production (Đ.37, 41, 42).

5. **Rollback.** Feature flag tắt ANN → trả về rule/model tabular + (tuỳ chọn) exact trên PG; Postgres SoT không đổi. Rollback image/config Qdrant và bật lại collection cũ; mục tiêu phục hồi cấp 3 trong **4 giờ** (Đ.49–52) sau diễn tập. Nếu catch giảm sau release: giữ traffic trên flag off cho tới khi ef/index được hiệu chỉnh.

6. **Giới hạn bằng chứng.** PaySim mô phỏng; Cohere chỉ proxy độ khó; closed-loop đánh giá thấp đuôi mở; 100K vector trong RAM ≠ quy mô production; đo trên compose.small (2 lõi/engine), Windows Docker. Thứ hạng Phần D lấy từ lượt giảng viên chạy lại `race-config.json`. Đây **không phải tư vấn pháp lý** — mọi xếp loại/cấp độ/ngoại lệ lưu trữ cần pháp chế ngân hàng xác nhận trên văn bản chính thức.

## Ghi chú dùng AI

Có dùng trợ lý AI (môi trường Cursor) để giải thích khái niệm, gợi ý lệnh `lab.py`, đọc lỗi kết nối Docker/Postgres trên Windows, và góp ý câu chữ báo cáo/memo. **Toàn bộ số đo và lập luận trong báo cáo do tôi chịu trách nhiệm:** đã đối chiếu lại với `results/*.csv`, `results/pareto.png`, `results/ramp.png`, `results/leak-*.json`, `results/leaderboard.csv` và `results/race-*.json` trên máy của tôi trước khi nộp. Không dùng AI để bịa số liệu hay sửa tay `results/`.
