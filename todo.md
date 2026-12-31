# Hướng dẫn làm bài và kiểm tra Bài tập lớn (theo `Hướng dẫn làm bài.pdf`)

Tài liệu này bám sát cấu trúc của [Hướng dẫn làm bài.pdf](<Hướng%20dẫn%20làm%20bài.pdf>) (gồm hai phần: **Thiết kế cấp điện toàn nhà máy** trang 179 và **BTD 2 -- Xưởng sửa chữa cơ khí** trang 182), đối chiếu trực tiếp với bài làm **Đề 06 (mã đề `175762-027`: $U_{\text{đm}} = 35\text{ kV}$, $S_N = 250\text{ MVA}$, $L = 11\text{ km}$, $T_{\max} = 5000\text{ giờ/năm}$)** trong [main.tex](main.tex), [main.pdf](main.pdf) và thư mục `ban_ve/`.

> **Lưu ý cho sinh viên mới:**
>
> - `Hướng dẫn làm bài.pdf` lấy ví dụ mẫu ở cấp **10 kV** (có TBATG hạ từ 35 kV xuống 10 kV). Ở Đề 06, bài làm đã so sánh hai phương án (PA1 có TBATG $35/10{,}5\text{ kV}$ và PA2 dùng TPPTT $35\text{ kV}$ dẫn sâu) và chọn **PA2** vì chi phí quy đổi $Z$ nhỏ hơn.
> - Kí hiệu trạng thái: `[x]` đã làm trong [main.tex](main.tex) / `ban_ve/`; `[~]` làm theo cách tương đương hoặc rút gọn; `[ ]` chưa làm (nên bổ sung nếu giảng viên yêu cầu).

---

## PHẦN A -- THIẾT KẾ CUNG CẤP ĐIỆN TOÀN NHÀ MÁY (Trang 179)

### Mở đầu

Theo hướng dẫn, phần Mở đầu cần giới thiệu về nhà máy và tầm quan trọng của việc cung cấp điện.

- `[x]` Giới thiệu quy mô nhà máy: 9 phân xưởng/phòng ban, tổng diện tích mặt bằng $20\,310\text{ m}^2$ (Bảng 1.6), tổng công suất đặt $P_{\text{đ}} = 7962{,}85\text{ kW}$ (Bảng 1.5) -- nằm ở **Mục 1.1**.
- `[x]` Tầm quan trọng của nhà máy với địa phương và vai trò của hệ thống cung cấp điện -- nằm ở **Lời nói đầu** và **Mục 1.1**..

### Chương 1 (theo hướng dẫn) -- Xác định phụ tải tính toán nhà máy

*(Trong [main.tex](main.tex), phần này là **Chương 1**.)*

- `[x]` **1. Công thức xác định phụ tải động lực và giải thích đại lượng:** Trình bày đủ 6 phương pháp ở **Mục 1.3** (gồm phương pháp $K_{\text{nc}}$, hệ số hình dáng, trung bình và độ lệch, $K_{\max}$ -- $n_{\text{hq}}$, suất điện năng, suất diện tích).
- `[x]` **2. Công thức xác định phụ tải chiếu sáng:** $P_{\text{tt}} = p_0 \cdot S$ ở **Mục 1.3.6**.
- `[x]` **3. Xác định phụ tải từng phân xưởng ($P_{\text{đl}}$, $P_{\text{cs}}$, $P_{\text{tt}}$, $Q_{\text{tt}}$, $S_{\text{tt}}$):**
  - PXSCCK (số 5): tính chi tiết theo $n_{\text{hq}}$ ở **Mục 1.4** ($P_{\text{px}} = 123{,}57\text{ kW}$, $Q_{\text{px}} = 109{,}77\text{ kVAr}$, $S_{\text{px}} = 165{,}28\text{ kVA}$, $\cos\varphi_{\text{px}} = 0{,}75$).
  - 8 phân xưởng còn lại: tính theo $K_{\text{nc}}$ và diện tích ở **Mục 1.5** (**Bảng 1.5**).
  - Toàn nhà máy ($K_{\text{đt}} = 0{,}85$): $P_{\text{nm}} = 3445{,}38\text{ kW}$, $Q_{\text{nm}} = 3625{,}96\text{ kVAr}$, $S_{\text{nm}} = 5001{,}82\text{ kVA}$, $\cos\varphi_{\text{nm}} = 0{,}69$.
