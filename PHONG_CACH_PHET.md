# Phong cách hình ảnh kênh Phệt — tài liệu tham chiếu cho Claude

Claude không xem được kênh Phệt (facebook.com/phetphotphet) nên tài liệu này mô tả
chi tiết những gì Muse đã xem trực tiếp, kèm 3 khung hình mẫu tự vẽ
(`tham_chieu_phong_cach/`) minh họa bố cục, màu, phụ đề và nhãn chữ.
Yêu cầu của Thưởng: **hình ảnh giống kênh Phệt nhất có thể**, giữ hai nhân vật
gốc của kênh Mật Mã Khoa Học, không sao chép nhân vật Phệt.

## Kênh gốc trông thế nào

- Trang "Phệt", 24K người theo dõi, 11 reel. Video viral nhất "Bốn thằng hai
  cái quần" dài 1:54, 7,5 triệu lượt xem. Các reel khác 25K–880K view:
  hook tình huống quyết định lượt xem, không phải kỹ thuật.
- Nhân vật chính mặt trắng tròn, tóc đen dựng, nét viền đen dày, màu phẳng.
  Nhân vật phụ thay theo truyện. Biểu cảm phóng đại kiểu truyện tranh.
- Nền 2.5D/3D low-poly màu bão hòa (phòng karaoke tím, phố pastel, nhà gỗ
  nâu), phối cảnh rõ, nhân vật 2D đặt trên nền.
- Phụ đề trắng viền đen ở dưới, chạy theo từng cụm ngắn gần như từng nhịp
  lời kể. Thỉnh thoảng có nhãn vàng chữ đen kiểu meme ("SÁU CHAI",
  "XẤU HỔ 100%") và sơ đồ tích xanh/gạch đỏ.
- Tiêu đề/caption đặt nghịch lý có con số cụ thể; mở đầu vào thẳng tình
  huống gay cấn nhất rồi mới quay lại kể.

## Chuyển động — quan sát theo mốc thời gian video viral nhất

Đây là hoạt hình rig/puppet 2D diễn liên tục, KHÔNG phải slideshow:
khoảng 70–80% thời lượng nhân vật chuyển động trong cảnh, chỉ 5–10% là
đồ họa gần tĩnh (sơ đồ tích/gạch), phần còn lại là cắt cảnh đổi pose.

- 0:00–0:08: cửa hé mở, nhân vật ló đầu rồi bước vào khung; confetti rơi;
  hai nhân vật cùng cảnh: một người đưa tay/cốc về phía bạn, miệng từ cười
  mở lớn, người kia liếc mắt đổi biểu cảm — nền đứng yên, nhân vật diễn.
- 0:25–0:30: cùng một nền, nhân vật lần lượt chỉ tay, hạ nắm đấm, nghiến
  răng, mở miệng nói, nghiêng đầu, rơm rớm nước mắt; chân cong/khép, thân
  dịch ngang, camera zoom dần. Đầu–thân–tay–chân–mắt–miệng là lớp riêng.
- 0:36–0:44: sàn ngập nước gợn sóng, chai/lon nổi trôi, nhóm nhân vật miệng
  chữ O rồi ôm đầu; một nhân vật đấm tay về phía camera, nắm đấm phóng đại
  bất thường, đường tốc độ xuất hiện.
- 0:57–1:00: nhân vật bước chân xuống nước, chân cong ở khớp gối, thân hạ
  thấp, đầu nhún, miệng cười rồi mở — chuyển động toàn thân thật.
- 1:03–1:09: cả nhóm ôm nhau khóc chuyển sang cười ra nước mắt, đầu chụm,
  tay ôm vai, miệng mở dần, nước mắt/mồ hôi thay đổi, camera zoom vào.
- 1:17–1:21: tay từ buông xuống đưa ra van xin, miệng mếu rồi mở, đầu
  nghiêng, mắt lim dim; tay người khác đưa đạo cụ vào khung; camera zoom
  mạnh từ toàn thân lên cận mặt.
- 1:25–1:30: mực nước hạ dần lộ ghế, đầu nhân vật ngẩng lên, mắt mở dần;
  cắt gần hai nhân vật run lập cập, nét rung quanh thân.
- 1:48–1:54: nhân vật kéo cổ áo lên ngửi, vải áo biến dạng thành lớp riêng;
  cảnh cuối vẫn diễn tay–đầu–miệng, không đóng băng thành ảnh bìa.

## Kỹ thuật dựng suy ra từ hình ảnh

- Nhân vật cắt lớp/rig puppet (kiểu After Effects, Moho, Spine): viền sạch
  ổn định, không méo chảy kiểu video AI, không tay thừa, pose lặp nhất quán.
- Tay/chân mảnh có khớp vai–khuỷu–gối; khi giơ tay, bước chân, đấm về
  camera, từng đoạn chi xoay/scale độc lập.
