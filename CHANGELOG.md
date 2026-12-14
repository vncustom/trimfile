# Changelog

## 2026-11-21 (chưa đổi số phiên bản, vẫn 1.1)

### Thêm mới
- **Tiếng "ting" báo xong việc:** phát khi cắt hàng loạt hoặc join kết thúc (kể cả khi có file lỗi). Bấm Dừng thì không kêu.
- **Nút tua có giữ chuột:** dưới thanh timeline có 8 nút `◀ 10s`, `◀ 5s`, `◀ 1s`, `◀ 1f`, `1f ▶`, `1s ▶`, `5s ▶`, `10s ▶`. Bấm = tua 1 lần, giữ chuột = tua liên tục tới khi thả. Nút giây dùng seek nhanh khi giữ rồi seek chính xác khi thả; nút frame luôn seek chính xác.
- **Tổng thời lượng khi chọn nhiều clip:** chọn từ 2 file trở lên thì dưới danh sách hiện "Đã chọn N clip → tổng thời lượng sau khi join". Tổng là tổng các đoạn In→Out, tự cập nhật khi đổi Mark In/Out, đổi chọn hoặc xoá file.
- **Khung "Tính timecode"** ở góc dưới bên phải: nhập 2 trong 3 ô (Time 1, Time 2, Tổng) rồi bấm Tính (hoặc Enter) để ra ô còn lại. Tính theo frame (25 fps), báo lỗi khi kết quả âm hoặc sai định dạng.

### Thay đổi
- **Ô timecode (In / Out / Duration):** gõ toàn chữ số thì bỏ qua frame và đọc từ phải sang (2 số cuối = giây, 2 số trước = phút, phần còn lại = giờ). Ví dụ `1005` = 10:05:00, `10500` = 1 giờ 5 phút, `45` = 45 giây. Lưu ý: `130` giờ là 1 phút 30 giây (trước đây là 130 giây). Gõ có dấu `:` thì giữ nguyên cách cũ.
- **Join files gắn hậu tố:** tên file join (tự đặt hoặc do bạn gõ) giờ được gắn "Hậu tố tên file" như khi cắt. Khi để trống tên, mặc định là tên file đầu + hậu tố (không còn `_join` cố định).
- **Thêm file thì cue file mới:** sau khi thêm file hoặc thư mục, file mới thêm đầu tiên được chọn và nạp vào khung xem trước, danh sách tự cuộn tới đó.
- **Chọn nhiều clip:** khung xem trước cue clip cuối cùng trong số đã chọn (trước đây là clip đầu).
- **Mặc định bỏ tick "Lưu cùng thư mục file gốc"** (giá trị đã lưu trong `config.json` vẫn được giữ).
- Cập nhật hướng dẫn (F1) và dòng gợi ý dưới ô timecode cho khớp các thay đổi trên.
