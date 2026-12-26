# Check người tìm việc — 10 tỉnh

Web kiểm tra tín hiệu người tìm việc từ các nhóm Facebook việc làm, chia **tab riêng từng tỉnh** để người check trên máy Windows mở từng bài/bình luận và tick "đã check".

Thứ tự tab: Hà Nam, Ninh Bình, Nam Định, Hưng Yên, Thái Bình, Thanh Hoá, Nghệ An, Sơn La, Hoà Bình, Điện Biên.
Mỗi tab hiện số tín hiệu / P1 / chưa check. Hưng Yên, Thái Bình, Thanh Hoá đang **quét dở do Facebook security check** — web ghi rõ cảnh báo trên 3 tab đó, số dòng hiện tại chưa đủ, chờ gỡ check rồi quét bù.

## Cấu trúc repo

- `index.html` — web chính, **data 10 tỉnh đã nhúng sẵn** nên mở trực tiếp dạng file vẫn chạy, không cần server.
- `data/<tinh-khong-dau>.json` + `data/<tinh-khong-dau>.csv` — data từng tỉnh (`ha-nam`, `ninh-binh`, `nam-dinh`, `hung-yen`, `thai-binh`, `thanh-hoa`, `nghe-an`, `son-la`, `hoa-binh`, `dien-bien`). Cột CSV: `ngay,ten,loai,nhu_cau,group,khu_vuc,tang,link_bai,link_binh_luan,ghi_chu`.
- `data.json` + `data.csv` ở thư mục gốc — bản Hà Nam, giữ tương thích bản cũ.
- `README.md` — file này.

## Cách mở trên Windows

1. Clone repo (public): `git clone https://github.com/Hoantech/checktimviec.git` hoặc bấm **Code → Download ZIP** trên GitHub rồi giải nén. Dùng GitHub Desktop cũng được.
2. Mở `index.html` bằng Chrome/Edge (nhấp đúp file là chạy).
3. Chọn tab tỉnh, bấm **Mở Facebook** ở mỗi dòng để nhảy tới đúng bài/bình luận (tab mới; ưu tiên link bình luận), xem xong tick ô **đã check**.
4. Lọc theo ngày, tầng P1/P2/P3/Loại, đã/chưa check; ô tìm kiếm tìm **không dấu** trong tên, nhu cầu, group, khu vực, ghi chú.

## Tick đã check

- Tick lưu trong trình duyệt của chính máy đó (localStorage), khóa theo link bài/bình luận, riêng từng tỉnh. Hà Nam giữ nguyên khóa cũ `checked-ha-nam-v1` nên tick cũ không mất khi cập nhật bản tab tỉnh.
- Đổi máy / đổi trình duyệt / xóa dữ liệu trình duyệt thì tick không theo sang. Tick trên bản GitHub này không đồng bộ hai chiều với web Muse.

## Cập nhật

Muse quét mỗi giờ: Hà Nam luôn quét; các tỉnh còn lại luân phiên theo vòng để tránh Facebook chặn tần suất/security check. Có tín hiệu mới không trùng thì cập nhật `index.html` + `data/<tinh>.json/.csv` và push lên repo này.
Người check chỉ cần `git pull` (hoặc Pull trong GitHub Desktop; nếu tải ZIP thì tải lại bản mới) để lấy data mới — tick cũ vẫn giữ vì khóa theo link.
