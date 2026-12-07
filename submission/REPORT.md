# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Nguyễn Nhật Minh · MSSV: 2A202603745 · Mã học viên (`--team`): `hv2A202603745`

Máy đo: i5-1235U, 12 CPU logic, RAM 7,63 GiB; Windows 11/Debian WSL2. A–C và Qdrant trước 21:57: VM 3,64 GiB/Python 3.13.5; sau dọn ổ/restart: RAM tối đa 6 GiB, swap 4 GiB. Lượt cuối dùng Python 3.12.16; race dùng Pydantic 1.10.27 (dependency không pin, được qdrant-client cho phép); mọi pin trong requirements giữ nguyên. PaySim/lọc nhánh một client: Windows/Python 3.13.7, tính tham chiếu ngoài VM. `compose.yaml` gốc: mỗi engine 4 CPU ghim riêng/3 GiB. `PGHOSTADDR=127.0.0.1`, ICT, BLAS/OMP 1 luồng WSL/4 native. Dừng năm container khác và engine không đo. Race1 không pin generator; race2 pin `0-3,8-11`, sau thu hồi cache Linux vì host thiếu RAM. Rehearsal PG cuối pin `4-11`. Tải vẫn tranh tài nguyên host; không gán chênh môi trường cho thuật toán.

Ngày đo 07/12/2026. Giữ nguyên frozen và kết quả CLI. Rehearsal cuối 22:28 giảm VM xuống 4 GiB (swap 4 GiB), vẫn trượt; các race đã nộp dùng VM 6 GiB. [Pareto](../results/pareto.png)/[ramp](../results/ramp.png) gốc gộp điểm 8/16 client và dòng lỗi dù trục ghi c=8: chỉ là tổng quan raw. B1 dùng cùng 8 client/errors=0; giữ dòng lỗi để chẩn đoán.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Mạng và gateway | 20 | Hai chiều request/response |
| Xác thực, lấy trạng thái tài khoản | 10 | Kiểm quyền và dữ liệu nền |
| Tính feature trước giao dịch | 10 | Không dùng thông tin tương lai |
| Tra vector | ≤ 25 (p99) | Giới hạn chi phí bước bổ sung |
| Model gian lận | 10 | Suy luận sau khi có hàng xóm |
| Rule và quyết định | 10 | Kết hợp hạn mức, chính sách |
| Ghi audit tối thiểu | 5 | Lưu dấu vết quyết định |
| Dự phòng hàng đợi, jitter | 10 | Tránh dùng hết ngân sách ở tải bình thường |
| **Tổng ngân sách thiết kế** | **100** | Đây là ước lượng phân bổ, không phải số đo |

SLO đặt trên p99 để kiểm soát các giao dịch chậm mà trung bình che khuất. Tuy nhiên, cộng p99 các bước không bảo đảm p99 end-to-end: các đuôi có thể tương quan hoặc xảy ra ở các request khác nhau. Cần đo cả luồng và kiểm timeout/fallback dưới tải mở.

**A2.** `results/fraud.csv`, none, 16:12:10 native: p50 **13,307**, p99 **24,154 ms**; control WSL 16:53:45: **13,010/22,301 ms**. Cả hai recall/fill=1, catch@1%=0,8915. Exact đủ cho một client/70.119 vector 10 chiều, chưa chứng minh tải cao điểm. Giả định tuyến tính theo N, giữ số chiều/tải/cache: `70119×25/24,154≈72.575` hàng, hoặc ≈78.605 theo WSL; đây là ngưỡng đo lại, không phổ quát. Với 100 triệu hàng, `22,301×100000000/70119≈31.805 ms`: cần ANN/chia ứng viên và benchmark lại khi cache/I/O/concurrency đổi. Nguồn số hàng: `results/fraud-exact-wsl.log`.

