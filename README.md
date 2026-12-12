# Chuyến Xe An Toàn

Trang web miễn phí giúp **tài xế xe ôm công nghệ** kiểm tra số điện thoại khách có nguy cơ lừa đảo, và giúp **khách đi xe** kiểm tra số điện thoại hoặc biển số xe của tài xế trước khi lên xe.

🔗 **Dùng thử:** https://baokhanh69420-boop.github.io/Chuyenxeantoan/

## Tính năng

- **Hai chế độ trong một trang:** nút chuyển "Tôi là tài xế" / "Tôi là khách".
  - Tài xế: nhập số điện thoại khách.
  - Khách: nhập số điện thoại hoặc biển số xe (nhập kiểu `59X1-123.45`, `59x112345` đều nhận).
- **Dữ liệu tách riêng** cho tài xế và cho khách, lưu trong Google Sheets, không cần máy chủ.
- **Kết quả theo ba mức:** 🔴 nguy cơ cao, 🟡 cẩn thận, 🟢 chưa có báo cáo.
- **Form báo cáo:** người dùng gửi báo cáo, lưu vào tab riêng trong Google Sheets để người quản trị duyệt trước khi đưa vào danh sách tra cứu.
- **Chạy nhanh, dùng được khi mạng yếu:** lưu danh sách trong máy, có chế độ offline.
- **Cài như ứng dụng (PWA):** thêm vào màn hình chính trên Android và iPhone, có thể đóng gói thành APK.
- Một file `index.html`, không dùng thư viện hay framework, giao diện chữ lớn cho điện thoại.

## Cấu trúc dự án

| File | Vai trò |
|---|---|
| `index.html` | Toàn bộ giao diện và mã xử lý |
| `sw.js` | Service worker: lưu trang để mở nhanh và chạy offline |
| `manifest.json` | Thông tin ứng dụng để cài lên màn hình chính |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | Biểu tượng ứng dụng |

## Cách thiết lập

### 1. Tạo Google Sheets

Tạo một file với hai tab (hàng 1 là tiêu đề, viết thường, đúng chính tả):

**Tab `TaiXe`** (số điện thoại khách có vấn đề):

```
sdt | muc_do | ghi_chu | so_bao_cao
```

**Tab `Khach`** (tài xế/xe có vấn đề, mỗi dòng điền SĐT, biển số, hoặc cả hai):

```
sdt | bien_so | muc_do | ghi_chu | so_bao_cao
```

- `muc_do`: `cao`, `trung binh` hoặc `thap`.
- Cột `sdt`: định dạng **Văn bản thuần túy** để không mất số 0 đầu.

### 2. Xuất bản từng tab ra CSV

**Tệp → Chia sẻ → Xuất bản lên web**, chọn **từng tab** (không chọn "Toàn bộ tài liệu"), định dạng **CSV**. Làm cho cả hai tab và copy hai link.

> Chỉ xuất bản hai tab dữ liệu chính. **Không xuất bản** các tab báo cáo (`BaoCao`, `BaoCao_Khach`) vì chứa báo cáo chưa được duyệt.

### 3. Tạo Apps Script nhận báo cáo

Trong Google Sheet: **Tiện ích mở rộng → Apps Script**, dán mã sau:

```javascript
function doPost(e) {
  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var d = JSON.parse(e.postData.contents);
  var note = String(d.ghi_chu || "").slice(0, 300);
  var sdt = String(d.sdt || "").replace(/\D/g, "").slice(0, 11);
  if (note.length < 5) return ContentService.createTextOutput("ok");

  if (d.loai === "khach") {
    var bs = String(d.bien_so || "").toUpperCase().replace(/[^A-Z0-9]/g, "").slice(0, 10);
    if (sdt.length < 9 && bs.length < 5) return ContentService.createTextOutput("ok");
    var k = ss.getSheetByName("BaoCao_Khach") || ss.insertSheet("BaoCao_Khach");
    if (k.getLastRow() === 0) k.appendRow(["thoi_gian", "sdt", "bien_so", "ghi_chu"]);
    k.appendRow([new Date(), sdt ? "'" + sdt : "", bs ? "'" + bs : "", note]);
  } else {
    if (sdt.length < 9) return ContentService.createTextOutput("ok");
    var t = ss.getSheetByName("BaoCao") || ss.insertSheet("BaoCao");
    if (t.getLastRow() === 0) t.appendRow(["thoi_gian", "sdt", "ghi_chu"]);
    t.appendRow([new Date(), "'" + sdt, note]);
  }
  return ContentService.createTextOutput("ok");
}
```