- `[x]` **4. Vẽ biểu đồ phụ tải:**
  - Mỗi phân xưởng 1 hình tròn tại tâm phụ tải: phần **gạch chéo** = động lực, phần **để trắng** = chiếu sáng (**Mục 1.6**, **Bảng 1.6**, **Hình 1.3**).
  - Đã đưa vào bản vẽ khổ A3 [ban_ve/ban_ve_1.pdf](ban_ve/ban_ve_1.pdf) (tỉ lệ `1/4000`, $m = 10\text{ kVA/mm}^2$, tâm phụ tải $M(199{,}50;\,227{,}79)\text{ m}$).

### Chương 2 (theo hướng dẫn) -- Vạch phương án mạng cao áp

*(Trong [main.tex](main.tex), phần này là **Mục 2.1 -- 2.2** và **Mục 2.3.2**.)*

- `[x]` **1. Xác định vị trí trạm phân phối trung tâm (TPPTT):** Đặt tại $(401{,}0;\,260{,}0)\text{ m}$, ngay dưới đầu mũi tên đường dây nguồn $35\text{ kV}$ đi vào nhà máy (**Mục 2.1.1**).
- `[x]` **2. Xác định số lượng, vị trí, công suất các trạm biến áp phân xưởng (TBAPX):** Bố trí **6 TBAPX (B1--B6)** đặt sát 6 phân xưởng hộ loại I, ghép 3 phân xưởng loại III (PX5, PX8, PX9) vào trạm gần nhất bằng cáp hạ áp (**Bảng 2.1**, **Bảng 2.2**, **Bảng 2.3**).
- `[x]` **3. Lựa chọn sơ đồ TPPTT và sơ đồ các TBAPX (trạm 1, 2 máy):**
  - Cả 6 TBAPX cấp cho hộ loại I nên đều là **trạm 2 máy biến áp**, mỗi máy cấp cho một phân đoạn, aptomat phân đoạn bình thường mở (**Hình 2.3**, **Bảng 2.14**).
  - TPPTT $35\text{ kV}$ dùng sơ đồ 1 hệ thống thanh góp có phân đoạn bằng máy cắt liên lạc có ATS (**Hình 2.2**).
- `[x]` **4. Vẽ sơ đồ đi dây trên mặt bằng:** Có ở **Hình 2.1** và bản vẽ A3 [ban_ve/ban_ve_1.pdf](ban_ve/ban_ve_1.pdf).
- `[x]` **5. Sơ đồ nguyên lí mạng cao áp nhà máy:** Có ở **Hình 2.5** (cấp $35\text{ kV}$ theo PA2) và bản vẽ A3 [ban_ve/ban_ve_2.pdf](ban_ve/ban_ve_2.pdf).
- `[x]` *(Phần làm thêm ngoài hướng dẫn gốc)*: So sánh kinh tế -- kĩ thuật PA1 vs PA2 (**Mục 2.2.3**, **Bảng 2.11**) và bù công suất phản kháng bằng 22 bộ tụ DAE YEONG $2650\text{ kVAr}$ (**Mục 2.4**, nâng $\cos\varphi$ từ $0{,}69$ lên $0{,}929$).

### Chương 3 (theo hướng dẫn) -- Lựa chọn các phần tử mạng cao áp

*(Trong [main.tex](main.tex), phần này là **Mục 2.3**.)*

- `[x]` **1. Chọn tiết diện đường dây trên không (ĐDK) từ nguồn về TPPTT:** Chọn lộ kép **AC-50**, dài $L = 11\text{ km}$, đã kiểm tra độ bền cơ, vầng quang, phát nóng sự cố ($194{,}0\text{ A} > 82{,}51\text{ A}$) và sụt áp ($\Delta U_{\text{bt}} = 1{,}65\%$, $\Delta U_{\text{sc}} = 3{,}30\%$) (**Mục 2.3.1**, **Bảng 2.13**).
- `[x]` **2. Chọn máy cắt điện:** Chọn đồng bộ **15 máy cắt SF$_6$ 36GI-E16** (Schneider, $36\text{ kV}$ -- $1250\text{ A}$ -- $16\text{ kA}$) tại TPPTT (**Bảng 2.7**, kiểm tra ngắn mạch ở **Bảng 2.18**).
- `[x]` **3. Chọn các tuyến cáp từ TPPTT đến các TBAPX:** 6 tuyến lộ kép **Cu/XLPE $3\times 50\text{ mm}^2$** ($20/35\text{ kV}$), kiểm tra phát nóng, sụt áp (**Bảng 2.6**) và ổn định nhiệt ngắn mạch ($F_{\text{ôđn}} = 10{,}75\text{ mm}^2 < 50\text{ mm}^2$, **Mục 2.3.4**).
- `[x]` **4. Chọn dao cách ly và cầu chì cao áp đặt tại các TBAPX** (và 18 bộ dao cách ly tại TPPTT, **Mục 2.3.5**)**:** Dùng đồng bộ **DCL РВЗ-1/35/400** và **cầu chì ПК-35** ($10 \div 40\text{ A}$ tùy công suất MBA), kèm chống sét van **3EG5** (**Bảng 2.20**).
- `[x]` **5. Tính toán ngắn mạch để kiểm tra thiết bị đã chọn:**
  - Tại thanh cái TPPTT ($N_1$): $I_{N1} = 2{,}533\text{ kA}$, $i_{\text{xk},N1} = 6{,}448\text{ kA}$ (**Bảng 2.16**).
  - Tại thanh cái cao áp 6 TBAPX ($N_{21} \div N_{26}$): $I_{N2} = 2{,}498 \div 2{,}524\text{ kA}$ (**Bảng 2.16**).
  - Tại thanh cái hạ áp 6 TBAPX ($N_{31} \div N_{36}$): đã kiểm tra aptomat Clipsal loại S, thanh góp $0{,}4\text{ kV}$ và aptomat các lộ ra (**Bảng 2.17**, **Bảng 2.20** đến **Bảng 2.23**).
  - Đã kiểm tra thêm BI 4ME16, BU НОМ-35, thanh góp M$25\times 3$ và sứ ОФ-35-375 (**Mục 2.3.5**, **Bảng 2.19**).