**A3.** Ramp WSL đã làm nóng (`results/ramp.csv`, `pg-hnsw`, `ef_search=40`, các dòng không lỗi sau 16:26): ở 8 client đạt 1.341,3 QPS, mean 5,97 ms, p99 14,86 ms; tăng lên 16 chỉ còn 1.285,6 QPS nhưng p99 tăng 34,36 ms. Đầu gối ở khoảng 8 client; 16 đã sau đầu gối và vượt SLO. Little: `1341,3×5,97/1000=8,01≈8`; tại 16 là `1285,6×12,46/1000=16,02≈16`. Dùng **mean**, không dùng p99, trong `L=X×R`. Với 20% dự phòng công suất: `ceil(2000/(0,8×1341,3))=2` replica hoạt động; đề xuất thêm một replica dự phòng để vẫn còn hai khi hỏng một. Đây là ước lượng từ closed loop, giả định cân bằng tải và scale ngang tốt; cần thử tải mở trước khi cam kết 2.000 TPS. Không dùng các dòng `errors>0` để suy knee hoặc công suất.

## Phần B: index và đánh đổi

**B1.** Với từng engine/build trong bảng, “rẻ nhất” là **giá trị núm search nhỏ nhất** ghi nhận không lỗi, recall ≥0,90 tại **8 client**, không phải khẳng định QPS cao nhất (`results/sweep.csv`; chọn lượt sau cùng nếu lặp):

| engine | `--opt` | build_s | size MiB | RAM MiB | search | recall | QPS | p99 ms |
|---|---|---:|---:|---:|---|---:|---:|---:|
| pg-hnsw | rỗng | 197,2 | 371,1 | 873,2 | ef_search=20 | 0,9042 | 1.507,9 | 14,70 |
| pg-vchordrq | rỗng | 63,2 | 394,3 | 880,6 | probes=10 | 0,9078 | 525,9 | 73,04 |
| pg-halfvec | rỗng | 124,3 | 185,6 | 881,0 | ef_search=30 | 0,9368 | 801,6 | 47,10 |
| qd-int8 | m=16,ef_construct=200 | 59,5 | 756,0 | 546,7 | ef=28 | 0,9152 | 1.219,6 | 20,29 |

Timestamp: 16:23:55/16:46:19/16:44:19/19:19:26. Halfvec ef20 đủ recall ở 16 client, nhưng các lượt 8 client có lỗi. Qdrant mặc định rescore=1/oversampling=2. Size là index Postgres/cả collection Qdrant; RAM là snapshot chịu ảnh hưởng cache. Build Qdrant chỉ chờ optimizer sau upload (load_s=36 s), không tương đương DDL Postgres.

VectorChord build nhanh `197,2/63,2=3,12×`, nhưng probes10 trượt p99; thêm probes tăng recall và CPU. RaBitQ không bảo đảm toàn index nhỏ hơn HNSW. Halfvec giảm index `1−185,6/371,1≈50%`; bảng+index 751,9→566,4 MiB (24,7%) vì bảng vẫn float32. Cache có thể tốt hơn nhưng cast/traversal vẫn tốn; RAM đo không giảm. `build` thay index cũ cùng họ.

**B2.** Ba sweep lặp cùng đồ thị `pg-hnsw`, `ef_search=40`, 8 client (`results/sweep.csv`, 16:26:07/28/48): QPS **890,6 / 1.103,4 / 1.245,1**, recall đều **0,9551**, p99 **31,66 / 20,84 / 17,18 ms**. Khoảng QPS 354,5 bằng 32,8% trung bình 1.079,7, hoặc 39,8% lượt thấp nhất. Trên máy này, chênh dưới khoảng 40% chưa đủ thuyết phục nếu chỉ nhìn một lượt; cần lặp xen kẽ hai cấu hình và so phân bố, không xem n=3 là khoảng tin cậy thống kê mạnh. Cùng cấu hình có lần trượt p99, nên phải chọn bằng cả dự phòng SLO và churn.

