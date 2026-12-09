# HELIX · 27SS Fabric Control

Ứng dụng **một file duy nhất** (`index.html`) — không có file `.js` nào. Chạy trên **GitHub Pages**, lưu dữ liệu ở **Supabase**.

- Phải đăng nhập (Supabase Auth) mới thấy dữ liệu.
- Mọi chỉnh sửa (Add PO, sửa dòng, upload Excel, ảnh bảng giá…) tự động lưu lên Supabase sau ~1 giây. Góc trên có chỉ báo `Saved hh:mm`.
- Dữ liệu **không** nằm trong repo; file `index.html` chỉ chứa giao diện + logic.
- Nút **Backup** tải toàn bộ dữ liệu về dạng `.json` (cùng định dạng với `helix-seed.json`).

## Cài đặt (làm 1 lần)

### 1. Supabase
1. Tạo project tại supabase.com.
2. **SQL Editor → New query**, dán toàn bộ `supabase/schema.sql` → **Run**.
3. **Authentication → Sign In / Providers → Email**: **tắt "Allow new users to sign up"** (rất quan trọng, nếu không ai cũng tự đăng ký được).
4. **Authentication → Users → Add user → Create new user**: nhập email + mật khẩu cho từng người dùng (tick *Auto Confirm User*).
5. **Project Settings → API**: copy **Project URL** và **anon public key**.

### 2. Điền cấu hình vào `index.html`
Mở `index.html` (có thể sửa ngay trên github.com bằng nút ✏️), tìm khối `HELIX_CONFIG` ở đầu `<body>`:

```js
window.HELIX_CONFIG={
  SUPABASE_URL:'https://xxxxxxxx.supabase.co',
  SUPABASE_ANON_KEY:'eyJ...'
};
```
Chỉ dùng **anon public key**. Tuyệt đối **không** dán `service_role` key.

### 3. Đưa lên GitHub Pages
1. Tạo repo mới (ví dụ `helix-27ss`), upload `index.html`, `.nojekyll`, `.gitignore`, `README.md`, thư mục `supabase/`.
2. **Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `(root)` → Save**.
3. Sau ~1 phút trang chạy tại `https://<tên-github>.github.io/helix-27ss/`.

> Gói GitHub Free chỉ cho Pages với repo **public**. Vì repo không chứa số liệu nên vẫn ổn, nhưng nếu muốn repo private thì cần gói Pro/Team.

### 4. Nạp dữ liệu ban đầu (1 lần)
1. Mở trang, đăng nhập.
2. Vì Supabase còn trống nên app hiện màn hình *"No data in Supabase yet"* → chọn file **`helix-seed.json`** (file này giữ trên máy bạn, **đừng** commit lên GitHub). Chờ thanh tiến trình chạy xong là vào app.

## Dùng nhiều người cùng lúc
Mỗi phần dữ liệu (SPL, FBO, PO, …) có số phiên bản. Nếu hai người sửa cùng một phần, người lưu sau sẽ thấy thanh cảnh báo: **Reload** (lấy bản của người kia) hoặc **Keep mine & overwrite**. Dữ liệu chỉ được nạp khi mở/tải lại trang (chưa có cập nhật trực tiếp theo thời gian thực).

## Sao lưu
Supabase gói Free không có backup tự động theo ngày → thỉnh thoảng bấm **Backup** để giữ một bản. Muốn khôi phục: xoá các dòng trong bảng `helix_state` (Table Editor), mở lại app, chọn file backup ở màn hình nạp dữ liệu.