Triển khai: **Triển khai → Ứng dụng web**, "Thực thi dưới tên: Tôi", "Ai có quyền truy cập: Bất kỳ ai". Copy link dạng `https://script.google.com/macros/s/.../exec`.

Khi sửa mã sau này, chọn **Quản lý triển khai → Phiên bản mới** để link cũ chạy mã mới.

### 4. Điền cấu hình vào `index.html`

```javascript
const SHEET_CSV_URL       = "link CSV tab TaiXe";
const SHEET_CSV_URL_KHACH = "link CSV tab Khach";
const REPORT_URL          = "link Apps Script (.../exec)";

const CONTACT = {
  email: "",
  zalo:  "",
  phone: ""
};
```

Để trống link thì trang chạy bằng dữ liệu mẫu. Ô liên hệ nào để trống sẽ không hiện.

### 5. Đưa lên mạng

Đặt tất cả file vào cùng một thư mục trên host tĩnh, ví dụ **GitHub Pages** (Settings → Pages → chọn nhánh `main`, thư mục `/ (root)`), Netlify hay Cloudflare Pages. Cần HTTPS để dùng chế độ offline và nút cài ứng dụng.

## Quy trình duyệt báo cáo

1. Người dùng gửi báo cáo từ form, dòng mới xuất hiện trong tab `BaoCao` hoặc `BaoCao_Khach`.
2. Người quản trị đọc, thấy đáng tin thì chép sang tab `TaiXe` hoặc `Khach`.
3. Vài phút sau trang tự cập nhật dữ liệu mới.

Báo cáo không tự động vào danh sách tra cứu, nhằm tránh việc gắn nhãn nhầm hoặc báo cáo trả đũa.

## Giới hạn cần biết

- Trang tải **cả danh sách** về máy, nên phù hợp với danh sách vừa và nhỏ (khoảng vài chục nghìn dòng trở xuống). Khi danh sách lớn hơn, nên chuyển sang cơ sở dữ liệu như Supabase hoặc Firebase.
- Google Sheets cập nhật bản xuất bản sau vài phút, không tức thì.
- Chống spam chỉ ở mức đơn giản (ô ẩn chống bot, chờ 30 giây giữa hai lần gửi). Cần duyệt báo cáo thủ công.
- Kết quả chỉ mang tính tham khảo. Không có trong danh sách không có nghĩa là an toàn tuyệt đối.

## Quyền riêng tư và trách nhiệm

Danh sách chứa số điện thoại và biển số của người khác, và việc gắn nhãn sai có thể ảnh hưởng đến sinh kế hay danh dự của họ. Người quản trị nên:

- Chỉ đưa vào danh sách những báo cáo đã được xác minh.
- Có kênh tiếp nhận và xử lý khiếu nại, đề nghị gỡ thông tin.
- Tuân thủ quy định pháp luật hiện hành về bảo vệ dữ liệu cá nhân.

## Đóng gói thành ứng dụng Android

Dự án đã có sẵn `manifest.json` và service worker nên có thể dùng [PWABuilder](https://www.pwabuilder.com) để tạo file `.apk`/`.aab`. Để ứng dụng chạy toàn màn hình, cần đặt trang ở gốc tên miền (ví dụ tên miền riêng) để xác minh quyền sở hữu.

## Đóng góp

Mọi góp ý và báo lỗi đều được hoan nghênh, bạn có thể mở một [Issue](../../issues) trên repository này.
