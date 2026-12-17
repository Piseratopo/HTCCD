# TODO – Các phần còn thiếu so với bài mẫu

So sánh [main.tex](main.tex) với `Bài mẫu.pdf` (mục lục, danh sách bảng). Đề 6: U = 35 kV, S_N = 250 MVA, L = 11 km, Tmax = 5000 h.

## Phần mở đầu / chung
- [ ] Danh sách bảng (`\listoftables`) và danh sách hình – kiểm tra đã xuất hiện trong PDF
- [ ] Chương 1: mục "Các phân xưởng có trong nhà máy" và "Các thiết bị trong PXSCCK" (liệt kê đầy đủ, nay mới có bảng ở phần Yêu cầu)
- [ ] Kết luận: viết nội dung thật (hiện chỉ có "...")
- [ ] Đánh số/tên bảng, hình đồng nhất; thêm `\label` + `\ref` cho mọi bảng

## Chương 1 – Phụ tải tính toán
- [x] 1.5 Phụ tải các phân xưởng còn lại: tính P_tt, Q_tt, S_tt (K_nc, cosφ) cho PX 1–4, 6–9 + chiếu sáng theo diện tích → bảng tổng hợp (bài mẫu: Bảng 3)
- [x] Tổng phụ tải toàn nhà máy (ΣP, ΣQ, S_nm, cosφ_nm), có hệ số đồng thời K_đt
- [x] 1.6 Tâm phụ tải: bảng tọa độ x_i, y_i đo từ mặt bằng, tính X_0, Y_0
- [x] Bán kính biểu đồ phụ tải R_i, góc chiếu sáng α_cs (bài mẫu: Bảng 4 "Kết quả xác định R_i") + vẽ biểu đồ phụ tải trên mặt bằng
- [x] Phụ tải tính toán PXSCCK: kiểm tra lại số liệu tổng hợp (bảng 35 bài mẫu: bảng tổng hợp thiết bị PXSCCK)

## Chương 2 – Mạng cao áp
- [x] Chọn cấp điện áp nguồn (U_kt theo công thức Still, kiểm nghiệm 35 kV)
- [x] 2.1 Chọn số lượng, vị trí, dung lượng TBAPX: 6 TBAPX (B1–B6), bảng khoảng cách đi cáp, bảng chọn MBA thực Đông Anh (PL6 / Bảng 1-20, 1-21), kiểm tra quá tải sự cố $k_{qt} \le 1,4$ cho hộ loại I
- [x] 2.2 Các phương án (2 phương án: PA1 dùng TBATG 35/10,5 kV vs PA2 dùng TPPTT 35 kV dẫn sâu): sơ đồ mặt bằng đi dây TikZ
- [x] Chọn tiết diện dây trung áp, hạ áp cho 2 phương án
- [x] Chọn máy cắt cao áp sơ bộ cho 2 phương án (ABB 3AF 154-4 & Schneider 36GI-E16)
- [x] 2.2.3 So sánh kinh tế – kỹ thuật: tổn thất điện năng trên dây và trong các TBA, vốn đầu tư V, tổng kết chi phí quy đổi Z → chọn Phương án 2 (TPPTT 35 kV dẫn sâu)
- [ ] Chi tiết phương án chọn: chọn dây từ nguồn về TBATG/TPPTT, sơ đồ trạm trung tâm và các TBAPX
- [ ] Chọn máy cắt, BI (Bảng 26), BU (Bảng 27), chống sét van (Bảng 28), cầu chì (Bảng 29), cầu dao (Bảng 30), aptomat (Bảng 31), thanh góp, sứ
- [ ] Thông số đường dây và cáp (Bảng 24–25)
- [ ] Tính ngắn mạch (Bảng 25 bài mẫu): sơ đồ thay thế, các điểm N, I_N, i_xk, kiểm tra ổn định nhiệt/động cho thiết bị đã chọn
- [ ] 2.4 Bù công suất phản kháng: tính Q_bù, chọn tụ, vị trí đặt (bài mẫu cũng có phần kiểm tra thiết bị sau bù)
- [ ] Chọn dây dẫn 35 kV (mục 2.3.1) và cáp cao áp (2.3.2): hiện chỉ có đề bài, chưa tính

## Chương 3 – Mạng hạ áp PXSCCK (gần như trống)
- [ ] 3.1 Sơ đồ nối dây hạ áp + hình sơ đồ nguyên lý
- [ ] Chọn aptomat tổng, aptomat nhánh cho TPP, TĐL1–n (Bảng 32 bài mẫu: chọn aptomat PXSCCK)
- [ ] Chọn cáp từ TBA tới TPP, TPP → TĐL, TĐL → từng thiết bị (Bảng 33), kiểm tra ΔU ≤ 5%
- [ ] Chọn thanh góp cho TPP và TĐL (Bảng 34)
- [ ] Tính ngắn mạch lưới hạ áp (I_N^(3), I_N^(1)), kiểm tra aptomat/cáp
- [ ] Chọn thiết bị trong từng tủ động lực (cầu chì, khởi động từ, rơ le nhiệt) + dây dẫn tới thiết bị
- [ ] Bảng tổng hợp thiết bị PXSCCK (Bảng 35)
- [ ] Nối đất an toàn (hiện mục trống) và chiếu sáng (kiểm tra aptomat/dây tủ chiếu sáng)

## Bản vẽ (theo đề, A3)
- [ ] Biểu đồ phụ tải + các phương án mạng cao áp
- [ ] Sơ đồ nguyên lý mạng cao áp
- [ ] Sơ đồ nguyên lý và đi dây mạng hạ áp PXSCCK
