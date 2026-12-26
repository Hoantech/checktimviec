# Check người tìm việc Hà Nam

Web kiểm tra tín hiệu người tìm việc Hà Nam từ các nhóm Facebook việc làm, để người check trên máy Windows mở từng bài/bình luận và tick "đã check".

## Cách mở trên Windows

1. Đăng nhập GitHub bằng tài khoản được mời vào repo private này (hoặc tài khoản chủ repo), clone repo về máy, ví dụ bằng GitHub Desktop hoặc lệnh `git clone <link repo>`.
2. Mở file `index.html` bằng Chrome/Edge. Data đã nhúng sẵn trong `index.html` nên mở trực tiếp dạng file vẫn chạy; nếu chạy qua GitHub Pages/server local thì web tự đọc `data.json` mới nhất cùng thư mục.
3. Bấm nút **Mở** ở mỗi dòng để nhảy tới đúng bài/bình luận Facebook (tab mới), xem xong tick ô **đã check**.

## Tick đã check

- Tick được lưu trong trình duyệt của chính máy đó (localStorage), theo link bài/bình luận. Đổi máy/đổi trình duyệt/xóa dữ liệu trình duyệt thì tick không theo sang.
- Tick trên bản GitHub này không đồng bộ hai chiều với web Muse.

## Cập nhật mỗi giờ

Muse quét các nhóm việc làm Hà Nam chính mỗi 1 giờ, có tín hiệu mới không trùng thì cập nhật `data.json`, `data.csv`, `index.html` trong repo này. Người check chỉ cần `git pull` (hoặc Pull trong GitHub Desktop) để lấy bản mới; tick cũ vẫn giữ vì khóa theo link.

## Lọc và tìm

Lọc theo ngày, tầng P1/P2/P3/Loại, đã check/chưa check; ô tìm kiếm tìm trong nhu cầu, group, khu vực, ghi chú. Bộ đếm ở đầu trang cho biết còn bao nhiêu chưa check.