- Miệng KHÔNG lip-sync từng âm vị: dùng bộ miệng đóng/mở/nghiến răng/cười/
  mếu thay theo nhịp câu. Mắt dùng trạng thái mở, lim dim, nhắm, liếc, trợn,
  rơm rớm. Biểu cảm đôi khi đổi đột ngột kiểu thay sprite, nhưng đầu/thân
  vẫn nhún, lắc, rung nên tổng thể sống động.
- Loop phụ luôn chạy: rung sợ, nhún người, gợn nước, confetti rơi, vật nổi
  trôi, mồ hôi/nước mắt bật tắt.
- Camera zoom/pan/rung và đổi góc trong không gian 2.5D/3D, không chỉ phóng
  to ảnh phẳng. Nhân vật nền cũng diễn, không đứng yên.

## Áp vào Mật Mã Khoa Học

Giữ nguyên: hai nhân vật gốc (nhà khoa học tóc xù, kính tròn, áo blouse;
phóng viên mũ đỏ ngược, vest cam, micro), video ngang 16:9 dài theo audio,
giọng Việt giọng 3 tốc độ 95, phụ đề tô vàng từ khóa.

Bám sát Phệt ở các điểm sau, đây là tiêu chí nghiệm thu:

1. **Hình:** nhân vật viền đen rõ, màu phẳng tươi, biểu cảm phóng đại.
   Pose hiện tại nếu quá chi tiết để rig thì vẽ lại đơn giản hóa cùng nhận
   diện và gửi kèm bộ tách lớp (đầu/thân/tay trên/tay dưới/chân/mắt/miệng)
   để dùng các tập sau.
2. **Nền:** 2.5D/3D low-poly màu bão hòa, phối cảnh rõ, tách lớp tiền
   cảnh/hậu cảnh parallax, camera zoom/pan/rung theo nhịp câu.
3. **Chữ:** phụ đề trắng viền đen chữ lớn theo từng cụm ngắn; nhãn vàng chữ
   đen kiểu meme cho số liệu/từ khóa ("4 CHẶNG", "KHÔNG CÓ THÙNG ĐÁ!",
   "NHIỆT CHỈ CHUYỂN NHÀ!"); sơ đồ tích xanh/gạch đỏ khi liệt kê đúng/sai.
4. **Hiệu ứng truyện tranh:** đường tốc độ, mồ hôi/nước mắt bật tắt, dấu
   chấm hỏi/chấm than lớn, rung sợ, pose cường điệu tay chỉ/đấm phóng đại
   về phía camera, vòng tròn phóng đại nhấn đạo cụ.
5. **Diễn xuất:** nhân vật không đứng yên quá khoảng 2 giây. Lớp nền thường
   trực: nhún thân, nghiêng/lắc đầu theo nhịp câu, chớp/liếc mắt, miệng
   thay bộ theo lời; người không nói vẫn phản ứng. Mỗi câu kịch bản đã gắn
   thẻ hành động `[NKH:...]`/`[PV:...]` — keyframe đúng pose đó. Cảnh nhiều
   nhân vật thì cả hai cùng diễn.
6. **Đạo cụ/sơ đồ chuyển động:** quạt cục nóng quay, hơi nóng bốc, giọt
   nước đọng/chảy, thùng nhiệt bay, đoàn tàu ga chạy vòng, nhiệt kế tụt,
   mũi tên dòng chảy hiện từng ý — không bày toàn bộ sơ đồ một lúc.
7. **Nhịp:** cắt cảnh nhanh theo cụm phụ đề như Phệt; mở đầu vào thẳng gag
   chạm cục nóng; mỗi cảnh đổi góc máy hoặc cỡ cảnh, tránh một khung hình
   giữ quá lâu.

## Lỗi phải tránh (bản thử của Muse bị Thưởng chê)

- Viền trắng dính nền quanh nhân vật, mảng trắng kẹt giữa chân/tay.
- Nhân vật chỉ nhún/lắc đều đều một nhịp, tay không xoay khớp, miệng không
  đổi theo lời — trông như ảnh dán chuyển động, chán.
- Nền phẳng một lớp, không parallax, camera đứng yên suốt cảnh.
- Phụ đề dài một dòng nhỏ, không nhãn vàng, không hiệu ứng truyện tranh.

## Khung hình mẫu kèm theo

Thư mục `tham_chieu_phong_cach/` có 3 khung 1920x1080 tự vẽ bằng nhân vật
của kênh, minh họa: (1) gag mở đầu ban công + nhãn vàng + phụ đề cụm ngắn,
(2) sơ đồ tích/gạch + nhân vật chỉ tay diễn, (3) cảnh hai nhân vật tương tác
đạo cụ + hiệu ứng truyện tranh. Đây là mẫu bố cục/màu/chữ để bám theo,
không phải khung hình của kênh Phệt.