---

## PHẦN B -- MẠNG ĐIỆN HẠ ÁP XƯỞNG SỬA CHỮA CƠ KHÍ (BTD 2, Trang 182)

*(Trong [main.tex](main.tex), phần tính phụ tải nằm ở **Mục 1.4**, còn phần thiết kế lưới hạ áp nằm ở **Chương 3**.)*

### Chương 1 (BTD 2) -- Xác định phụ tải tính toán xưởng SCCK

- `[x]` **1. Phân nhóm phụ tải ($3 \div 5$ nhóm):** 45 thiết bị dùng điện chia thành **5 nhóm** theo vị trí và tính chất công nghệ (**Mục 1.4.2**, **Bảng 1.3**).
- `[x]` **2. Tính phụ tải từng nhóm theo $K_{\max}$ và $P_{\text{tb}}$:** Có quy đổi trước 2 thiết bị NHLL (cẩu trục ID 19, máy hàn điểm ID 66) (**Mục 1.4.3**, **Bảng 1.4**).
- `[x]` **3. Tính phụ tải chiếu sáng theo diện tích:** $S_5 = 1477\text{ m}^2$, $p_0 = 15\text{ W/m}^2 \Rightarrow P_{\text{cs}} = 22{,}16\text{ kW}$ (**Mục 1.4.4**).
- `[x]` **4. Xác định $P, Q, S, \cos\varphi$ toàn xưởng:** $P_{\text{px}} = 123{,}57\text{ kW}$, $Q_{\text{px}} = 109{,}77\text{ kVAr}$, $S_{\text{px}} = 165{,}28\text{ kVA}$, $\cos\varphi_{\text{px}} = 0{,}75$.

### Chương 2 (BTD 2) -- Phương án cấp điện cho xưởng

- `[x]` **1--3. Vị trí TBA, số lượng máy và công suất máy:** Lấy điện từ **TBAPX B2** ($2\times 1250\text{ kVA}$, $35/0{,}4\text{ kV}$) đã chọn ở Chương 2.
- `[x]` **4--5. Sơ đồ và vị trí đặt tủ phân phối (TPP), 5 tủ động lực (TĐL1--TĐL5) và tủ chiếu sáng (TCS):** Có ở **Mục 3.1**, **Hình 3.1** và bản vẽ A3 [ban_ve/ban_ve_3.pdf](ban_ve/ban_ve_3.pdf).
- `[x]` **6. Phương án đi dây (cáp) từ TBA B2 về TPP và các TĐL:** Sơ đồ hình tia, đi dọc tường/rãnh cáp (**Hình 3.1**, **Bảng 3.2**).
- `[x]` **7. Sơ đồ điện trên mặt bằng:** Có ở phần B của bản vẽ A3 [ban_ve/ban_ve_3.pdf](ban_ve/ban_ve_3.pdf) (đối chiếu vị trí 70 thiết bị chi tiết ở **Hình 1.2**).
- `[x]` **8. Sơ đồ nguyên lí lưới điện xưởng cơ khí:** Có ở **Hình 3.1** và phần A của [ban_ve/ban_ve_3.pdf](ban_ve/ban_ve_3.pdf).

### Chương 3 (BTD 2) -- Lựa chọn các phần tử trong sơ đồ hạ áp

