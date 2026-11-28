# BÀI TẬP THỰC HÀNH: THIẾT KẾ MÀN HÌNH ĐÁNH GIÁ (RATING & FEEDBACK)

* **Mã bài tập:** `HCM-KS26-CNTT2_IT103_Session01_Ex09`
* **Sinh viên thực hiện:** Lê Gia Bảo
* **Lớp:** HCM-KS26-CNTT2

---

## PHẦN 1: BẢNG PHÂN TÍCH 4 TÌNH HUỐNG KIỂM THỬ

| Tình huống | Kết quả gửi | Giải thích ngắn gọn |
| :--- | :--- | :--- |
| **Tình huống A** (5 sao, không lý do, không nhận xét) | **Gửi được** | Đã chọn số sao (5 sao) và mức từ 4–5 sao không bắt buộc chọn lý do hay viết nhận xét. |
| **Tình huống B** (2 sao, chưa chọn lý do) | **Không gửi được** | Chấm từ 1–3 sao bắt buộc phải chọn ít nhất 1 lý do trước khi gửi đánh giá. |
| **Tình huống C** (3 sao, đã chọn 'Món nguội', nhận xét 215 ký tự) | **Không gửi được** | Dù đã chọn đủ lý do nhưng phần nhận xét dài 215 ký tự, vượt giới hạn cho phép 15 ký tự ($215 - 200 = 15$). |
| **Tình huống D** (Mở đơn sau 49 giờ) | **Không gửi được** | Đơn hàng đã quá thời hạn 48 giờ kể từ lúc giao thành công nên tính năng đánh giá bị khóa. |

---

## PHẦN 2: SƠ ĐỒ USER FLOW NGẮN (6 hình chữ nhật + 2 hình thoi = 8 khối)

```text
       [1. Mở màn hình Đánh giá đơn hàng]
                       │
                       ▼
             ◆ 2. Đã quá 48 giờ? ◆
               /               \
          (Có / Quá hạn)    (Chưa quá 48h)
             /                   \
            ▼                     ▼
[3. Báo hết hạn đánh giá]  [4. Chọn sao, lý do, nhận xét] ──(Bấm "Bỏ qua")──┐
            │                     │                                          │
            │                (Bấm "Gửi")                                     │
            │                     ▼                                          │
            │      ◆ 5. Từ 1–3 sao mà chưa chọn lý do? ◆                     │
            │            /                       \                           │
            │        (Có)                      (Không)                       │
            │          /                           \                         │
            │         ▼                             ▼                        │
            │  [6. Hiện câu nhắc chọn lý do]  [7. Gửi đánh giá thành công]   │
            │         │                             │                        │
            │  (Quay lại bước 4)                    │                        │
            │                                       │                        │
            └──────────────────┬────────────────────┘                        │
                               ▼                                             │
                     [8. Về Trang chủ] ◄─────────────────────────────────────┘
```

*Ghi chú khi vẽ lên FigJam:*
* Sử dụng đúng 8 khối: 2 hình thoi điều kiện (`Đã quá 48 giờ?` và `Từ 1–3 sao mà chưa chọn lý do?`) và 6 hình chữ nhật.
* Tất cả các nhánh đều hội tụ về ô số `[8. Về Trang chủ]` hoặc quay vòng hợp lệ về bước `[4]`, đảm bảo không có nhánh cụt.

---

## PHẦN 3: WIREFRAME MÀN HÌNH ĐÁNH GIÁ (ĐEN - TRẮNG - XÁM)

### 1. Microcopy nhắc chọn lý do (Ứng dụng Heuristic #9)
* **Câu nhắc:** `Vui lòng chọn ít nhất 1 lý do để quán cải thiện nhé!`
* **Độ dài thực tế:** **54 / 60 ký tự** (tính cả khoảng trắng và dấu câu).

### 2. Bố cục Wireframe Low-Fidelity (375 x 812 px)

```text
┌─────────────────────────────────────────┐
│  Đánh giá đơn hàng              [Bỏ qua]│  <- Header: Nút "Bỏ qua" góc phải (Heuristic #3)
├─────────────────────────────────────────┤
│  Quán Cơm Gà Ngon                       │
│  Bữa ăn của bạn hôm nay thế nào?        │
│                                         │
│      ★      ★      ☆      ☆      ☆      │  <- Cụm 5 ngôi sao (Ví dụ đang chọn 2 sao)
│               Tạm ổn (2/5)              │
├─────────────────────────────────────────┤
│  Điều gì làm bạn chưa hài lòng?         │  <- Vùng lý do (Chỉ hiện khi chọn 1–3 sao)
│  [!] Vui lòng chọn ít nhất 1 lý do để   │  <- Câu nhắc lỗi màu xám đậm #424242 (54 ký tự)
│      quán cải thiện nhé!                │
│                                         │
│  [ Món nguội ]      [ Giao chậm ]       │  <- Các thẻ lý do (Chip) viền xám #757575
│  [ Thiếu món ]      [ Đóng gói chưa tốt]│
│  [ Lý do khác ]                         │
├─────────────────────────────────────────┤
│  Nhận xét thêm (không bắt buộc)         │
│  ┌───────────────────────────────────┐  │
│  │ Nhập chia sẻ của bạn...           │  │  <- Ô nhập liệu nền xám nhạt #F5F5F5
│  │                                   │  │
│  │                             0/200 │  │  <- Bộ đếm ký tự góc phải dưới (Heuristic #5)
│  └───────────────────────────────────┘  │
│                                         │
│  ┌───────────────────────────────────┐  │
│  │           Gửi đánh giá            │  │  <- Nút CTA đáy màn hình (Nền đen #222222,
│  └───────────────────────────────────┘  │     chữ trắng, cao 48dp - đạt chuẩn ≥48x48dp)
└─────────────────────────────────────────┘
```

### 3. Ghi chú thông số thiết kế
* **Bảng màu:** Chỉ dùng các sắc độ trung tính: Trắng (`#FFFFFF`), Xám nhạt (`#F5F5F5`), Xám viền (`#757575`, `#BDBDBD`), và Đen (`#222222`).
* **Vùng chạm (Touch Target):** Nút **Gửi đánh giá** có kích thước `343 x 48 dp` và nút **Bỏ qua** có vùng bấm `≥ 48 x 48 dp` để người dùng dễ thao tác.