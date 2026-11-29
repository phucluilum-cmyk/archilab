# ArchiLab – Phòng thực hành kiến trúc số

Từ nét vẽ đến không gian sống.

Học liệu số môn Công nghệ 10 (sách Kết nối tri thức), Bài 15 "Bản vẽ xây dựng".
Học sinh làm việc theo tổ: đọc bản vẽ nhà mẫu, tự dựng mặt bằng, xem ngôi nhà trong không gian 3D và tự kiểm tra.

Tác giả: Thầy Hồ Tấn Tài, Trường THPT Hà Huy Tập, TP. Hồ Chí Minh.

## Trong kho này có gì

| Tệp | Công dụng |
|---|---|
| `index.html` | Trang web: giao diện, phông chữ và 21 mô hình nội thất. Không cần máy chủ. |
| `three.min.js` | Thư viện 3D three.js r128, đặt cạnh `index.html`. |
| `.nojekyll` | Báo cho GitHub Pages phục vụ tệp nguyên trạng. |

## Đưa lên web bằng GitHub Pages

1. Vào kho này trên GitHub, mở **Settings → Pages**.
2. Ở mục **Build and deployment**, chọn **Source: Deploy from a branch**.
3. Chọn nhánh `main`, thư mục `/ (root)`, bấm **Save**.
4. Chờ khoảng một phút, tải lại trang Settings → Pages để lấy địa chỉ, dạng
   `https://<tên-tài-khoản>.github.io/<tên-kho>/`.

Mỗi lần thay `index.html` bằng bản mới và commit, trang tự cập nhật sau khoảng một phút.

## Dùng trong buổi học

1. Mở trang, bấm **Trang giáo viên** ở thanh trên.
2. Đặt **mã của giáo viên** (ít nhất 4 kí tự). Mã này mở đáp án và khoá trang giáo viên trên máy học sinh.
3. Nhập số phút, liên kết clip mở đầu nếu có, rồi bấm **Bốc đề ngẫu nhiên**.
4. Tiết 1 có thể đánh dấu **khoá đồ đạc, vật liệu và màu sắc** để học sinh tập trung vào tường và cửa.
5. Bấm **Sao chép liên kết buổi học** và gửi cho 4 tổ. Mở liên kết đó, máy các tổ có sẵn mã đề, số phút, clip và các thiết lập.
6. Mỗi tổ chọn số tổ, bấm **Nhận đề** ở trang Nhiệm vụ.

## Theo dõi trực tiếp và thu bài tự động (tuỳ chọn)

Cần một cơ sở dữ liệu Firebase Realtime Database của giáo viên:

1. Tạo dự án ở console.firebase.google.com, mở Realtime Database, bấm Create Database.
2. Ở thẻ Rules, dán `{"rules":{"xuong":{".read":true,".write":true}}}` rồi Publish.
3. Chép địa chỉ `https://...` ở đầu thẻ Data vào ô trên trang giáo viên, bấm Lưu địa chỉ.

Với quy tắc này, ai có địa chỉ đều đọc và ghi được bản vẽ của lớp. Không ghi thông tin cá nhân và bấm **Xoá dữ liệu buổi này** sau giờ học.

## Không có mạng

Tải `index.html` và `three.min.js` về, chép cả hai vào cùng một thư mục trên từng laptop và mở bằng Chrome hoặc Edge. Mọi chức năng đều chạy, trừ theo dõi trực tiếp.

## Ghi nhận

- Thư viện 3D: three.js r128 (giấy phép MIT), tệp `three.min.js`.
- Phông chữ: Be Vietnam Pro (SIL Open Font License), nhúng sẵn.
- Nội dung bài học bám theo sách giáo khoa Công nghệ 10, bộ Kết nối tri thức với cuộc sống.