- `[x]` **1. Chọn cáp tổng, áptômát tổng, áptômát nhánh:**
  - Cáp tổng B2--TPP: Cu/PVC $3\times 120 + 70\text{ mm}^2$ ($L = 95\text{ m}$).
  - Áptômát tổng TPP: **NS400H 3P -- 300 A** ($I_{\text{cu}} = 20\text{ kA}$).
  - Áptômát nhánh đi TĐL1--TĐL5 & TCS: **NS100L/NS160L** và **C60L** (**Bảng 3.1**).
- `[x]` **2. Chọn thanh góp:** Tủ TPP dùng đồng **M$30\times 4\text{ mm}^2$**; các tủ TĐL1--TĐL5 và TCS dùng đồng **M$25\times 3\text{ mm}^2$**, có kiểm tra ổn định động và nhiệt (**Mục 3.2.3**).
- `[x]` **3. Chọn cáp từ TPP tới các TĐL và TCS:** Đủ 6 tuyến Cu/PVC, kiểm tra $I_{\text{cp}} \ge I_{\text{đmA}}$ và $\Delta U_{\Sigma} \le 2{,}54\% < 5\%$ (**Bảng 3.2**).
- `[~]` **4. Chọn CCT (cầu chì tổng) và CC (cầu chì nhánh) trong các tủ ĐL:** Bài làm hiện dùng phương án hiện đại hơn là **aptomat nhánh MCB/MCCB (C60H / NS160H)** thay cho cầu chì. Nếu giảng viên bắt buộc dùng cầu chì + khởi động từ + rơ-le nhiệt truyền thống thì sinh viên tra bổ sung từ `SoTay`.
- `[x]` **5. Chọn dây dẫn (cáp) từ TĐL tới từng thiết bị:** Liệt kê đủ 45 thiết bị ở **Bảng 3.3**; kiểm tra mở máy ở **Bảng 3.4**.
- `[x]` **6. Tính ngắn mạch hạ áp, kiểm tra thiết bị đã chọn:** Tính cả $I_N^{(3)}$ và $I_N^{(1)}$ tại TPP, TĐL1--TĐL5, TCS; kiểm tra ổn định nhiệt cáp B2--TPP, khả năng cắt $I_{\text{cu}}$ và độ nhạy bảo vệ 1 pha $k_{\text{nh}} \ge 1{,}25$ (**Mục 3.3**, **Bảng 3.5**).

### Chương 4 (BTD 2) -- Thiết kế trạm biến áp

- `[x]` **1. Sơ đồ nguyên lí chi tiết TBA:** Đã có sơ đồ nguyên lí điển hình 2 MBA (**Hình 2.3**) và sơ đồ nối điện toàn mạng cao áp (**Hình 2.5**, [ban_ve/ban_ve_2.pdf](ban_ve/ban_ve_2.pdf)).
- `[x]` **2. Tính toán nối đất:** Đã tính mạch vòng nối đất an toàn cho PXSCCK (20 cọc thép góc L$63\times 63\times 6$, $184\text{ m}$ thép dẹt $40\times 4\text{ mm}$, $R_{\text{ht}} = 3{,}54\ \Omega \le 4\ \Omega$) ở **Mục 3.4**.
- `[ ]` **3. Kết cấu trạm (loại trạm, mặt bằng, mặt cắt xây dựng):** Bài chưa vẽ mặt bằng/mặt cắt xây dựng buồng máy biến áp. Nếu giảng viên yêu cầu phần này, cần bổ sung bản vẽ kiến trúc trạm xây/trạm kios riêng.

---

## CÁC VIỆC CẦN LÀM NHANH TRƯỚC KHI IN NỘP

1. **Điền tên Giảng viên hướng dẫn** ở trang bìa [main.tex](main.tex) (đang để dấu `........`).
2. **Hỏi giảng viên nếu cần bổ sung 3 mục còn mở:**
   - Số liệu sản lượng/năm ở *Mở đầu* (nếu cần giả định).
   - Có cần đổi MCB/MCCB nhánh TĐL sang **cầu chì + khởi động từ** theo đúng mẫu cũ BTD 2 hay giữ phương án aptomat hiện hành.
   - Có cần vẽ **mặt bằng, mặt cắt kết cấu trạm biến áp** không.
3. **Biên dịch lại khi chỉnh sửa:**
   - Thuyết minh: chạy `xelatex -interaction=nonstopmode main.tex` **2 lần** ở thư mục gốc.
   - 3 bản vẽ A3: chạy `xelatex ban_ve_1.tex`, `xelatex ban_ve_2.tex`, `xelatex ban_ve_3.tex` trong `ban_ve/`.
4. **Cài đặt khi in:** 3 bản vẽ in khổ **A3 ngang (420 × 297 mm)** chế độ **Actual size (100%)** để không sai tỉ lệ `1/4000`.
