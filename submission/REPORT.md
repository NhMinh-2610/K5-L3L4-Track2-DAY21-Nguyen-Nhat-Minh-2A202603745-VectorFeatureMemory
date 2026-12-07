# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Nguyễn Nhật Minh · MSSV: 2A202603745 · Mã học viên (`--team`): `hv2A202603745`

Máy đo: Intel Core i5-1235U (12 CPU logic), RAM 7,63 GiB, Windows 11 chạy Docker Desktop (WSL2 Debian). Sử dụng `compose.yaml` gốc (mỗi engine được ghim 4 CPU logic riêng và giới hạn 3 GiB RAM) và đã dừng toàn bộ các container không thuộc lab trước khi đo. Các lượt đo đa client trên Cohere chạy từ môi trường WSL2 để hạn chế độ trễ khởi tạo đa tiến trình, còn các lượt 1 client trên PaySim và lọc chi nhánh chạy trực tiếp trên Windows. Toàn bộ tệp đóng băng trong `FROZEN.sha256` và kết quả do `lab.py` sinh trong `results/` đều được giữ nguyên; khi lập bảng so sánh chỉ chọn các dòng `errors = 0` và giữ lại các dòng lỗi trong CSV để đối chiếu.

Quy ước: mọi con số đều trích từ `results/` kèm đường dẫn tệp và tham số/mốc thời gian tương ứng.

## Phần A: ngân sách SLO

**A1.** Bảng phân bổ ngân sách độ trễ 100 ms cho cả luồng phê duyệt thẻ:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Mạng và gateway | 20 | Khứ hồi request/response giữa thiết bị, switch và backend |
| Xác thực, lấy trạng thái tài khoản | 10 | Kiểm quyền, trạng thái thẻ và số dư hiện tại |
| Tính feature trước giao dịch | 10 | Tổng hợp các đặc trưng hợp lệ có sẵn trước khi phê duyệt |
| Tra vector tương tự | ≤ 25 (p99) | Giới hạn chi phí cho bước tra cứu bổ sung |
| Chấm điểm gian lận | 10 | Suy luận điểm rủi ro từ nhãn các hàng xóm gần nhất |
| Rule engine và quyết định | 10 | Kết hợp hạn mức, luật nghiệp vụ và chính sách rủi ro |
| Ghi log audit tối thiểu | 5 | Lưu dấu vết phục vụ đối soát và kiểm toán |
| Dự phòng hàng đợi và jitter | 10 | Biên an toàn tránh chạm trần khi tải biến động nhẹ |
| **Tổng ngân sách thiết kế** | **100** | Phân bổ mục tiêu, không phải số đo đầu-cuối |

Bước tra vector được cấp **p99 ≤ 25 ms** vì các bước bắt buộc còn lại đã chiếm khoảng 75 ms trong tổng ngân sách 100 ms; nếu bước tra cứu vượt quá ngưỡng này, giao dịch phải bỏ qua bước kiểm tra thời gian thực hoặc đẩy sang giám sát bất đồng bộ, khiến giao dịch gian lận lọt qua trước khi bị phát hiện. SLO phải đặt trên **p99** thay vì trung bình để kiểm soát phần đuôi chậm mà giá trị trung bình che khuất. Đồng thời, cộng riêng lẻ p99 của từng thành phần không tự động bảo đảm p99 toàn luồng ≤ 100 ms vì độ trễ đuôi có thể tương quan hoặc rơi vào các request khác nhau; vẫn cần đo đầu-cuối và thiết lập timeout/fallback dưới tải mở.

**A2.** Trong `results/fraud.csv` (`index=none`), lượt đo trên Windows (`16:12:10`) cho **p50 = 13,307 ms**, **p99 = 24,154 ms**; lượt đối chứng trên WSL (`16:53:45`) cho **p50 = 13,010 ms**, **p99 = 22,301 ms**. Cả hai đều đạt `fill = 1,0`, `recall = 1,0`, `catch@1% = 0,8915` và `AUC = 0,9796`. Trên bộ nhớ PaySim gồm **70.119 giao dịch** (tới phân vị 70, `step ≤ 327`) × 10 chiều, exact search ở 1 client vừa nằm trong ngưỡng 25 ms nhưng biên dự phòng rất mỏng và chưa chứng minh chịu được tải đồng thời giờ cao điểm; vì vậy ở quy mô này ANN chưa bắt buộc về mặt 1 client nhưng cần thiết để tạo dự phòng tải. Giả định thời gian quét tuyến tính theo số dòng (giữ nguyên số chiều, tải và trạng thái cache), ngưỡng chạm 25 ms rơi vào khoảng `70.119 × 25 / 24,154 ≈ 72.575` dòng (theo lượt Windows) hoặc `≈ 78.605` dòng (theo lượt WSL). Nếu nhân lên quy mô 100 triệu giao dịch, ước tính theo lượt WSL là `22,301 × 100.000.000 / 70.119 ≈ 31.805 ms` (~31,8 giây), vượt xa ngân sách 25 ms nên bắt buộc phải dùng ANN kết hợp chia tập ứng viên và đo kiểm lại khi điều kiện cache, I/O và concurrency thay đổi.

