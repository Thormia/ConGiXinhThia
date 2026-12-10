# Con Gì Xinh Thía?

Game mô phỏng nuôi dưỡng 2D chạy trên trình duyệt. Bạn là **Zib**, một người ngoài hành tinh đến từ hành tinh Zorb, vừa nhận nuôi một con người từ Trạm Cứu hộ Thiên hà. Không ai trên Zorb biết loài người cần gì, và mỗi con người lại nói một thứ tiếng riêng.

Con tàu được vẽ dạng mặt cắt với sáu phòng trên cùng một màn hình. Quan sát biểu hiện, đoán nghĩa những từ lạ, nấu ăn, dỗ dành, dạy dỗ, và đưa con người đi hết một đời.

## Chơi ngay

- Bản trên GitHub Pages: https://thormia.github.io/ConGiXinhThia/ (cần bật Pages, xem bên dưới)
- Hoặc tải `index.html` về và mở bằng trình duyệt (Chrome, Edge, Firefox, Safari).

## Có gì trong game

- **13 chỉ số**: 5 chỉ số tình trạng (Sức khỏe, No bụng, Sạch sẽ, Năng lượng, Vui vẻ) và 8 chỉ số tính cách.
- **Ngôn ngữ ngẫu nhiên**: mỗi con người nói một thứ tiếng riêng. Sổ tay chỉ đúng với con người đang nuôi.
- **Nấu ăn**: 12 nguyên liệu (5 loại hiếm chỉ có qua sự kiện), 5 cách chế biến, 187 món. Mỗi con người có một món ruột và một thứ ghét.
- **Gắn kết và ký ức**: cách bạn đối xử quyết định con người lớn lên ra sao.
- **Tương tác hằng ngày**: trò chuyện, ôm, khen, chơi đùa, dạy dỗ, tâm sự, nhắc nhở. Phản ứng tùy gắn kết, tính cách và tuổi.
- **Sự kiện có cutscene**, tiệc sinh nhật, kiểm kê của Bộ với mini game, cửa hàng quần áo và nâng cấp tàu.
- **30 kết thúc** (gồm 5 kết thúc "dark") và **99 thành tựu**.
- 400 cái tên ngẫu nhiên, nhạc nền tự tạo, tua nhanh thời gian.
- Một lần nuôi trọn đời kéo dài khoảng 1 tiếng 30 trở lên.

## Cách chơi

- Bấm vào đồ vật để Zib bay tới và dùng nó.
- Bấm vào con người để đưa món đang cầm. Khi tay không, bấm vào nó để mở bảng tương tác.
- Tắt **công tắc mặt trời** trong buồng lái để con người lên giường ngủ, rồi bấm **Kết thúc ngày**.
- Phím tắt: `F` tua nhanh, mũi tên trái/phải để lật trang, `Enter` hoặc phím cách để đọc tiếp cutscene, `Esc` để bỏ qua.

## Mã nguồn

Toàn bộ game nằm trong một file `index.html`: HTML, CSS và JavaScript thuần, không cần build, không thư viện ngoài. Mọi hình ảnh đều là SVG vẽ bằng code, nhạc nền và âm thanh được tạo bằng Web Audio API. Chỉ có font chữ (Baloo 2, Nunito) tải từ Google Fonts.

Tiến trình, thành tựu và sách nấu ăn được lưu trong `localStorage` của trình duyệt.

## Đưa lên GitHub Pages

1. Vào **Settings → Pages** của repo.
2. Mục **Build and deployment**: Source chọn **Deploy from a branch**, Branch chọn **main** và **/ (root)**, rồi **Save**.
3. Sau 1–2 phút, game có ở `https://thormia.github.io/ConGiXinhThia/`.

GitHub Pages với tài khoản miễn phí yêu cầu repo ở chế độ **Public**.
