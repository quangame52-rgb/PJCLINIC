
# PJ CLINIC Landing Page

Landing page cho chiến dịch "Tặng liệu trình Aqua Skin Detox" của PJ CLINIC.
Được thiết kế theo phong cách Clinic/Spa (Sang trọng, Tin cậy) với HTML/CSS thuần để tối ưu tốc độ và độ ổn định.

## Cấu trúc thư mục

- `index.html`: Chứa toàn bộ mã nguồn (HTML, CSS, JS). Không cần cài đặt `node_modules` hay build tools.

## Hướng dẫn Deploy lên Vercel

Dự án này là **Static Site** (không dùng framework), nên việc deploy cực kỳ đơn giản.

1. **Đẩy code lên GitHub**:
   - Tạo repo mới trên GitHub.
   - Upload file `index.html` và `README.md`.

2. **Vào Vercel**:
   - Chọn **"Add New..."** -> **"Project"**.
   - Import Repository vừa tạo.

3. **Cấu hình Deploy**:
   - **Framework Preset**: Chọn **"Other"** (hoặc để trống/No Framework).
   - **Build Command**: Để trống.
   - **Output Directory**: Để trống (hoặc nhập `.` nếu cần).
   - Nhấn **Deploy**.

## Hướng dẫn Cấu hình Google Sheets (QUAN TRỌNG)

Để form đăng ký lưu dữ liệu vào Google Sheet của bạn, bạn cần thực hiện các bước sau (Vì đây là web tĩnh HTML, không có backend riêng):

1. **Mở Google Sheet**:
   - Mở Sheet có ID `1AqaBCPYmQqcX7O1MOcvuZAWGa5YKWiqSjAi_2W4Y-vA`.
   - Đảm bảo có Tab tên là **`TTPJ`**.
   - Đảm bảo hàng đầu tiên (Header) có các cột: `Timestamp`, `name`, `email`, `phone`.

2. **Tạo Google Apps Script**:
   - Trong Google Sheet, chọn **Tiện ích mở rộng (Extensions)** > **Apps Script**.
   - Xóa code cũ và dán đoạn code sau vào:

```javascript
var sheetName = 'TTPJ';
var scriptProp = PropertiesService.getScriptProperties();

function intialSetup () {
  var activeSpreadsheet = SpreadsheetApp.getActiveSpreadsheet();
  scriptProp.setProperty('key', activeSpreadsheet.getId());
}

function doPost (e) {
  var lock = LockService.getScriptLock();
  lock.tryLock(10000);

  try {
    var doc = SpreadsheetApp.openById(scriptProp.getProperty('key'));
    var sheet = doc.getSheetByName(sheetName);

    var headers = sheet.getRange(1, 1, 1, sheet.getLastColumn()).getValues()[0];
    var nextRow = sheet.getLastRow() + 1;

    var newRow = headers.map(function(header) {
      if (header === 'Timestamp') return new Date();
      return e.parameter[header];
    });

    sheet.getRange(nextRow, 1, 1, newRow.length).setValues([newRow]);

    return ContentService
      .createTextOutput(JSON.stringify({ 'result': 'success', 'row': nextRow }))
      .setMimeType(ContentService.MimeType.JSON);
  }

  catch (e) {
    return ContentService
      .createTextOutput(JSON.stringify({ 'result': 'error', 'error': e }))
      .setMimeType(ContentService.MimeType.JSON);
  }

  finally {
    lock.releaseLock();
  }
}
```

3. **Lưu và Setup**:
   - Nhấn icon **Save**.
   - Chạy hàm `intialSetup` lần đầu tiên (Chọn hàm `intialSetup` trên thanh công cụ và nhấn **Run**). Bạn sẽ cần cấp quyền truy cập.

4. **Deploy (Triển khai)**:
   - Nhấn nút **Deploy (Triển khai)** > **New deployment (Tùy chọn triển khai mới)**.
   - Select type: **Web app**.
   - Description: "PJ Clinic Form".
   - Execute as: **Me (Tôi)**.
   - Who has access (Ai có quyền truy cập): **Anyone (Bất kỳ ai)**. -> *Bước này rất quan trọng để web không cần đăng nhập*.
   - Nhấn **Deploy**. Copy đường dẫn **Web App URL**.

5. **Dán URL vào index.html**:
   - Mở file `index.html`.
   - Tìm dòng `const SCRIPT_URL = '';`
   - Dán URL vừa copy vào giữa dấu ngoặc kép. Ví dụ: `const SCRIPT_URL = 'https://script.google.com/macros/s/AKfycby.../exec';`

## Tính năng kỹ thuật

- **No dependencies**: Chạy ngay lập tức trên mọi trình duyệt.
- **Responsive**: Tương thích hoàn toàn Desktop & Mobile.
- **Sticky Header**: Thanh điều hướng bám dính khi cuộn.
- **Countdown Timer**: Đếm ngược 15 phút.
- **Before/After Slider**: Tính năng so sánh ảnh trước sau.
- **Form Validation**: Kiểm tra số điện thoại 10 số.
