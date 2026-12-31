# Note đối chiếu bài Đề 6

Ngày 31/12/2026, xét trên commit `1688a2e`. File này liệt kê các lỗi tìm được, cách đã sửa thử và những điểm cần bạn chốt.

**Bản sửa nằm ở nhánh `ban-sua-de-xuat`, chưa gộp vào `main`.** Gồm `main.tex`, ba bản vẽ, `todo.md` và các file PDF đã build. Bạn chốt phần 1 xong thì mới gộp.
- Đọc bản PDF: [main.pdf](https://github.com/Piseratopo/HTCCD/blob/ban-sua-de-xuat/main.pdf)
- Xem từng chỗ đã sửa: [so sánh với `main`](https://github.com/Piseratopo/HTCCD/compare/main...ban-sua-de-xuat)

## Việc cần làm
1. Đọc phần 1, xem bản sửa ở hai link trên nếu cần.
2. Mở file này trên GitHub ở nhánh `note-doi-chieu` (không có trên `main`), bấm biểu tượng bút chì.
3. Ở mỗi mục 1.1 đến 1.5, đổi `[ ]` thành `[x]` ở một ô. Muốn làm khác thì ghi vào dòng "Ý kiến".
4. Commit thẳng vào nhánh `note-doi-chieu`, rồi nhắn lại là đã chốt.

Chưa gộp `ban-sua-de-xuat` vào `main` khi chưa chốt xong. Trong lúc chờ, nếu bạn sửa `main.tex` hoặc bản vẽ thì ghi vào cuối file này để hai bên không sửa chồng lên nhau.

## 1. Cần chốt

**1.1. Dùng bản sửa cho các lỗi ở phần 2?**
- [x] Dùng hết
- [ ] Chỉ dùng các mục: ...

**1.2. Chiếu sáng Phòng thiết kế.** Bài lấy 15 W/m², đèn sợi đốt. Giáo trình Cung cấp điện trang 34 ghi xưởng thiết kế 25–30 W/m² và dùng đèn tuýp.
- [x] 25 W/m², đèn tuýp (đề xuất). Phụ tải 210,1 → 256,3 kVA, kéo theo trạm B5 từ 2×400 lên 2×560 kVA
- [ ] Giữ 15 W/m², ghi lý do: ...

**1.3. Đơn giá thiết bị.** Bài không ghi nguồn. Hai phương án chỉ chênh 2,3%; máy cắt 35 kV đắt thêm 4,7% là đảo thứ hạng.
- [ ] Ghi rõ là giả thiết, thêm bảng độ nhạy, vẫn chọn phương án 2 vì giảm 34% tổn thất và bớt một cấp biến áp (đề xuất)
- [x] Tìm nguồn để báo giá thật. Nếu không tìm được mới quay lại giả thiết
- [ ] Có báo giá thật, nguồn: ...

**1.4. Máy hàn điểm (số 66).** Bài coi đấu vào điện áp dây 380 V, hệ số quy đổi √3.
- [x] Giữ √3 (đề xuất, theo Giáo trình Cung cấp điện trang 40)
- [ ] Dùng hệ số 3 (đấu điện áp pha), nếu giảng viên yêu cầu

**1.5. Đất và cáp 35 kV.** Đề không cho điện trở suất đất; sách không có bảng cho cáp 35 kV.
- [ ] Giữ giả thiết: đất 100 Ω·m; cáp 35 kV có Icp 165 A, x0 0,145 Ω/km
- [x] Tìm số liệu báo giá thật. Nếu không tìm được mới quay lại giả thiết
- [ ] Có số liệu khác: ...

Ý kiến: Đã chốt dùng toàn bộ bản sửa. Phòng thiết kế dùng 25 W/m² với đèn tuýp. Máy hàn điểm giữ hệ số √3. Ưu tiên tìm nguồn báo giá thiết bị và số liệu đất/cáp 35 kV; nếu không tìm được thì quay lại dùng giả thiết tương ứng đã nêu ở mục 1.3 và 1.5.

## 2. Lỗi tìm được và cách đã sửa

Số dòng theo `main.tex` ở commit `1688a2e`.

| # | Lỗi | Dòng | Cách sửa |
|---|---|---|---|
| 1 | Khả năng cắt của aptomat so với dòng ngắn mạch ở cuối cáp, không phải nơi đặt. Aptomat tủ chiếu sáng 6 kA đặt trong tủ TPP có 9,10 kA | 2420, 2473–2543, 2576–2583 | So tại nơi đặt; đổi sang NS400H, NS100L, NS160L, C60L, C60H, NS160H |
| 2 | Đơn giá không có nguồn, không xét độ nhạy | 1430–1503 | Xem 1.3 |
| 3 | Ghi hai máy biến áp "song song" nhưng Chương 3 tính một máy | 1050, 1094, 1103, 1704–1707, 1984, 2546 | Thống nhất: mỗi máy một phân đoạn, aptomat phân đoạn bình thường mở |
| 4 | Thanh góp 15×3 mm không có trong bảng PL30; chưa kiểm ổn định động và nhiệt | 2461–2465 | Tủ TPP 30×4, các tủ khác 25×3; thêm hai phép kiểm |
| 5 | Chiếu sáng Phòng thiết kế thấp hơn sách | 752, 835, 1284 | Xem 1.2 |
| 6 | Nhóm 3 có số thiết bị hiệu quả bằng 3 (nhỏ hơn 4) nhưng vẫn dùng Kmax. Kết quả 11,68 kW, nhỏ hơn riêng cầu trục 12,10 kW | 634–643 | Dùng tổng Kt·Pđm (Giáo trình Thiết kế cấp điện trang 44): 19,88 kW |
| 7 | Cáp tổng 3×95+50 lấy cột dòng cho phép lớn hơn; cột kia 298 A, nhỏ hơn aptomat 300 A | 2449 | 3×120+70, chịu 343 A |
| 8 | Nối đất dùng chung hệ số mùa 1,3 cho cọc và thanh | 2588–2603 | Cọc 2,0; thanh 3,0; thành 20 cọc, 3,54 Ω |
| 9 | Trạm phân xưởng thiếu thanh góp 0,4 kV và aptomat lộ ra; bản vẽ 3 thiếu dây đến máy | 2092–2122; `ban_ve/ban_ve_3.tex` | Bổ sung bảng chọn, vẽ lại bản vẽ 2 và 3 |
| 10 | Cáp 35 kV dùng số của cáp 12–24 kV mà không nói | 1309 | Ghi rõ giả thiết, xem 1.5 |
| 11 | Chưa kiểm mở máy động cơ và sụt áp đến từng máy; cáp TPP–TĐL5 ghi 14 m, đo trên hình khoảng 29 m | 2455 | Thêm mục kiểm mở máy (sụt áp lớn nhất 14,6%, giới hạn 15%); đo lại chiều dài |
| 12 | Các "Bảng 1-xx" lấy từ tập tra cứu của Nguyễn Hiền Trung (`Tra cứu.pdf`) nhưng ghi là Sổ tay Ngô Hồng Quang | nhiều chỗ | Thêm tài liệu [9], dẫn lại từng bảng |

## 3. Số thay đổi nếu dùng bản sửa

| Đại lượng | Hiện tại | Bản sửa |
|---|---|---|
| Nhóm 3 | 11,68 kW | 19,88 kW |
| Phân xưởng sửa chữa cơ khí | 153,9 kVA | 165,3 kVA |
| Phòng thiết kế | 210,1 kVA | 256,3 kVA |
| Toàn nhà máy | 4947 kVA | 5002 kVA |
| Trạm B5 | 2×400 kVA | 2×560 kVA |
| Z phương án 1 / 2 (triệu đồng/năm) | 4058,0 / 3969,5 | 4079,4 / 3984,7 |
| Cáp B2–PX5 | 3×95+50 | 3×120+70 |
| Dung lượng bù | 2600 kVAr | 2650 kVAr |
| Nối đất | 12 cọc, 3,13 Ω | 20 cọc, 3,54 Ω |

## 4. Còn thiếu trong bản sửa
- Chưa đối chiếu đường I²t của aptomat nhánh với dây 2,5–6 mm², vì sách không có đường này.
- Chưa chọn cáp từ trạm đến tủ của các phân xưởng loại I; mới chọn aptomat đầu lộ.