**B3.** PaySim (`results/fraud.csv`): mỗi cột HNSW là trung vị **3 lần build độc lập**; exact lấy native 16:12:10; IVFFlat một lượt, lists=265. Scaler chỉ fit bộ nhớ trước time split; recall ở đây tính theo khoảng cách, chấp nhận hàng xóm đồng khoảng cách.

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| exact | none | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 24,154 |
| HNSW | m16/ec64, ef5 | 0,4840 | 0,5006 | 0,8867 | 0,9675 | 3,995 |
| HNSW | m16/ec64, ef10 | 0,9604 | 1,0000 | 0,8858 | 0,9785 | 3,897 |
| HNSW | m16/ec64, ef40 | 0,9681 | 1,0000 | 0,8864 | 0,9791 | 3,795 |
| HNSW | m16/ec64, ef100 | 0,9717 | 1,0000 | 0,8891 | 0,9796 | 3,946 |
| HNSW | m4/ec16, ef5 | 0,4404 | 0,5005 | 0,8595 | 0,9589 | 3,804 |
| HNSW | m4/ec16, ef40 | 0,8458 | 1,0000 | 0,8862 | 0,9780 | 3,724 |
| IVFFlat | probes1 | 0,8741 | 0,9995 | 0,8875 | 0,9780 | 5,899 |
| IVFFlat | probes8 | 0,9999 | 1,0000 | 0,8915 | 0,9796 | 7,847 |

- **B3a:** ef_search=5 < k=10 giới hạn tập ứng viên, trả khoảng nửa k mà không ném exception. IVFFlat probes1 cũng hơi thiếu. Giám sát `returned_count/k`, tỷ lệ thiếu/rỗng theo chi nhánh và recall canary; kiểm thêm số hàng hợp lệ để phân biệt thiếu dữ liệu với thiếu ứng viên.
- **B3b:** so m16/ef40, m16/ef5 mất **48,41 điểm % recall**, catch tăng 0,03 điểm %; m4/ef40 mất **12,23 điểm % recall**, catch giảm 0,02 điểm %. Hàng xóm cùng nhãn khiến mất ID chưa chắc đổi điểm kNN; đồ thị thưa có thể bỏ cả cụm gian lận. Catch qua ba build: m16/ef5 0,8776–0,8926, m16/ef40 0,8858–0,8897, m4/ef40 0,8787–0,8911. Chênh catch nhỏ hơn dao động; chưa chứng minh ANN tốt hơn exact hay hai cách giảm recall hại như nhau. Cần SLO cả recall/catch@FPR, AUC và drift.
- **B3c:** HNSW m16/ef40 có p99 trung vị 3,795 ms so với exact native 24,154 ms, tạo dự phòng khoảng 6,36× ở một client nhưng catch thấp hơn nhẹ. Exact vẫn là mốc kiểm chất lượng. Ước lượng 100 triệu ở A2 buộc giảm ứng viên/chia tập; không ngoại suy QPS, RAM hay recall ANN lên quy mô đó mà thiếu benchmark.
- **B3d:** `results/bank-prepare.log` ghi tỷ lệ gian lận tuần 0→4: 0,225%; 0,149%; 0,335%; 1,881%; 2,815% — không tăng đều từng tuần. Memory cũ có thể thiếu mẫu/nhãn của chế độ mới; mức giảm catch theo tuần chưa được lab đo trực tiếp. Độ tươi ≤2 s sau khi có ca xác nhận là điều kiện cần, còn phải theo dõi label delay, phân bố feature và hiệu chỉnh ngưỡng FPR theo thời gian.

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 1 (9,78%) | post-filter | 0,390 | 0,3660 | 21,955 | 0 | H |
| 1 | iterative-strict | 1 | 0,9150 | 18,784 | 0 | H |
| 1 | iterative-relaxed | 1 | 0,9250 | 12,645 | 0 | H |
| 1 | exact-btree | 1 | 1 | 57,788 | 0 | B |
| 1 | rls | 0,390 | 0,3660 | 41,772 | 0 | H |
| 1 | rls-iterative | 1 | 0,9150 | 39,041 | 0 | H |
| 1 | qdrant | 1 | 0,9997 | 38,028 | 0 | QH |
| 18 (1,04%) | post-filter | 0,046 | 0,0440 | 6,604 | 0 | H |
| 18 | iterative-strict | 1 | 0,9007 | 64,531 | 0 | H |
| 18 | iterative-relaxed | 1 | 0,9537 | 21,436 | 0 | H |
| 18 | exact-btree | 1 | 1 | 10,058 | 0 | B |
| 18 | rls | 0,046 | 0,0440 | 23,782 | 0 | H |
| 18 | rls-iterative | 1 | 0,9007 | 57,816 | 0 | H |
| 18 | qdrant | 1 | 1 | 14,361 | 0 | QE |
| 95 (0,20%) | post-filter | 0,007 | 0,0067 | 9,395 | 0 | H |
| 95 | iterative-strict | 1 | 0,8873 | 118,344 | 0 | H |
| 95 | iterative-relaxed | 1 | 0,9607 | 65,988 | 0 | H |
| 95 | exact-btree | 1 | 1 | 11,823 | 0 | B |
| 95 | rls | 0,007 | 0,0067 | 19,813 | 0 | H |
| 95 | rls-iterative | 1 | 0,8873 | 68,026 | 0 | H |
| 95 | qdrant | 1 | 1 | 12,097 | 0 | QE |