**A3.** Theo lượt ramp đã làm nóng trên WSL (`results/ramp.csv`, `pg-hnsw`, `ef_search=40`, các dòng `errors = 0` từ `16:27:05` đến `16:28:26`): tại `conc = 8`, hệ thống đạt **1.341,3 QPS**, `mean = 5,97 ms`, `p99 = 14,86 ms` (`server_cores = 3,86/4`); khi tăng lên `conc = 16`, thông lượng giảm nhẹ còn **1.285,6 QPS** trong khi `mean` tăng gấp đôi lên **12,46 ms** và `p99` nhảy lên **34,36 ms** (> 25 ms). Do đó **đầu gối (knee)** nằm ở khoảng **8 client**, mức 16 client đã vượt sau đầu gối và vi phạm SLO. Kiểm định luật Little (`L = X × R`, tính bằng **mean**, không dùng p99): tại 8 client có `1.341,3 × 5,97 / 1000 = 8,01 ≈ 8`; tại 16 client có `1.285,6 × 12,46 / 1000 = 16,02 ≈ 16`. Với nhu cầu 2.000 TPS ở giờ cao điểm và giữ 20% dự phòng công suất so với điểm đầu gối, số replica hoạt động cần thiết là `ceil(2000 / (0,8 × 1341,3)) = 2` replica; trong vận hành thực tế nên bố trí thêm 1 replica dự phòng (tổng **3 replica**, N+1) để vẫn còn đủ 2 nút khi một nút gặp sự cố. Ước lượng này rút ra từ tải closed loop và giả định cân bằng tải đều, nên cần thử tải open loop trước khi cam kết công suất 2.000 TPS.

## Phần B: index và đánh đổi

**B1.** Bảng tổng hợp 4 cấu hình trên Cohere 100K (`results/sweep.csv`, kèm đồ thị `results/pareto.png`). Với mỗi cấu hình, điểm chọn là **giá trị núm search nhỏ nhất** có `errors = 0` và `recall ≥ 0,90` tại `conc = 8`:

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS | p99 (ms) |
|---|---|---:|---:|---:|---|---:|---:|---:|
| `pg-hnsw` | _(mặc định)_ | 197,2 | 371,1 | 873,2 | `ef_search=20` (`16:23:55`) | 0,9042 | 1.507,9 | 14,70 |
| `pg-vchordrq` | _(mặc định)_ | 63,2 | 394,3 | 880,6 | `probes=10` (`16:46:19`) | 0,9078 | 525,9 | 73,04 |
| `pg-halfvec` | _(mặc định)_ | 124,3 | 185,6 | 881,0 | `ef_search=30` (`16:44:19`) | 0,9368 | 801,6 | 47,10 |
| `qd-int8` | `m=16,ef_construct=200` | 59,5 | 756,0 | 546,7 | `ef=28` (`19:19:26`) | 0,9152 | 1.219,6 | 20,29 |

Ghi chú: với `pg-halfvec`, `ef_search=20` đạt `recall = 0,9044` ở lượt 16 client (`16:38:19`), nhưng các lượt 8 client ở mức này đều có `errors = 8` nên bảng chọn `ef_search=30` không lỗi. Với `qd-int8`, tham số nén mặc định là `rescore=1, oversampling=2.0`; cột dung lượng là kích thước index (Postgres) hoặc toàn bộ thư mục collection trên đĩa (Qdrant), còn thời gian `build` của Qdrant chỉ tính thời gian optimizer lập chỉ mục sau bước nạp (`load_s = 36,0 s`).

- **VectorChord (`pg-vchordrq`) so với HNSW (`pg-hnsw`):** VectorChord build nhanh hơn `197,2 / 63,2 = 3,12×` nhờ xây dựng cụm IVF và mã hoá RaBitQ song song thay vì chèn tuần tự vào đồ thị HNSW nhiều tầng. Đổi lại, để đạt `recall ≥ 0,90` (`probes=10`), VectorChord có QPS thấp hơn rõ rệt (`525,9` so với `1.507,9`) và `p99 = 73,04 ms` vượt ngưỡng 25 ms do phải quét nhiều cụm và chấm lại khoảng cách; tăng `probes` nâng recall nhưng tốn thêm CPU.
- **`pg-halfvec` so với `pg-hnsw`:** Chuyển vector trong index từ float32 sang float16 giúp giảm dung lượng index gần một nửa (`1 − 185,6 / 371,1 ≈ 50,0%`); tính cả bảng gốc float32 thì tổng bảng + index giảm khoảng `24,7%` (`751,9 → 566,4 MB`). Nhờ index gọn hơn, nhiều trang index nằm gọn trong bộ nhớ đệm hơn và giảm băng thông đọc khi duyệt đồ thị nên QPS có thể tăng (như ở `ef_search=10` đạt `2.364,8 QPS` so với `2.235,4 QPS` của `pg-hnsw`), tuy nhiên vẫn phải trả chi phí ép kiểu và trong snapshot đo thực tế RAM container không giảm mạnh vì phụ thuộc page cache. Lưu ý mỗi lần chạy `build` sẽ thay thế index cũ của cùng họ engine.

**B2.** Ba lượt chạy lặp trên cùng đồ thị `pg-hnsw`, `ef_search=40`, 8 client (`results/sweep.csv`, `16:26:07`, `16:26:28`, `16:26:48`) cho recall ổn định tuyệt đối ở **0,9551**, nhưng QPS dao động **890,6 / 1.103,4 / 1.245,1** và `p99` dao động **31,66 / 20,84 / 17,18 ms**. Biên độ QPS là `354,5`, tương đương **32,8%** trung bình (`1.079,7`) hoặc **39,8%** lượt thấp nhất. Vì vậy trên máy đo này, chênh lệch QPS dưới ~40% qua một lượt đo đơn lẻ chưa đủ cơ sở để kết luận cấu hình nào nhanh hơn; cần đo lặp xen kẽ nhiều lần và đánh giá cả biên an toàn p99 thay vì chỉ nhìn QPS trung bình.

