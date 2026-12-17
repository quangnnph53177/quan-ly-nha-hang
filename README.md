# Quản lý nhà hàng

Phần mềm quản lý bán hàng cho nhà hàng, quán ăn, quán cà phê quy mô nhỏ. Toàn bộ phần mềm là **một file `index.html`**, mở bằng trình duyệt là dùng được, không cần cài đặt, không cần Internet (trừ phông chữ) và **không gửi dữ liệu đi đâu**: mọi thứ lưu ngay trong trình duyệt của máy đang dùng.

---

## Mục lục

1. [Phần mềm làm được gì](#1-phần-mềm-làm-được-gì)
2. [Bắt đầu sử dụng](#2-bắt-đầu-sử-dụng)
3. [Vai trò và quyền hạn](#3-vai-trò-và-quyền-hạn)
4. [Quy trình phục vụ một bàn](#4-quy-trình-phục-vụ-một-bàn)
5. [Hướng dẫn từng màn hình](#5-hướng-dẫn-từng-màn-hình)
6. [Thanh toán chi tiết](#6-thanh-toán-chi-tiết)
7. [Dữ liệu, sao lưu và khôi phục](#7-dữ-liệu-sao-lưu-và-khôi-phục)
8. [Giới hạn cần biết](#8-giới-hạn-cần-biết)
9. [Câu hỏi thường gặp](#9-câu-hỏi-thường-gặp)
10. [Thông tin kỹ thuật](#10-thông-tin-kỹ-thuật)
11. [Lộ trình phát triển](#11-lộ-trình-phát-triển)

---

## 1. Phần mềm làm được gì

| Nhóm | Chức năng |
|---|---|
| **Bàn** | Sơ đồ bàn theo khu vực (tầng, sân vườn, VIP…), trạng thái *Trống / Có khách / Chờ thanh toán*, thời gian khách đã ngồi, số tiền tạm tính, chuyển bàn |
| **Mang về** | Đơn không gắn bàn, đánh số trong ngày (#001, #002…), lưu tên khách, số điện thoại, giờ lấy |
| **Gọi món** | Chọn món theo nhóm hoặc tìm theo tên, tăng giảm số lượng, ghi chú từng món (ít cay, không hành…) |
| **Bếp** | Màn hình bếp liệt kê món đang chờ theo từng bàn/đơn, bấm để báo đã nấu xong |
| **Trạng thái món** | Chưa gửi bếp → Bếp đang làm → Xong, chờ mang ra → Đã phục vụ |
| **Hủy món** | Hủy món đã gửi bếp bắt buộc chọn lý do; ghi lại người hủy, thời điểm, giá trị |
| **Thanh toán** | Giảm giá theo % hoặc số tiền, phí dịch vụ, VAT, làm tròn; **tách hóa đơn theo món**; **nhiều hình thức trong một hóa đơn**; **chia đều N người**; tính tiền thừa |
| **Hóa đơn** | Có tên, địa chỉ quán, chi tiết món, phí, thuế, các khoản trả; sao chép để dán/gửi |
| **Thực đơn** | Thêm, sửa, xóa món; báo hết món / bán lại |
| **Báo cáo** | Doanh thu theo ngày, số hóa đơn, trung bình/hóa đơn, lượt khách, tại bàn vs mang về, theo hình thức thanh toán, phí dịch vụ, VAT, món bán chạy, doanh thu theo giờ, danh sách hóa đơn, món bị hủy |
| **Nhân viên** | 4 vai trò (Quản lý, Thu ngân, Phục vụ, Bếp), mã PIN, đánh dấu nghỉ việc |
| **Nhật ký** | Ghi lại mọi thao tác quan trọng: ai, làm gì, lúc nào, ở bàn nào |
| **Thiết lập** | Thông tin quán, mức VAT, phí dịch vụ, làm tròn, lời chào trên hóa đơn |
| **Sao lưu** | Xuất toàn bộ dữ liệu ra file, khôi phục lại từ file |

---

## 2. Bắt đầu sử dụng

### 2.1. Mở phần mềm

1. Mở thư mục `quan-ly-nha-hang`.
2. Bấm đúp file **`index.html`**, hoặc kéo file vào cửa sổ **Chrome** hay **Edge** (khuyên dùng hai trình duyệt này).
3. Có thể bấm `Ctrl + D` để lưu dấu trang, lần sau mở cho nhanh.

> ⚠️ **Luôn mở bằng cùng một trình duyệt, cùng một đường dẫn file.** Dữ liệu gắn với trình duyệt và vị trí file. Nếu chuyển file sang thư mục khác hoặc mở bằng trình duyệt khác, bạn sẽ thấy một bộ dữ liệu trống. Khi cần chuyển, hãy dùng **Sao lưu → Khôi phục** (xem [mục 7](#7-dữ-liệu-sao-lưu-và-khôi-phục)).

### 2.2. Lần đầu mở

1. Màn hình **"Ai đang dùng máy?"** yêu cầu tạo **tài khoản Quản lý đầu tiên**: nhập tên và (nên có) mã PIN 4–6 chữ số.
2. Sau khi tạo, bạn vào thẳng **Sơ đồ bàn**. Phần mềm có sẵn **dữ liệu mẫu** để làm quen:
   - 14 bàn: B1–B8 (Tầng 1), V1–V4 (Sân vườn), VIP1–VIP2 (Phòng VIP)
   - 19 món ăn, đồ uống với giá ví dụ
   - Vài bàn đang có khách (B2, B5, V1) để bạn thử thao tác
3. Thử thoải mái với dữ liệu mẫu. Khi sẵn sàng dùng thật:
   - Vào **Thực đơn** sửa tên, giá cho đúng quán; xóa món không bán.
   - Bấm vào bàn trống trên sơ đồ → **Sửa bàn / Xóa bàn**; dùng **+ Thêm bàn** để thêm.
   - Thanh toán hoặc hủy các bàn mẫu đang mở.
   - Vào **Thiết lập** nhập tên quán, địa chỉ, VAT, phí dịch vụ.
   - Vào **Nhân viên** tạo tài khoản cho thu ngân, phục vụ, bếp.

### 2.3. Đăng nhập, đổi ca

- Mỗi lần mở, chọn **tên của mình** trên màn hình "Ai đang dùng máy?" (nhập PIN nếu có).
- Muốn đổi người: bấm nút **"Tên · Vai trò — Đăng xuất"** ở góc trên bên phải.
- Mỗi **tab trình duyệt đăng nhập riêng**. Có thể mở 2 tab trên cùng một máy, ví dụ tab 1 cho thu ngân, tab 2 cho màn hình bếp; hai tab tự cập nhật theo nhau.

---

## 3. Vai trò và quyền hạn

| Quyền | Quản lý | Thu ngân | Phục vụ | Bếp |
|---|:-:|:-:|:-:|:-:|
| Gọi món, gửi bếp, mang món ra, chuyển bàn, báo thanh toán | ✓ | ✓ | ✓ | |
| Hủy món đã gửi bếp | ✓ | ✓ | | |
| Thanh toán, giảm giá, tách hóa đơn | ✓ | ✓ | | |
| Đánh dấu món đã nấu xong | ✓ | | | ✓ |
| Báo hết món / bán lại | ✓ | ✓ | | ✓ |
| Thêm, sửa, xóa món trong thực đơn | ✓ | | | |
| Thêm, sửa, xóa bàn | ✓ | | | |
| Xem báo cáo doanh thu | ✓ | ✓ | | |
| Xem nhật ký | ✓ | | | |
| Quản lý nhân viên | ✓ | | | |
| Thiết lập quán, thuế, phí | ✓ | | | |
| Sao lưu dữ liệu | ✓ | ✓ | | |
| Khôi phục dữ liệu | ✓ | | | |

**Mỗi vai trò thấy các tab sau:**

- **Quản lý:** Sơ đồ bàn, Bếp, Thực đơn, Báo cáo, Nhật ký, Nhân viên, Thiết lập
- **Thu ngân:** Sơ đồ bàn, Bếp, Thực đơn (chỉ báo hết món), Báo cáo
- **Phục vụ:** Sơ đồ bàn, Bếp (chỉ xem)
- **Bếp:** Bếp, Thực đơn (chỉ báo hết món). Đăng nhập xong vào thẳng màn hình Bếp.

**Quy tắc:**

- Luôn phải còn **ít nhất một Quản lý đang làm việc**. Phần mềm không cho hạ quyền hoặc cho nghỉ Quản lý cuối cùng.
- Nhân viên nghỉ việc: bỏ chọn **"Đang làm việc"**. Người đó không đăng nhập được nữa nhưng tên vẫn hiện đúng trong nhật ký và hóa đơn cũ.

---

## 4. Quy trình phục vụ một bàn

```
Khách vào ─► Chọn bàn ─► Gọi món ─► Gửi bếp ─► Bếp nấu xong ─► Mang món ra ─► Thanh toán ─► Bàn trống
            (Phục vụ)   (Phục vụ)  (Phục vụ)     (Bếp)          (Phục vụ)     (Thu ngân)
```

1. **Phục vụ** bấm vào bàn trống trên sơ đồ, khung bên phải (trên điện thoại: bên dưới) hiện chi tiết bàn.
2. Nhập **số khách**, chọn món ở mục **Gọi món** (lọc theo nhóm hoặc gõ tìm). Mỗi lần bấm một món là thêm 1 phần.
3. Chỉnh số lượng bằng nút **− / +**, ghi chú vào ô "Ghi chú" của từng món.
4. Bấm **Gửi bếp**. Món chuyển sang "Bếp đang làm" và hiện trên màn hình Bếp.
5. **Bếp** bấm vào món khi nấu xong. Trên sơ đồ, bàn hiện nhãn vàng **"N món chờ mang ra"**.
6. **Phục vụ** bấm **Đã mang ra** (từng món) hoặc **Mang ra tất cả**.
7. Khách gọi thêm: chọn món tiếp và **Gửi bếp** lại. Chỉ các món mới được gửi.
8. Khách muốn tính tiền: Phục vụ bấm **Báo thanh toán**, bàn chuyển sang màu vàng.
9. **Thu ngân** bấm **Thanh toán** → xác nhận → hóa đơn hiện ra → bàn trở lại trống.

**Đơn mang về** đi theo cùng quy trình, chỉ khác bước 1: bấm **+ Đơn mang về** phía trên sơ đồ bàn.

---

## 5. Hướng dẫn từng màn hình

### 5.1. Sơ đồ bàn

- **Hàng số liệu trên cùng:** số bàn đang phục vụ, số khách đang ngồi, tiền đang mở (chưa thu, gồm cả đơn mang về), tiền đã thu hôm nay.
- **Khu "Mang về":** các đơn mang về đang mở (thẻ màu vàng), có nút **+ Đơn mang về**.
- **Các khu bàn:** mỗi bàn là một ô.
  - Viền nét đứt, nền trắng: **Trống**
  - Nền đỏ rượu: **Có khách**, hiện thời gian đã ngồi và tạm tính
  - Nền vàng: **Chờ thanh toán**
- **Khung chi tiết bàn** (sau khi bấm vào một bàn):
  - Danh sách món kèm trạng thái
  - Món **chưa gửi bếp**: chỉnh − / + thoải mái, giảm về 0 là bỏ món (có Hoàn tác)
  - Món **đã gửi bếp**: không giảm được nữa, phải dùng **Hủy món** (Thu ngân/Quản lý) và chọn lý do
  - Các nút: **Gửi bếp**, **Mang ra tất cả**, **Báo thanh toán**, **Thanh toán**, **Tách hóa đơn**, **Chuyển bàn…** (chỉ chuyển sang bàn đang trống)
  - Dòng "Đã hủy trong lượt này" liệt kê món đã hủy của lượt khách hiện tại

### 5.2. Đơn mang về

1. Bấm **+ Đơn mang về**. Phần mềm tạo đơn mới với số kế tiếp trong ngày.
2. Nhập **Tên khách**, **Số điện thoại**, **Giờ lấy** (không bắt buộc).
3. Gọi món, gửi bếp như bàn bình thường. Trên màn hình Bếp, đơn có nhãn **"lấy 18:30"** để bếp ưu tiên.
4. Thanh toán xong, đơn tự đóng và biến khỏi danh sách.
5. Đơn chưa gửi món nào xuống bếp có thể **Hủy đơn mang về**.

> Số đơn đánh lại từ #001 mỗi ngày. Nếu hủy một đơn chưa gửi bếp, số của đơn đó sẽ được dùng lại cho đơn kế tiếp.

### 5.3. Bếp

- Mỗi thẻ là một bàn hoặc đơn mang về; **đơn đến trước xếp trước**, có thời gian đã chờ.
- Mỗi món hiện số lượng, tên, ghi chú của khách.
- Bếp (hoặc Quản lý) **bấm vào món khi nấu xong**. Món biến khỏi màn hình bếp và báo cho phục vụ. Bấm nhầm thì dùng **Hoàn tác**.
- Số món đang chờ hiện cạnh chữ **Bếp** trên thanh tab, ví dụ "Bếp (5)".

### 5.4. Thực đơn

- **Quản lý:** dùng khung bên trái để **Thêm món** (tên, nhóm, giá). Bấm **Sửa** ở một dòng để sửa; **Xóa** để xóa (có Hoàn tác).
- **Hết món / Bán lại** (Quản lý, Thu ngân, Bếp): món hết hiện gạch ngang và không bấm chọn được khi gọi món.
- Nhóm món tự tạo theo những gì bạn nhập (Khai vị, Món chính, Đồ uống…).
- Đổi giá **không ảnh hưởng** đến món đã gọi và hóa đơn cũ.

### 5.5. Báo cáo (Quản lý, Thu ngân)

Chọn ngày ở ô **Ngày** (mặc định hôm nay). Báo cáo gồm:

- **Số liệu:** doanh thu, số hóa đơn, trung bình/hóa đơn, lượt khách tại bàn, doanh thu tại bàn và mang về, tiền đã giảm giá, phí dịch vụ, VAT đã thu, món hủy (số món, giá trị, tỷ lệ %), tiền theo từng hình thức (tiền mặt, chuyển khoản, thẻ, QR)
- **Doanh thu theo giờ:** biểu đồ cột
- **Món bán chạy:** 8 món bán nhiều nhất
- **Hóa đơn trong ngày:** giờ, bàn, hình thức, thu ngân, tổng, nút **Xem** để mở lại hóa đơn
- **Món đã hủy:** giờ, bàn, món, trạng thái lúc hủy, lý do, người hủy, giá trị

### 5.6. Nhật ký (Quản lý)

- Ghi mọi thao tác quan trọng: đăng nhập/đăng xuất, mở bàn, gửi bếp, bếp làm xong, mang món ra, bỏ món, hủy món, chuyển bàn, sửa số khách, báo thanh toán, thanh toán (kể cả từng phần tách), tạo/hủy đơn mang về, sửa thực đơn, sửa bàn, sửa nhân viên, sửa thiết lập, sao lưu, khôi phục, hoàn tác.
- Lọc theo **ngày**, theo **người**, hoặc gõ tìm theo bàn, món, thao tác.
- Các thao tác cần chú ý (hủy món, bỏ món, xóa, thanh toán, hoàn tác) được **tô đỏ**.
- Nhật ký không sửa hay xóa được từ giao diện. Phần mềm giữ **1.500 dòng gần nhất**.

### 5.7. Nhân viên (Quản lý)

- **Thêm:** nhập tên, chọn vai trò, đặt PIN (4–6 số, không bắt buộc) → **Lưu**.
- **Sửa:** bấm **Sửa** ở dòng nhân viên.
  - Để trống ô PIN = giữ PIN cũ.
  - Tích **"Bỏ mã PIN hiện tại"** để bỏ PIN.
  - Bỏ tích **"Đang làm việc"** khi nhân viên nghỉ.
- Bảng **"Quyền của từng vai trò"** ở dưới để tra cứu nhanh.

### 5.8. Thiết lập (Quản lý)

| Mục | Ý nghĩa |
|---|---|
| Tên quán, địa chỉ, số điện thoại | In ở đầu hóa đơn; tên quán thay cho tiêu đề phần mềm |
| Thông tin chuyển khoản | In cuối hóa đơn, ví dụ "Vietcombank 0123456789 - NGUYEN VAN A" |
| Lời chào cuối hóa đơn | Mặc định "Cảm ơn quý khách!" |
| VAT (%) | Mặc định 8%. Đặt 0 để ẩn hẳn ô VAT khi thanh toán |
| Tự tích "Cộng VAT" | Bật nếu quán luôn tính VAT |
| Phí dịch vụ (%) | Mặc định 0 (không dùng). Tự tích cho khách tại bàn |
| Tính phí dịch vụ cho cả đơn mang về | Mặc định tắt |
| Làm tròn tổng tiền | Không / đến 100 ₫ / 500 ₫ / 1.000 ₫ |

Khung **Xem trước hóa đơn** bên phải cập nhật ngay khi bạn gõ. Bấm **Lưu thiết lập** để áp dụng. Thay đổi chỉ áp dụng cho các lần thanh toán sau; **hóa đơn cũ giữ nguyên** mức thuế, phí lúc thu.

---

## 6. Thanh toán chi tiết

### 6.1. Cách tính tiền

```
Tạm tính
  − Giảm giá (theo % và/hoặc số tiền)
  + Phí dịch vụ  (tính trên tiền sau giảm giá)
  + VAT          (tính trên tiền sau giảm giá + phí dịch vụ)
  ± Làm tròn
  = PHẢI THU
```

Ví dụ: tạm tính 205.000 ₫, phí dịch vụ 5%, VAT 10%, làm tròn đến 1.000 ₫:
205.000 + 10.250 + 21.525 = 236.775 → **237.000 ₫**.

### 6.2. Thanh toán thông thường

1. Bấm **Thanh toán**.
2. Nhập giảm giá nếu có; tích/bỏ tích phí dịch vụ, VAT.
3. Mục **"Khách trả bằng"** mặc định một dòng bằng đúng số phải thu. Chọn hình thức: Tiền mặt, Chuyển khoản, Thẻ, QR / ví điện tử.
4. Nếu trả tiền mặt, nhập **"Khách đưa tiền mặt"** để biết **tiền thừa**.
5. Bấm **Xác nhận đã thu** → hóa đơn hiện ra → **Sao chép hóa đơn** nếu cần gửi cho khách.

### 6.3. Trả bằng nhiều hình thức

Ví dụ khách trả 105.000 tiền mặt + 100.000 chuyển khoản:

1. Trong màn hình thanh toán, bấm **+ Thêm hình thức**.
2. Sửa số tiền ở từng dòng, chọn hình thức cho từng dòng.
3. Dòng trạng thái báo **"Còn thiếu…"** hoặc **"Nhập dư…"**. Chỉ khi tổng khớp đúng số phải thu thì mới bấm được **Xác nhận**.
4. Tiền thừa chỉ tính trên phần tiền mặt.

### 6.4. Chia đều cho N người

1. Nhập số người vào ô **"Chia đều … người"** → bấm **Chia**.
2. Phần mềm tạo N dòng, làm tròn đến nghìn; người cuối trả phần lẻ. Ví dụ 586.000 ₫ / 4 người = 146.000 × 3 + 148.000.
3. Chọn hình thức cho từng người. Đổi giảm giá/VAT thì các phần tự chia lại.

### 6.5. Tách hóa đơn theo món

Dùng khi mỗi khách trả riêng phần mình đã ăn:

1. Bấm **Tách hóa đơn** (cần ít nhất 2 món).
2. Với mỗi món, bấm **+ / −** hoặc **"Cả N"** để chọn phần của khách thứ nhất. Tổng tiền phần tách hiện ngay bên dưới.
3. Bấm **Thanh toán phần này** → thanh toán như bình thường (tiêu đề ghi **"phần 1"**).
4. Món đã thu được trừ khỏi bàn. Nút đổi thành **"Thanh toán phần còn lại"**. Có thể tiếp tục tách phần 2, 3…
5. Trả xong phần cuối, bàn trở lại trống.

> Số khách của bàn chỉ được tính một lần (ở hóa đơn cuối) để báo cáo không bị cộng trùng.

### 6.6. Hủy món

- Chỉ **Thu ngân** và **Quản lý** hủy được món đã gửi bếp. Phục vụ sẽ thấy dòng nhắc nhờ người có quyền.
- Bấm **Hủy món** → chọn số lượng hủy → chọn lý do (*Khách đổi ý, Hết nguyên liệu, Phục vụ nhập nhầm, Món lỗi / không đạt, Khách chờ quá lâu, Khác*); chọn "Khác" thì bắt buộc ghi rõ.
- Mọi lần hủy đều vào báo cáo "Món đã hủy" và nhật ký.

### 6.7. Hoàn tác

Sau các thao tác như bỏ món, hủy món, bếp báo xong, xóa bàn, xóa món, hủy đơn mang về, một thông báo hiện ở cuối màn hình kèm nút **Hoàn tác** trong khoảng 7 giây. Lần hoàn tác cũng được ghi vào nhật ký.

---

## 7. Dữ liệu, sao lưu và khôi phục

### 7.1. Dữ liệu nằm ở đâu

- Toàn bộ dữ liệu lưu trong **bộ nhớ của trình duyệt** (localStorage) trên chính máy đang dùng.
- **Không có máy chủ, không đồng bộ lên mạng, không gửi đi đâu.**

### 7.2. Dữ liệu có thể mất khi

- Xóa lịch sử / dữ liệu duyệt web (có tích "Cookie và dữ liệu trang web")
- Dùng chế độ ẩn danh
- Cài lại trình duyệt, cài lại Windows, hỏng ổ cứng
- Mở file `index.html` ở vị trí khác hoặc bằng trình duyệt khác (dữ liệu không mất nhưng không thấy)

### 7.3. Sao lưu (Quản lý, Thu ngân)

- Bấm **Sao lưu** ở góc trên. Trình duyệt tải về file `quan-ly-nha-hang-YYYY-MM-DD-HHhMM.json`.
- **Nên sao lưu cuối mỗi ngày**, cất file vào USB, Google Drive hoặc gửi qua Zalo cho chính mình.
- File chứa toàn bộ: thực đơn, bàn, đơn đang mở, hóa đơn, món hủy, nhật ký, nhân viên, thiết lập.

### 7.4. Khôi phục (chỉ Quản lý)

1. Bấm **Khôi phục** → chọn file `.json` đã sao lưu.
2. Phần mềm hiện thông tin bản sao lưu (thời điểm, số món, số bàn, số hóa đơn) và hỏi xác nhận.
3. Bấm **Khôi phục**. **Toàn bộ dữ liệu hiện tại bị thay thế** bằng dữ liệu trong file.

Dùng khôi phục khi: chuyển sang máy mới, mất dữ liệu, hoặc chuyển file sang thư mục khác.

> 💡 **Mẹo:** trước khi khôi phục, bấm **Sao lưu** một lần để giữ lại bản hiện tại phòng khi chọn nhầm file.

---

## 8. Giới hạn cần biết

| Giới hạn | Giải thích |
|---|---|
| **Chỉ một máy** | Các máy khác (điện thoại phục vụ, màn hình bếp riêng) **không** thấy dữ liệu của nhau. Trên cùng một máy thì nhiều tab đồng bộ với nhau. |
| **Bảo mật** | Vai trò và PIN giúp mỗi người làm đúng việc và nhật ký ghi đúng người, nhưng **không phải bảo mật tuyệt đối**: người rành máy tính có thể can thiệp trực tiếp vào dữ liệu trong trình duyệt. |
| **Dung lượng** | Trình duyệt cho mỗi trang khoảng 5 MB, đủ cho vài chục nghìn hóa đơn. Khi gần đầy, phần mềm báo "Không lưu được"; hãy sao lưu ngay. |
| **Nhật ký** | Giữ 1.500 dòng gần nhất; dòng cũ hơn tự xóa. Muốn giữ lâu dài thì sao lưu định kỳ. |
| **In hóa đơn** | Chưa in thẳng ra máy in nhiệt. Hiện dùng **Sao chép hóa đơn** rồi dán vào nơi khác, hoặc chụp màn hình. |
| **Báo cáo** | Hiện chỉ xem theo **từng ngày**, chưa xuất Excel (xem [mục 11](#11-lộ-trình-phát-triển)). |
| **Phông chữ** | Phông "Be Vietnam Pro" tải từ Google Fonts. Không có mạng thì phần mềm dùng phông mặc định, chức năng không bị ảnh hưởng. |

---

## 9. Câu hỏi thường gặp

**Mở lên thấy trống trơn, mất hết dữ liệu?**
Kiểm tra: có đang mở đúng file ở đúng thư mục cũ không, có đúng trình duyệt cũ không, có phải cửa sổ ẩn danh không. Nếu dữ liệu thật sự mất, dùng **Khôi phục** từ file sao lưu gần nhất.

**Quên PIN của Quản lý?**
Một Quản lý khác vào **Nhân viên → Sửa → Bỏ mã PIN hiện tại**. Nếu chỉ có một Quản lý và quên PIN thì không có cách lấy lại trong giao diện; hãy liên hệ người hỗ trợ kỹ thuật. Vì vậy **nên tạo 2 tài khoản Quản lý**.

**Phục vụ gọi nhầm món đã gửi bếp?**
Nhờ Thu ngân hoặc Quản lý bấm **Hủy món**, chọn lý do "Phục vụ nhập nhầm".

**Khách chuyển sang bàn khác?**
Trong khung bàn, chọn **Chuyển bàn…** → chọn bàn trống. Toàn bộ món, số khách, giờ vào được chuyển theo.

**Hai nhóm khách muốn gộp bàn?**
Chưa hỗ trợ gộp bàn. Cách tạm: gọi món của cả hai nhóm vào một bàn.

**Muốn xem lại hóa đơn cũ?**
Vào **Báo cáo**, chọn ngày, bấm **Xem** ở dòng hóa đơn.

**Đổi giá món có làm sai hóa đơn cũ không?**
Không. Mỗi món khi gọi đã ghi lại giá lúc đó; hóa đơn lưu đúng giá, VAT, phí tại thời điểm thu.

**Dùng trên điện thoại được không?**
Được, giao diện tự co theo màn hình. Nhưng dữ liệu trên điện thoại là **riêng** của điện thoại, không chung với máy tính.

---

## 10. Thông tin kỹ thuật

> Phần này dành cho người phát triển, bảo trì phần mềm.

### 10.1. Cấu trúc

```
quan-ly-nha-hang/
├── index.html   # Toàn bộ phần mềm: HTML + CSS + JavaScript, không dùng thư viện ngoài
└── README.md    # Tài liệu này
```

- Không có bước build, không có dependency. Chỉ cần trình duyệt hiện đại (Chrome/Edge 2023 trở lên).
- Giao diện: phông Be Vietnam Pro, màu chủ đạo đỏ rượu `#6b1d2a`, điểm nhấn vàng nghệ `#f2b134`, hỗ trợ chế độ sáng/tối theo hệ điều hành.

### 10.2. Lưu trữ

| Khóa | Nơi lưu | Nội dung |
|---|---|---|
| `qlnh-data-v1` | `localStorage` | Toàn bộ dữ liệu, dạng JSON |
| `qlnh-me` | `sessionStorage` | Mã người đang đăng nhập ở tab hiện tại |

Các tab trên cùng máy đồng bộ qua sự kiện `storage` của trình duyệt.

### 10.3. Mô hình dữ liệu

Đối tượng gốc `S` gồm các nhóm, mỗi nhóm là một từ điển `id → bản ghi`:

| Nhóm | Bản ghi | Trường chính |
|---|---|---|
| `menu` | Món ăn | `id, name, cat, price, on` (false = hết món), `ord` |
| `tables` | Bàn **và** đơn mang về | `id, name, zone, seats, guests, openedAt, billing, splitCount, order[]`; đơn mang về thêm `kind:'takeaway', no, day, customer, phone, pickup, createdAt` |
| ↳ `order[]` | Dòng món trong đơn | `k, id, name, price, qty, note, sent, done, served, by` |
| `bills` | Hóa đơn đã thu | `id, table, tableId, guests, items[], subtotal, discountAmt, svc, svcRate, vat, vatRate, roundAdj, total, method` (`'mixed'` nếu nhiều hình thức), `methods{}, payments[], evenN, cash, part, lastPart, kind, no, customer, phone, by, openedAt, paidAt` |
| `cancels` | Món bị hủy | `id, tableId, table, menuId, name, price, qty, stage, reason, by, at` |
| `logs` | Nhật ký | `id, at, by, act, table, detail` |
| `staff` | Nhân viên | `id, name, role` (`owner/cashier/waiter/kitchen`), `active, pin` (đã băm) |
| `cfg` | Thiết lập | `main: {name, address, phone, bank, footer, vat, vatOn, svc, svcTk, round}` |

Ghi chú:

- Trạng thái món suy ra từ cờ: `served` → Đã phục vụ, `done` → Chờ mang ra, `sent` → Bếp đang làm, còn lại → Chưa gửi bếp.
- `by` luôn là **mã** nhân viên; tên được tra khi hiển thị, nên đổi tên nhân viên không làm sai lịch sử.
- PIN được băm kèm mã nhân viên trước khi lưu, không lưu dạng số đọc được. Đây là biện pháp chống nhìn trộm, không phải mã hóa mạnh.

### 10.4. Phân quyền trong code

- `PERMS`: bảng quyền → danh sách vai trò.
- `can(quyền)`: kiểm tra người đang đăng nhập có quyền không.
- `need(quyền)`: như `can`, đồng thời hiện thông báo nếu bị chặn.
- `VIEW_OK`: tab nào hiện với ai.
- Mọi nút đều được ẩn theo quyền **và** kiểm tra lại quyền khi bấm.

### 10.5. Kiểm thử

Trong quá trình phát triển, mỗi chức năng được chạy thử tự động trên trình duyệt giả lập (jsdom): đăng nhập, phân quyền, gọi món, bếp, mang về, tách hóa đơn, nhiều hình thức thanh toán, chia đều, thiết lập thuế phí (80 bước kiểm tra). Các script thử không nằm trong thư mục dự án.

---

## 11. Lộ trình phát triển

Đối chiếu với tài liệu định hướng chức năng (*Tổng hợp chức năng phần mềm quản lý nhà hàng*):

### Đã hoàn thành (MVP)

- [x] Sơ đồ bàn, khu vực, trạng thái bàn, chuyển bàn
- [x] Gọi món, ghi chú, gửi bếp, màn hình bếp
- [x] Trạng thái món đầy đủ, hủy món có lý do
- [x] Người thao tác và nhật ký
- [x] Vai trò người dùng, PIN
- [x] Đơn mang về
- [x] Tách hóa đơn theo món
- [x] Nhiều hình thức thanh toán, chia đều
- [x] Thiết lập VAT, phí dịch vụ, làm tròn, thông tin quán
- [x] Báo cáo theo ngày, sao lưu / khôi phục

### Sắp làm

- [ ] **Task 8:** báo cáo theo khoảng ngày / tháng, xuất file Excel

### Đề xuất cho các phiên bản sau

| Phiên bản | Nội dung |
|---|---|
| Version 2 | Kho nguyên liệu, công thức định lượng món, giá vốn; khách hàng thân thiết (CRM); ca làm việc |
| Version 3 | Đặt bàn trước, gộp/tách bàn, QR gọi món tại bàn, giao hàng |
| Hạ tầng | Máy chủ nhỏ chạy trong quán (lưu vào file/SQLite trên ổ cứng) để **nhiều máy dùng chung dữ liệu** mà dữ liệu vẫn ở trong quán; in hóa đơn ra máy in nhiệt |