H = HNSW index scan; B = btree bitmap + sort; QH = filtered HNSW; QE = payload-index exact. Nguồn `branch.csv`, 17:12–17:13; 300 truy vấn/chế độ, ef=40, k=10.

- **C1:** giả định ứng viên độc lập với branch, `fill≈min(k,ef×share)/k`: 0,3912 / 0,0416 / 0,0080 so với post-filter và RLS đo 0,390 / 0,046 / 0,007. Sai khác do tương quan dữ liệu, traversal và làm tròn share. Giao dịch viên nhánh 1% thường thấy màn hình thiếu/rỗng dù có dữ liệu; `foreign_rows=0` trên tập rỗng chỉ chứng minh không rò trong truy vấn đó, chưa chứng minh dịch vụ hữu ích.
- **C2:** ngay nhánh nhỏ nhất, post-filter và RLS vẫn chọn **H**, recall 0,0067; không giả định planner tự đổi sang exact. Chế độ exact-btree che ANN bằng `ORDER BY distance+0`, quét đủ chi nhánh nên recall=1. Với 1%/0,2%, p99 exact là 10,058/11,823 ms; với 10% là 57,788 ms. Luật định tuyến ban đầu: exact cho tập nhỏ cỡ ≤2k ứng viên, ANN iterative/partition cho tập lớn; chọn ngưỡng lại bằng tải thực. Các số exact-btree này dùng WHERE/superuser, **chưa đo kết hợp exact+RLS**.
- **C3:** ở nhánh 1%, relaxed tăng recall 0,9007→0,9537 và p99 64,531→21,436 ms. Ở 10% và 0,2%, chênh p99 dưới 2× nên cần lặp trước khi kết luận tốc độ. Relaxed đánh đổi bảo đảm thứ tự nội bộ; CTE MATERIALIZED rồi `ORDER BY d+0` bên ngoài buộc Postgres 18 sắp lại. Quên bước đó có thể hiển thị hàng xóm sai thứ tự dù tập ID vẫn hữu ích; fill=1 cũng chưa bảo đảm recall cao.
- **C4.** Kết quả `leak` (`results/leak-*.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| analyst + SET LOCAL branch | 1.864 | 0 | Đúng phạm vi A |
| analyst thiếu context | 0 | 0 | Fail-closed |
| Pool giữ SET session nhánh B | 17.605 | 17.605 | Rò context cũ |
| View owner superuser | 180.000 | 178.136 | Bỏ qua RLS |
| View security_invoker | 1.864 | 0 | Áp quyền người gọi |
| Hàm SECURITY DEFINER top-k | 10 | 8 | Rò qua quyền owner |
| Hàm SECURITY INVOKER top-k | 2 | 0 | Không rò nhưng thiếu k |
| Role BYPASSRLS | 180.000 | 178.136 | Đặc quyền ETL phải audit |

Nguồn `leak-20261207-171348.json`. Tám `pass=true` có nghĩa **đúng kỳ vọng của probe**, gồm cả bốn trường hợp cố ý rò; không có nghĩa hệ thống đã an toàn.

  **Bốn đường lách và kiểm thử CI** (đúng GUIDE §2.4):
  - **Pool:** transaction mỗi request, `SET LOCAL`/`set_config(...,true)` từ danh tính đã xác thực; reset session khi trả pool, rollback khi lỗi. CI tái sử dụng connection sau B: thiếu context phải bị chặn/0 dòng; A thấy dữ liệu A, không thấy B.
  - **View owner:** `WITH (security_invoker=true)`, thu hồi view owner không an toàn. CI dùng login A: có A/không B; kiểm metadata ngăn tái tạo view owner.
  - **DEFINER:** ưu tiên INVOKER; definer cần owner tối thiểu quyền, `search_path` cố định, EXECUTE allowlist và kiểm policy. CI gọi top-k bằng A: 0 dòng B; kiểm `pg_proc.prosecdef` theo allowlist.
  - **BYPASSRLS:** login ứng dụng không superuser/BYPASSRLS, không được SET ROLE ETL; ETL tách riêng/audit. CI kiểm cả membership gián tiếp, SET ROLE etl_job phải bị từ chối rồi thử truy vấn A. FORCE áp cho owner thường, **không chặn superuser/BYPASSRLS**. Demo superuser+SET LOCAL ROLE; production dùng login hạn chế và không cấp SQL tùy ý.
- **C5:** `_qd_plan` là suy luận, không phải trace nội bộ: `full_scan_threshold=100 KiB`/40 byte≈2.560 điểm; nhánh18/95 có 1.864/358 điểm nên exact, nhánh1 có 17.605 nên filtered HNSW. Qdrant không có RLS: gateway xác thực JWT, lấy branch từ claim tin cậy, AND filter bắt buộc và chặn truy cập thẳng DB. CI thử thiếu/sửa claim/filter, direct-access/token admin. Chi phí: thêm gateway, credential/audit và rủi ro API quên filter; payload index tăng tốc, không phân quyền.

## Phần D: cuộc đua giờ cao điểm

**Vì sao cần dượt:** `results/churn-pg-halfvec-20261207-164130.json` (`ef_search=30`, 16 client, 60 s, +50 insert/s và 4 khách xoá/s) có recall sống 0,9365, 0 lỗi, 0 ghost và 1.614,1 QPS, nhưng p99 chưa làm tròn 25,3007468 ms vượt 25. Insert chỉ đạt 1.597/3.000, khách xoá 127/240; `write_ratio=min(1597/3000,127/240)=0,5292`, insert lag p99 44,791 s và erasure lag p99 44,730 s. Cấu hình này bị loại, không tiêu lượt race. Lag chỉ tính các tác vụ đã hoàn tất; backlog còn lại phải được phản ánh bằng write ratio.

**Cấu hình nộp:** `qd-int8`, `--opt m=32,ef_construct=200`, `--set ef=24`, khớp `submission/race-config.json` và leaderboard 22:23:43. Đây là lượt tốt nhất theo số check đạt (4/6 so với 3/6 ở ef20), **chưa có lượt đạt đủ SLO, score=0**. Nguồn: `results/race-hv2A202603745-qd-int8-20261207-222343.json`; 16 client/60 s/+50 insert/s/4 khách xoá/s.

QPS **695,4**; recall sống **0,9335**, ghost **0**; insert **2.997/3.000**, xoá **239/240** khách nên `write_ratio=min(2997/3000,239/240)=0,9958333`. Insert lag p99 **0,6526980 s**, erasure lag p99 **0,6720956 s**. Check recall/fresh/writes/no-ghost đạt; **p99 72,34802008 ms >25 và 16 lỗi “client ready after…” nên trượt**. Không dùng số làm tròn để xét ngưỡng, không xem QPS này là QPS hợp lệ dưới SLO. Hai lượt race đã lưu; điểm/thứ hạng D phụ thuộc giảng viên replay trên máy chung.

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:

1. A3 đặt đầu gối ở 8 client (p99 14,86 ms), còn 16 là 34,36 ms: giữ đúng 16 client race, giảm chi phí search thay vì suy SLO từ tải nhẹ.
2. B1 int8 m16/ec200/ef28 đạt recall 0,9152 và p99 20,29 ms ở 8 client; thử m32/ef24 để mua dự phòng recall bằng đồ thị tốt hơn, chấp nhận thêm chi phí build, rồi kiểm lại bằng race.
3. B2 cùng HNSW có QPS dao động 32,8% trung bình và một lần p99 31,66 ms: không chọn chỉ vì một QPS cao; yêu cầu đủ sáu check trên số chưa làm tròn.
4. B3 m4/ef40 recall 0,8458 nhưng catch 0,8862 gần m16/ef40 (0,8864): recall≥0,90 của race không thay thế canary catch@FPR và giám sát drift khi dùng cho gian lận.
5. C nhánh 1% post-filter chỉ fill 0,046; Qdrant fill=1 nhờ đường lọc hiệu quả nhưng vẫn cần gateway bắt buộc filter: race Cohere không lọc chưa chứng minh cô lập hay p99 đa chi nhánh.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

**Đề nghị thí điểm pgvector trong Postgres sẵn có; chưa phê duyệt rollout toàn ngân hàng.** Điểm HNSW m16/ec64/ef40 trên Cohere đạt recall 0,9551; ramp nóng tại 8 client đạt 1.341,3 QPS, p99 14,86 ms (A3/B1). PaySim cùng núm có catch@1%=0,8864, p99 trung vị 3,795 ms (B3); đây là hai tập dữ liệu khác nhau. Nhánh 1% có fill RLS thường 0,046; exact-btree đạt fill=1, p99 10,058 ms, nhưng exact+RLS cần đo riêng. Dùng exact cho nhánh nhỏ, thử partition/iterative cho nhánh lớn; RLS-iterative nhánh 10% p99 39,041 ms đang vượt ngân sách.

**Cô lập:** tài khoản ứng dụng NOBYPASSRLS, FORCE RLS, context từ server đặt LOCAL trong transaction; view/hàm INVOKER, ETL tách riêng. C4 đã phát hiện pool, owner-view, definer và bypass; cần biến thành CI, quản lý membership và chống SQL injection/context giả. Nếu tách Qdrant, phải thêm gateway filter bắt buộc, backup/restore, credential, audit và đồng bộ xoá cho hệ thống thứ hai.

**Xoá:** giả định feature nối được `customer_id`, nên không coi embedding là khử nhận dạng. Thiết kế xử lý như dữ liệu giao dịch nhạy cảm theo [NĐ 356, Điều 4.1.k/4.2](https://chinhphu.vn/?classid=1&docid=216387&orggroupid=2&pageid=27160). Yêu cầu xoá theo [Luật 91, Điều 4.1.d, 14.1.a/14.2/14.3/14.5, 19](https://congbao.chinhphu.vn/van-ban/luat-so-91-2025-qh15-45578/57730.htm): tra lineage rồi xoá mọi hàng, cache và replica; tombstone phải áp lại trước khi phục vụ sau restore. Rehearsal Postgres có erasure lag 44,730 s nhưng write ratio chỉ 0,5292 (D), nên chưa chứng minh xử lý đủ yêu cầu. [NĐ 356, Điều 5.4](https://chinhphu.vn/?classid=1&docid=216387&orggroupid=2&pageid=27160) đặt mốc phản hồi 2 ngày làm việc, thực hiện 20 ngày (qua bên xử lý/thứ ba 30 ngày; gia hạn một lần ≤20 ngày có lý do). Lag tác vụ đã hoàn tất nhỏ hơn nhiều thời hạn 20 ngày, nhưng lượt này trượt mục tiêu insert 2 s và ghi đủ; lab chưa đo quy trình hành chính để xác định nút thắt xoá end-to-end. VACUUM/optimizer không chứng minh xoá an toàn khỏi đĩa; cần chính sách bản sao, bảo vệ khoá và kiểm thử chống khôi phục. Chỉ khi pháp chế xác nhận căn cứ giữ lại cụ thể mới cách ly hồ sơ/vector cần thiết vào legal-hold vault, loại khỏi serving memory, giới hạn mục đích và thời hạn; không tự áp ngoại lệ cho mọi giao dịch gian lận.

**Vận hành:** giả định backend nội bộ phục vụ 24/7 và <10 triệu khách: đề xuất cấp 3 theo [TT09, Điều 5.4.c](https://congbao.chinhphu.vn/van-ban/thong-tu-so-09-2020-tt-nhnn-32321/33063.htm); ≥10 triệu khách cần xét cấp 4 (5.5.b), hệ thống nhiều thành phần lấy cấp cao nhất (5.7); dịch vụ trực tuyến phải xét 5.1. Đề xuất xếp vector liên kết giao dịch là thông tin cá nhân/hạn chế tiếp cận (4.3/4.4), mã hoá lưu trữ và quản lý khoá (8.3). Theo Điều 22, sao lưu dữ liệu phát sinh trong 24 giờ, đưa bản sao ra nơi tách biệt ngày làm việc tiếp, thử phục hồi ít nhất hằng năm; Điều 26: log tập trung ≥3 tháng online/1 năm backup, đồng bộ giờ và không cho quản trị sửa log của mình; Điều 28: tài khoản dịch vụ có chủ trách nhiệm, quyền tối thiểu, quản trị qua trung gian và cấp quyền có thời hạn. Đây là giả định thiết kế cần chủ quản/pháp chế phê duyệt, không suy cấp độ từ số vector.

**Rollback và giới hạn:** giữ index/feature/scaler/threshold phiên bản trước sẵn, canary catch@FPR rồi chuyển router về bản cũ khi giảm chất lượng; mục tiêu chuyển ≤5 phút cần diễn tập, chưa phải số đo. Replay tombstone để không tái xuất dữ liệu đã xoá. PaySim là mô phỏng, Cohere là proxy Wikipedia, closed loop có coordinated omission, tập 100K gần RAM khác production. Chỉ mở rollout sau thử tải mở, freshness end-to-end, erasure/restore và kiểm thử phân quyền.

Tra cứu hiệu lực ngày 07/12/2026: TT09 đã hết hiệu lực **một phần** — [TT50/2024 Điều 22.6](https://congbaocdn.chinhphu.vn/CongBaoCP/VanBan/2024/10/43225/52827-1-20241279-128050-2024-tt-nhnn.pdf) bãi Điều 25 từ 01/01/2025; không dẫn điều đó. [NĐ392/2026](https://chinhphu.vn/?classid=1&docid=220055&orggroupid=2&pageid=27160), hiệu lực 15/11/2026, sửa phần hồ sơ/cấp phép/chuyển xuyên biên giới của NĐ356; các Điều 4 và 5 dẫn trên không nằm trong phần sửa đó. Không dùng NĐ13/2023 như văn bản hiện hành (đã hết hiệu lực).

## Ghi chú dùng AI

OpenAI Codex và plugin Superpowers được dùng để đọc yêu cầu, chuẩn bị môi trường, chạy CLI, phân tích CSV/JSON và soạn báo cáo. Số đo được sinh bằng `lab.py` gốc trên máy người học, đối chiếu theo tham số/timestamp, lặp đồ thị HNSW và kiểm đủ các SLO chưa làm tròn; không tự tạo số liệu hay sửa frozen/results. Người nộp cần đọc, hiểu và chịu trách nhiệm cho lập luận. PaySim: Lopez-Rojas, Elmir, Axelsson (2016), CC-BY-SA-4.0; Cohere/VectorDBBench chỉ là proxy độ khó, không phải giao dịch khách hàng.