**B3.** Kết quả PaySim (`results/fraud.csv`): các dòng HNSW là **trung vị của 3 lần build độc lập**; exact lấy lượt Windows `16:12:10`; IVFFlat đo 1 lượt với `lists=265`. Bộ chuẩn hoá chỉ fit trên tập nhớ trước mốc chia thời gian (`step ≤ 327`), recall tính theo khoảng cách có xét trường hợp đồng khoảng cách.

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| exact | `none` | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 24,154 |
| HNSW | `m=16, ef_construction=64; ef_search=5` | 0,4840 | 0,5006 | 0,8867 | 0,9675 | 3,995 |
| HNSW | `m=16, ef_construction=64; ef_search=10` | 0,9604 | 1,0000 | 0,8858 | 0,9785 | 3,897 |
| HNSW | `m=16, ef_construction=64; ef_search=40` | 0,9681 | 1,0000 | 0,8864 | 0,9791 | 3,795 |
| HNSW | `m=16, ef_construction=64; ef_search=100` | 0,9717 | 1,0000 | 0,8891 | 0,9796 | 3,946 |
| HNSW | `m=4, ef_construction=16; ef_search=5` | 0,4404 | 0,5005 | 0,8595 | 0,9589 | 3,804 |
| HNSW | `m=4, ef_construction=16; ef_search=40` | 0,8458 | 1,0000 | 0,8862 | 0,9780 | 3,724 |
| IVFFlat | `lists=265; probes=1` | 0,8741 | 0,9995 | 0,8875 | 0,9780 | 5,899 |
| IVFFlat | `lists=265; probes=8` | 0,9999 | 1,0000 | 0,8915 | 0,9796 | 7,847 |

- **B3a.** Các cấu hình `hnsw.ef_search=5` (`fill ≈ 0,5005–0,5006`) và `ivfflat.probes=1` (`fill = 0,9995`) trả về ít hơn `k = 10` hàng vì `ef_search = 5 < k` giới hạn cứng số ứng viên tối đa mà đồ thị trả về (tối đa 5 hàng), còn `probes = 1` chỉ quét 1 danh sách đảo đôi khi có ít hơn 10 dòng. Lỗi này **không phát sinh exception** mà im lặng làm méo tập hàng xóm. Trong production cần giám sát `returned_count / k` (`fill`), tỉ lệ truy vấn thiếu/rỗng phân theo chi nhánh, và canary recall định kỳ (kết hợp đếm số bản ghi hợp lệ của chi nhánh để phân biệt thiếu dữ liệu thật với thiếu ứng viên từ index).
- **B3b.** So với mốc `m=16, ef_search=40`, giảm xuống `m=16, ef_search=5` làm recall sụt **48,41 điểm %** (`0,9681 → 0,4840`) nhưng `catch@1%` trung vị hầu như không đổi (`0,8864 → 0,8867`); trong khi `m=4, ef_search=40` chỉ mất **12,23 điểm %** recall (`0,9681 → 0,8458`) và `catch@1%` gần tương đương (`0,8862`), còn `m=4, ef_search=5` làm `catch@1%` tụt rõ xuống `0,8595`. Nguyên nhân là điểm gian lận tính theo trọng số nghịch đảo khoảng cách (`1 / (d + 0,001)`): vài hàng xóm gần nhất trùng nhãn đã quyết định phần lớn điểm, nên mất một số hàng xóm xa hơn chưa chắc kéo tụt `catch@1%`, nhưng đồ thị quá thưa (`m=4`) dễ bỏ sót cả cụm gian lận. Qua 3 lần build độc lập, `catch@1%` dao động khá mạnh (`m=16, ef=5`: `0,8776–0,8926`; `m=16, ef=40`: `0,8858–0,8897`; `m=4, ef=40`: `0,8787–0,8911`), lớn hơn chênh lệch giữa hai cấu hình. Vì vậy không nên chỉ đặt SLO trên recall hay chỉ trên `catch@1%`, mà phải đặt **trên cả hai** (recall là chỉ số kỹ thuật phát hiện sớm suy giảm index, còn `catch@FPR` và AUC phản ánh chất lượng nghiệp vụ thực tế).
- **B3c.** Dù exact search đạt `p99 = 24,154 ms` ở 1 client, HNSW `m=16, ef_search=40` rút `p99` trung vị xuống **3,795 ms** (nhanh hơn ~6,36×), mua được biên dự phòng lớn cho tải đồng thời với mức đánh đổi rất nhỏ ở `catch@1%` (`0,8915 → 0,8864`). Exact vẫn nên giữ làm chuẩn kiểm chất lượng định kỳ. Ở quy mô 100 triệu giao dịch, exact quét toàn bảng (~31,8 s ước tính ở A2) hoàn toàn bất khả thi nên bắt buộc dùng ANN kết hợp phân vùng; tuy nhiên không thể ngoại suy trực tiếp QPS hay RAM của ANN từ 70K dòng lên 100M dòng mà phải benchmark lại ở quy mô thực.
- **B3d.** Theo thống kê PaySim (`data/paysim/paysim-stats.json`), tỉ lệ gian lận theo tuần từ tuần 0 đến tuần 4 là **0,225% → 0,149% → 0,335% → 1,881% → 2,815%** (tăng mạnh ở các tuần sau dù không đơn điệu từng tuần). Khi bộ nhớ chỉ lưu các mẫu cũ và không cập nhật kịp thủ đoạn mới, hàng xóm tìm được sẽ lệch phân phối khiến `catch@1%` giảm dần theo thời gian. Vì vậy cam kết độ tươi `insert_lag_p99 ≤ 2 s` ở Phần D là điều kiện cần để ca gian lận vừa xác nhận đi ngay vào bộ nhớ tra cứu, đồng thời phải theo dõi thêm độ trễ gắn nhãn (`label delay`), trôi phân phối feature và hiệu chỉnh lại ngưỡng FPR định kỳ.

