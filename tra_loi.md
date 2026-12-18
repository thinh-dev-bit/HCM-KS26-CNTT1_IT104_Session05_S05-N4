# Trả lời bài tập S05-N4 — Phông chữ cho hai trang của tiệm may áo dài

## 1. Số tệp phông tải về ở thẻ Network (lọc Font, tắt bộ nhớ đệm)

- **Trang `index.html`:** tải về **5 tệp** `.woff2` từ `fonts.gstatic.com`:
  1. `or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J_HWTA.woff2` (`Literata`, weight `700`, bảng chữ `latin`)
  2. `or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J_7WTFCW.woff2` (`Literata`, weight `700`, bảng chữ `vietnamese`)
  3. `wlpwgwvFAVdoq2_v-6QU.woff2` (`Lexend`, weight `400` và `500`, bảng chữ `latin`)
  4. `wlpwgwvFAVdoq2_v9KQU4Wc.woff2` (`Lexend`, weight `400` và `500`, bảng chữ `vietnamese`)
  5. `wlpwgwvFAVdoq2_v9aQU4Wc.woff2` (`Lexend`, weight `400` và `500`, bảng chữ `latin-ext`)

- **Trang `dat-lich.html`:** tải về **6 tệp** `.woff2` từ `fonts.gstatic.com` (gồm cả 5 tệp như trang `index.html` và thêm 1 tệp `Literata` bảng chữ `latin-ext`):
  1. `or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J_HWTA.woff2` (`Literata`, weight `700`, bảng chữ `latin`)
  2. `or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J_7WTFCW.woff2` (`Literata`, weight `700`, bảng chữ `vietnamese`)
  3. `or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J__WTFCW.woff2` (`Literata`, weight `700`, bảng chữ `latin-ext`)
  4. `wlpwgwvFAVdoq2_v-6QU.woff2` (`Lexend`, weight `400` và `500`, bảng chữ `latin`)
  5. `wlpwgwvFAVdoq2_v9KQU4Wc.woff2` (`Lexend`, weight `400` và `500`, bảng chữ `vietnamese`)
  6. `wlpwgwvFAVdoq2_v9aQU4Wc.woff2` (`Lexend`, weight `400` và `500`, bảng chữ `latin-ext`)

- **Giải thích:**
  - Số tệp phông không bằng số độ đậm đã nhúng (`Lexend` 400, 500 và `Literata` 700) vì Google Fonts tách mỗi phông thành nhiều tệp theo bảng ký tự (`latin`, `latin-ext`, `vietnamese`, `cyrillic`, `greek`...) và trình duyệt chỉ tải các bảng ký tự mà trang thực sự sử dụng; đồng thời mỗi tệp `.woff2` của `Lexend` phủ cả hai độ đậm `400` và `500`.
  - Trang `dat-lich.html` tải nhiều hơn `index.html` 1 tệp (`Literata` `latin-ext`) vì tiêu đề `<h1>Đặt lịch đo áo dài</h1>` có chữ `Đ`/`đ` (`U+0110`/`U+0111`) nằm trong phạm vi `unicode-range` của khối `latin-ext` (khai báo sau `vietnamese` trong CSS của Google Fonts), còn các tiêu đề trên `index.html` không dùng chữ `Đ`/`đ`.

## 2. Rendered Fonts đo được trên trình duyệt (DevTools → Elements → Computed → Rendered Fonts)

| Phần tử | Trang | Rendered Fonts đo được | Ghi chú |
|---|---|---|---|
| `h1` ("Tiệm may áo dài Lụa Mây") | `index.html` | `Literata` (Network resource) | `font-weight: 700` |
| `h1` ("Đặt lịch đo áo dài") | `dat-lich.html` | `Literata` (Network resource) | `font-weight: 700` |
| Liên kết "Đặt lịch đo" (`nav a`) | `index.html`, `dat-lich.html` | `Lexend` (Network resource) | `font-weight: 500` |
| Ô "Kiểu áo" (`th`) | `index.html` | `Lexend` (Network resource) | `font-weight: 500` |
| Nhãn "Họ tên" (`label[for="ho-ten"]`) | `dat-lich.html` | `Lexend` (Network resource) | `font-weight: 500` |
| Ô nhập "Họ tên" (`input#ho-ten`) | `dat-lich.html` | `Arial` (Local file — trên Chrome/Edge Windows khi nhập văn bản) | Khác phông với nhãn "Họ tên" *(nếu để trống ô nhập thì chưa có ký tự nào được vẽ; trên hệ điều hành khác sẽ hiển thị phông hệ thống mặc định tương ứng)* |

### Vì sao ô nhập "Họ tên" có phông khác với nhãn "Họ tên"?

- Nhãn `<label for="ho-ten">` là phần tử văn bản thông thường nên **tự kế thừa** `font-family: 'Lexend', Arial, sans-serif;` từ `body`, do đó hiển thị bằng phông `Lexend`.
- Ngược lại, các điều khiển biểu mẫu (`<input>`, `<select>`, `<textarea>`, `<button>`) **không tự kế thừa `font-family` từ `body`** vì bảng kiểu mặc định của trình duyệt (*user-agent stylesheet*) đặt trực tiếp phông hệ thống riêng (ví dụ `Arial` trên Chrome Windows) lên thẻ `<input>`. Do quy tắc chọn trực tiếp phần tử luôn thắng giá trị kế thừa, ô nhập "Họ tên" được vẽ bằng `Arial` (phông cục bộ của trình duyệt) thay vì `Lexend`.