## Phần C: lọc theo chi nhánh và RLS

Độ trung thực của bộ sinh dữ liệu tầng B (`bank-prepare`, 200.000 dòng, 100 chi nhánh phân bố Zipf) bám sát PaySim trên các chỉ tiêu hiệu chỉnh: tỉ lệ gian lận `0,00297` so với `0,00296`, tỉ lệ `TRANSFER` `0,1900` so với `0,1924`, và thống kê KS của `log(amount)` là `0,0053` (hợp lệ) và `0,0324` (gian lận).

Bảng kết quả đo lọc theo chi nhánh (`results/branch.csv`, `17:12–17:13`, 300 truy vấn/chế độ, `k = 10`, `ef_search = 40`):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 1 (9,78%) | `post-filter` | 0,390 | 0,3660 | 21,955 | 0 | HNSW index scan |
| 1 (9,78%) | `iterative-strict` | 1,000 | 0,9150 | 18,784 | 0 | HNSW index scan |
| 1 (9,78%) | `iterative-relaxed` | 1,000 | 0,9250 | 12,645 | 0 | HNSW index scan |
| 1 (9,78%) | `exact-btree` | 1,000 | 1,0000 | 57,788 | 0 | btree bitmap + sort |
| 1 (9,78%) | `rls` | 0,390 | 0,3660 | 41,772 | 0 | HNSW index scan |
| 1 (9,78%) | `rls-iterative` | 1,000 | 0,9150 | 39,041 | 0 | HNSW index scan |
| 1 (9,78%) | `qdrant` | 1,000 | 0,9997 | 38,028 | 0 | filtered HNSW (17.605 điểm) |
| 18 (1,04%) | `post-filter` | 0,046 | 0,0440 | 6,604 | 0 | HNSW index scan |
| 18 (1,04%) | `iterative-strict` | 1,000 | 0,9007 | 64,531 | 0 | HNSW index scan |
| 18 (1,04%) | `iterative-relaxed` | 1,000 | 0,9537 | 21,436 | 0 | HNSW index scan |
| 18 (1,04%) | `exact-btree` | 1,000 | 1,0000 | 10,058 | 0 | btree bitmap + sort |
| 18 (1,04%) | `rls` | 0,046 | 0,0440 | 23,782 | 0 | HNSW index scan |
| 18 (1,04%) | `rls-iterative` | 1,000 | 0,9007 | 57,816 | 0 | HNSW index scan |
| 18 (1,04%) | `qdrant` | 1,000 | 1,0000 | 14,361 | 0 | payload-index exact (1.864 điểm) |
| 95 (0,20%) | `post-filter` | 0,007 | 0,0067 | 9,395 | 0 | HNSW index scan |
| 95 (0,20%) | `iterative-strict` | 1,000 | 0,8873 | 118,344 | 0 | HNSW index scan |
| 95 (0,20%) | `iterative-relaxed` | 1,000 | 0,9607 | 65,988 | 0 | HNSW index scan |
| 95 (0,20%) | `exact-btree` | 1,000 | 1,0000 | 11,823 | 0 | btree bitmap + sort |
| 95 (0,20%) | `rls` | 0,007 | 0,0067 | 19,813 | 0 | HNSW index scan |
| 95 (0,20%) | `rls-iterative` | 1,000 | 0,8873 | 68,026 | 0 | HNSW index scan |
| 95 (0,20%) | `qdrant` | 1,000 | 1,0000 | 12,097 | 0 | payload-index exact (358 điểm) |

- **C1.** Với giả định ứng viên độc lập với `branch_id`, fill kỳ vọng tính bằng `min(k, ef_search × share) / k`: ở 3 chi nhánh 9,78%, 1,04% và 0,20%, giá trị kỳ vọng là **0,3912 / 0,0416 / 0,0080**, khớp rất sát với số đo của cả `post-filter` và `rls` là **0,390 / 0,046 / 0,007** (chênh lệch nhỏ do tương quan cụm dữ liệu và làm tròn `share`). Tại chi nhánh 1%, trung bình chỉ còn ~0,46 dòng trả về trên mỗi truy vấn, nên giao dịch viên thường thấy màn hình trống hoặc thiếu hàng xóm dù chi nhánh có 1.864 giao dịch. Một kiểm thử chỉ kiểm `foreign_rows = 0` vẫn báo đạt ngay cả khi truy vấn trả về 0 dòng — tức là chỉ chứng minh không rò dữ liệu chứ không chứng minh hệ thống còn hoạt động đúng nghiệp vụ.
- **C2.** Ngay cả ở chi nhánh nhỏ nhất (0,20%), planner của `post-filter` và `rls` vẫn chọn **HNSW index scan** (chỉ đạt `recall = 0,0067`), không tự chuyển sang quét btree. Chế độ `exact-btree` dùng mẹo `ORDER BY (emb <-> q) + 0` để ẩn index ANN, buộc planner chọn **btree bitmap + sort** quét toàn bộ các dòng của chi nhánh đó nên luôn đạt `fill = 1,0` và `recall = 1,0`. Ở chi nhánh 1% và 0,2%, `exact-btree` rất nhanh (`p99 = 10,058 ms` và `11,823 ms`), nhưng ở chi nhánh lớn 10% (17.605 dòng), `p99` tăng vọt lên **57,788 ms** (vượt 25 ms). Luật chọn đường hợp lý: dùng **exact qua btree** cho các chi nhánh nhỏ (ước lượng ≤ ~2.000–2.500 dòng) và dùng **ANN iterative scan hoặc phân vùng theo chi nhánh** cho chi nhánh lớn, hiệu chỉnh lại ngưỡng trên tải thực. Lưu ý trong lab `exact-btree` chạy với `WHERE` dưới superuser nên vẫn cần đo riêng khi kết hợp với RLS.
- **C3.** So với `iterative-strict`, `iterative-relaxed` nới lỏng ràng buộc thứ tự khoảng cách nội bộ khi mở rộng tập quét nên ít tốn công duy trì thứ tự nghiêm ngặt hơn: ở chi nhánh 1%, `p99` giảm từ **64,531 ms xuống 21,436 ms** đồng thời `recall` tăng từ **0,9007 lên 0,9537** (ở chi nhánh 10% và 0,2%, chênh p99 dưới 2× nên cần lặp thêm trước khi kết luận dứt khoát về tốc độ). Vì `relaxed_order` có thể trả các hàng hơi lệch thứ tự khoảng cách, truy vấn bắt buộc phải bọc trong CTE `MATERIALIZED` rồi sắp xếp lại ở ngoài bằng `ORDER BY d + 0` (để planner Postgres 18 không bỏ qua bước sort ngoài); nếu quên bước này, top-k trả về có thể sai thứ tự gần-xa dù đủ `k` dòng.
- **C4.** Kết quả 8 phép thử rò rỉ (`results/leak-20261207-171348.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| `analyst + SET LOCAL branch` | 1.864 | 0 | Đường an toàn: thấy đúng dữ liệu chi nhánh 18 |
| `analyst`, quên đặt branch | 0 | 0 | Fail-closed: thiếu ngữ cảnh thì trả 0 dòng |
| Pool: request trước `SET` (session), request sau quên | 17.605 | 17.605 | Rò chéo chi nhánh do ngữ cảnh phiên cũ bám trên connection |
| View của superuser (`security_invoker=false`) | 180.000 | 178.136 | View chạy bằng quyền owner superuser nên bỏ qua RLS |
| View `security_invoker=true` | 1.864 | 0 | Cách sửa: view chạy theo quyền người gọi và giữ RLS |
| Hàm `SECURITY DEFINER` (top-k) | 10 | 8 | Hàm chạy bằng quyền owner nên trả top-k toàn ngân hàng |
| Hàm `SECURITY INVOKER` (top-k) | 2 | 0 | Cách sửa: không rò chéo (thiếu k do post-filter, không phải lỗi RLS) |
| Role `BYPASSRLS` (`etl_job`) | 180.000 | 178.136 | Đặc quyền cho ETL, phải tách biệt và đưa vào danh sách audit |

Lưu ý cả 8 phép thử đều có `pass = true` nghĩa là hành vi thực tế khớp kỳ vọng của kịch bản kiểm thử (gồm 4 kịch bản cố ý tái hiện lỗ hổng), không có nghĩa hệ thống đã an toàn sẵn. Cách sửa và kiểm thử CI cho 4 đường lách:
  - **Connection pool:** Mỗi request chạy trong một transaction riêng, gán role và `app.branch_id` từ token đã xác thực bằng `SET LOCAL` / `set_config(..., true)`, và reset trạng thái khi trả connection về pool hoặc khi rollback. *Kiểm thử CI:* trên cùng một connection tái sử dụng, chạy request của chi nhánh B rồi chạy tiếp request không đặt context (phải trả 0 dòng hoặc bị chặn), sau đó chạy request của chi nhánh A (phải có dòng A và `foreign_rows = 0`).
  - **View thường:** Tạo view với `WITH (security_invoker = true)` và thu hồi quyền trên các view chạy theo quyền owner. *Kiểm thử CI:* đăng nhập bằng role ứng dụng của chi nhánh A, truy vấn mọi view được cấp quyền và xác nhận có dữ liệu A, `foreign_rows = 0`, đồng thời kiểm tra metadata `pg_class.reloptions` để chặn view không bật `security_invoker=true`.
  - **Hàm `SECURITY DEFINER`:** Mặc định dùng `SECURITY INVOKER`; nếu bắt buộc dùng `DEFINER` thì chạy dưới owner tối thiểu quyền, khoá `search_path` và cấp `EXECUTE` theo allowlist. *Kiểm thử CI:* gọi các hàm top-k dưới role A xác nhận `foreign_rows = 0`, kèm truy vấn `pg_proc.prosecdef` đối chiếu allowlist.
  - **Role `BYPASSRLS`:** Tài khoản ứng dụng không được có quyền superuser/`BYPASSRLS` và không được phép `SET ROLE` sang `etl_job`; tài khoản ETL tách riêng và audit đầy đủ. Lưu ý `FORCE ROW LEVEL SECURITY` chỉ áp cho owner thường, không chặn superuser hay `BYPASSRLS`. *Kiểm thử CI:* kiểm tra `pg_roles` (kể cả quyền kế thừa gián tiếp qua `pg_auth_members`), thử `SET ROLE etl_job` từ tài khoản ứng dụng phải bị từ chối.

- **C5.** Theo cột `plan` trong `results/branch.csv` và cấu hình `QD_FULL_SCAN_KB = 100` trong `vlab/txstore.py`, ngưỡng `full_scan_threshold` tương ứng khoảng `100 × 1024 / (10 × 4) = 2.560` vector 10 chiều. Ở chi nhánh 18 (1.864 điểm) và chi nhánh 95 (358 điểm), số điểm khớp nhỏ hơn ngưỡng nên Qdrant tự chọn **payload-index scan (exact)** đạt `recall = 1,0` và `p99 = 14,361 / 12,097 ms`; còn ở chi nhánh 1 (17.605 điểm ≥ 2.560), Qdrant đi qua **filtered HNSW** đạt `recall = 0,9997`, `p99 = 38,028 ms`. Cơ chế tự chuyển nhánh theo ngưỡng kích thước này trùng khớp trực tiếp với luật định tuyến đề xuất ở C2. Tuy nhiên Qdrant không có RLS ở tầng DB, nên bắt buộc phải đặt một **API gateway** xác thực JWT, trích `branch_id` từ claim đáng tin cậy, tự động ghép điều kiện `must: branch_id` vào mọi truy vấn và chặn mọi truy cập trực tiếp tới cổng Qdrant (kèm CI kiểm thử thiếu/giả mạo claim). Cái giá phải trả là thêm một thành phần gateway cần vận hành, quản lý khoá/audit riêng và rủi ro rò dữ liệu nếu một endpoint mới quên gắn filter (payload index chỉ tăng tốc lọc, không thay thế phân quyền).

## Phần D: cuộc đua giờ cao điểm

**Vì sao cần dượt bằng `churn`:** Lượt tập dượt `results/churn-pg-halfvec-20261207-164130.json` (`ef_search=30`, 16 client, 60 s, +50 insert/s, 4 khách xoá/s) đạt recall sống `0,9365`, `0 lỗi`, `0 ghost` và `1.614,1 QPS`, nhưng `p99` chưa làm tròn là `25,3007468 ms` (> 25 ms). Quan trọng hơn, Postgres chỉ ghi kịp `1.597/3.000` bản ghi và xoá `127/240` khách hàng (`write_ratio = min(1597/3000, 127/240) = 0,5292`), kéo theo `insert_lag_p99_s = 44,791 s` và `erasure_lag_p99_s = 44,730 s` (vượt xa ngưỡng 2 s). Nhờ tập dượt, cấu hình này bị loại ngay mà không tiêu tốn lượt `race` chính thức.

**Lượt đua tốt nhất và cấu hình nộp:** `qd-int8`, `--opt m=32,ef_construct=200`, `--set ef=24`, khớp [race-config.json](race-config.json), dòng `22:23:43` trong `results/leaderboard.csv` và tệp `results/race-hv2A202603745-qd-int8-20261207-222343.json` (tổng cộng đã dùng 2/3 lượt `race`).

- `insert_lag_p99_s`: **0,653 s** (giá trị chưa làm tròn `0,6526980 s`, đạt `≤ 2,0 s`) · `erasure_lag_p99_s`: **0,672 s** (`0,6720956 s`) · `write_ratio`: **0,996** (`min(2997/3000, 239/240) = 0,9958333`, đạt `≥ 0,95`).
- Kết quả trên máy cá nhân đạt 4/6 điều kiện SLO (`recall = 0,9335`, `ghost = 0`, `fresh = True`, `writes_kept_up = True`, `QPS = 695,4`), nhưng trượt 2 điều kiện `p99 = 72,35 ms` (> 25 ms) và `errors = 16` (worker khởi tạo sau cửa sổ `warm = 3 s` trên máy laptop có Qdrant ghim vào 4 nhân E-core), nên `slo_met = False` và `score = 0` tại chỗ. Điểm SLO và thứ hạng Phần D sẽ được xác định từ lượt giảng viên chạy lại cấu hình trong `race-config.json` trên máy chấm chung.

Năm câu giải thích lựa chọn cấu hình, dẫn số đo từ Phần A–C:
1. Từ Phần A3 (`results/ramp.csv`), `pg-hnsw` đạt đầu gối ở 8 client (`p99 = 14,86 ms`) và đã quá tải ở 16 client (`p99 = 34,36 ms`), nên không thể suy SLO của cuộc đua 16 client từ tải nhẹ mà phải hạ chi phí truy vấn và kiểm chứng trực tiếp ở đúng 16 client.
2. Từ Phần B1 (`results/sweep.csv`), `qd-int8` (`m=16,ef_construct=200`, `ef=28`) đạt `recall = 0,9152` và `p99 = 20,29 ms` ở 8 client, đồng thời xử lý ghi/xoá song song vượt trội Postgres (`insert_lag_p99 = 0,653 s` so với `44,791 s` của `pg-halfvec`); tăng chất lượng đồ thị lúc build lên `m=32,ef_construct=200` giúp giữ biên an toàn `recall = 0,9335` ngay tại `ef=24`.
3. Từ Phần B2 (`results/sweep.csv`), QPS trên cùng một cấu hình dao động tới `32,8%` trung bình và có lượt vọt lên `p99 = 31,66 ms`, nên cấu hình nộp ưu tiên biên dự phòng recall (`0,9335` thay vì sát `0,901`) để giảm rủi ro trượt ngẫu nhiên khi giảng viên chạy lại.
4. Từ Phần B3 (`results/fraud.csv`), `m=4, ef_search=40` giảm recall xuống `0,8458` nhưng `catch@1%` (`0,8862`) gần ngang `m=16, ef_search=40` (`0,8864`), cho thấy ngưỡng `recall ≥ 0,90` của cuộc đua chỉ là điều kiện kỹ thuật và không thay thế giám sát `catch@FPR` trên dữ liệu giao dịch thật.
5. Từ Phần C (`results/branch.csv`), lọc sau index của Postgres làm `fill` ở chi nhánh 1% tụt còn `0,046` trong khi Qdrant giữ `fill = 1,0` nhờ payload index; tuy nhiên cuộc đua trên Cohere không có lọc chi nhánh nên vẫn cần kiểm chứng riêng p99 và cô lập dữ liệu khi đưa vào đa chi nhánh.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

**Khuyến nghị:** Thí điểm giai đoạn đầu bằng **pgvector trên PostgreSQL sẵn có** cho nhóm giao dịch nội bộ, chưa phê duyệt triển khai toàn ngân hàng; chỉ xem xét tách Qdrant khi khối lượng ghi/xoá đồng thời vượt năng lực Postgres và đã sẵn sàng hạ tầng vận hành/an toàn cho hệ thống thứ hai.

1. **Số đo đại diện:** Trên Cohere (proxy độ khó), `pg-hnsw` (`m=16, ef_construction=64`, `ef_search=40`) đạt `recall = 0,9551`; ở 8 client đạt `1.341,3 QPS` và `p99 = 14,86 ms` (Phần A3/B1). Trên PaySim, cùng tham số cho `catch@1% = 0,8864` và `p99` trung vị `3,795 ms` (Phần B3; hai bộ dữ liệu khác nhau). Ở chi nhánh 1%, RLS kết hợp HNSW mặc định chỉ đạt `fill = 0,046`, còn `exact-btree` đạt `fill = 1,0`, `p99 = 10,058 ms` (cần đo bổ sung `exact + RLS`); với chi nhánh lớn 10%, `rls-iterative` hiện có `p99 = 39,041 ms` vượt ngân sách 25 ms nên cần tối ưu phân vùng theo chi nhánh trước khi mở rộng.
2. **Cô lập chi nhánh:** Áp dụng RLS fail-closed kèm `FORCE ROW LEVEL SECURITY`, tài khoản ứng dụng `NOBYPASSRLS`, gán `app.branch_id` dạng `SET LOCAL` trong mỗi transaction từ danh tính đã xác thực, chuẩn hoá mọi view/hàm sang `SECURITY INVOKER` và tách riêng tài khoản ETL có audit. Bốn đường rò đã được kiểm thử ở Phần C4 (nhiễm ngữ cảnh connection pool, view của owner, hàm `SECURITY DEFINER`, lạm dụng `BYPASSRLS`). Rủi ro còn lại cần kiểm soát bằng CI và review mã là lỗi phân quyền gián tiếp qua membership, cấp SQL tuỳ ý hoặc sai cấu hình pool. Nếu tách Qdrant, phải xây thêm gateway bắt buộc chèn filter `branch_id`, quản lý xác thực và đồng bộ vòng đời dữ liệu cho một hệ thống độc lập.
3. **Dữ liệu nhạy cảm và quyền xoá:** Do mỗi vector gắn với `customer_id` thông qua bảng lineage để tra cứu và xoá, không mặc định coi embedding là dữ liệu đã khử nhận dạng (Luật 91/2025/QH15, Điều 2 khoản 1 và Điều 12 khoản 1). Dữ liệu lịch sử giao dịch và thông tin tài chính của khách hàng tại tổ chức tín dụng thuộc nhóm **dữ liệu cá nhân nhạy cảm** theo Nghị định 356/2025/NĐ-CP (Điều 4 khoản 1 điểm k và khoản 2); lưu ý Nghị định 13/2023/NĐ-CP đã hết hiệu lực từ 01/01/2026. Khi khách hàng yêu cầu xoá (Luật 91, Điều 4 khoản 1 điểm d và Điều 14 khoản 1), hệ thống tra bảng lineage theo `customer_id` để xoá toàn bộ vector, bản ghi liên kết và ghi nhận tombstone áp lại sau mọi thao tác restore. Thời hạn pháp lý theo NĐ 356 Điều 5 khoản 4 là phản hồi trong 02 ngày làm việc và thực hiện trong 20 ngày (30 ngày nếu qua bên thứ ba; gia hạn tối đa 1 lần không quá 20 ngày). Về kỹ thuật, `erasure_lag_p99_s` đo được là `0,672 s` (Qdrant) hoặc `44,730 s` (Postgres nhưng mới đạt `write_ratio = 0,529`), đều nhỏ hơn rất nhiều so với mốc 20 ngày — nút thắt chính nằm ở năng lực nuốt tải ghi của Postgres và quy trình xác minh/phê duyệt hành chính end-to-end. Ngoài ra, `VACUUM` hay segment optimizer chỉ thu hồi không gian logic chứ chưa tự chứng minh xoá an toàn chống khôi phục trái phép theo Luật 91 Điều 14 khoản 3, nên cần kết hợp mã hoá đĩa, quản lý vòng đời khoá và chính sách xoá bản sao lưu. Trong các trường hợp ngoại lệ không cần đồng ý hoặc nghĩa vụ lưu trữ theo luật chuyên ngành (Luật 91 Điều 14 khoản 2, Điều 14 khoản 5 và Điều 19 khoản 1 điểm b), cần thông báo lý do chính đáng cho chủ thể và chỉ giữ bản ghi gốc tại kho lưu trữ pháp lý cách ly (legal-hold), loại bỏ vector khỏi bộ nhớ phục vụ tra cứu thời gian thực.
4. **Vận hành theo Thông tư 09/2020/TT-NHNN** _(cần pháp chế xác minh lại các văn bản sửa đổi sau năm 2020 trước khi phê duyệt chính thức)_: Vì luồng phê duyệt thẻ phục vụ khách hàng 24/7 không chấp nhận ngừng ngoài kế hoạch, đề xuất xếp hệ thống từ **cấp độ 3** trở lên (Điều 5 khoản 4 điểm c; xét cấp độ 4 nếu quản lý ≥ 10 triệu khách hàng theo khoản 5 điểm b, và lấy cấp độ cao nhất của các thành phần theo khoản 7). Vector gắn với giao dịch khách hàng thuộc nhóm thông tin cá nhân/hạn chế tiếp cận (Điều 4 khoản 3–4), cần áp dụng mã hoá khi lưu trữ và truyền tải (Điều 8 khoản 3) cùng kiểm soát chống thất thoát dữ liệu (Điều 8 khoản 4). Các yêu cầu vận hành bắt buộc gồm: tách môi trường production khỏi phát triển/kiểm thử (Điều 20); sao lưu tự động trong 24 giờ, đưa bản sao ra nơi tách biệt chậm nhất ngày làm việc kế tiếp và diễn tập khôi phục ít nhất hằng năm (Điều 22); ghi log tập trung tối thiểu 3 tháng trực tuyến, 1 năm sao lưu, đồng bộ thời gian và không cho quản trị viên sửa/xoá log của chính mình (Điều 26); tài khoản dịch vụ gán trách nhiệm cá nhân, phân quyền tối thiểu, truy cập quản trị qua máy trung gian có giới hạn thời gian (Điều 28, Điều 30). Nếu triển khai thêm Qdrant tách riêng, ngân hàng phải nhân đôi toàn bộ các hạng mục thiết kế an toàn, kiểm thử, sao lưu, dự phòng thảm hoạ 4 giờ (Điều 49–52), log tập trung và quản trị tài khoản cho hệ thống thứ hai.
5. **Rollback:** Duy trì song song phiên bản index, scaler và ngưỡng điểm trước đó; triển khai theo cơ chế canary theo dõi `catch@FPR`, `fill` và `p99`. Khi chỉ số suy giảm, chuyển định tuyến truy vấn về phiên bản cũ (hoặc tắt bước tra vector về luồng rule/model gốc) theo kế hoạch thay đổi có phương án khôi phục (TT 09, Điều 41), mục tiêu thời gian chuyển đổi dưới 5 phút (cần diễn tập thực tế) và bắt buộc chạy lại danh sách tombstone để không làm sống lại dữ liệu khách đã xoá.
6. **Giới hạn của bằng chứng:** PaySim là dữ liệu mô phỏng mobile money; Cohere 100K là vector văn bản Wikipedia chỉ dùng làm proxy độ khó; bài đo dùng mô hình closed loop nên đánh giá thấp độ trễ đuôi so với lưu lượng open loop thực tế (coordinated omission); và tập 100K vector nằm gần trọn trong RAM, khác xa điều kiện I/O, phân mảnh và chi phí bộ nhớ của hàng chục đến hàng trăm triệu giao dịch trong production.

## Ghi chú dùng AI

- **Phần tự thực hiện:** Trực tiếp chuẩn bị môi trường dữ liệu, chạy và theo dõi các phép đo trên máy cá nhân, đối chiếu các bảng kết quả thực nghiệm trong `results/` và chốt cấu hình nộp `submission/race-config.json` cùng phương án kiến trúc Phần E.
- **Công cụ AI hỗ trợ:** Có sử dụng OpenAI Codex và Gemini (Antigravity) để đọc hiểu yêu cầu đề bài, hỗ trợ gỡ lỗi môi trường Docker/WSL2, tra cứu khái niệm kỹ thuật (HNSW, IVF+RaBitQ, iterative scan, RLS) và góp ý cấu trúc diễn đạt báo cáo.
- **Cách kiểm chứng lại:** Toàn bộ con số, phép tính (Little's law, `fill` kỳ vọng, `write_ratio`, tỉ lệ biến động B2) và tên tệp trong báo cáo đều đã được đối chiếu trực tiếp với từng dòng trong `results/*.csv`, `results/*.json`, kiểm tra lại điều khoản pháp lý với `docs/LEGAL_NOTES.md`, và chạy `python -m labkit` xác nhận đạt đầy đủ điều kiện hình thức trước khi nộp.
