# Quy trình kho VideoKhoaHoc – Mật Mã Khoa Học / The Science Code

Kho này chỉ dùng cho kênh Mật Mã Khoa Học (bản Anh: The Science Code). Không để lẫn với VideoMa hay VideoLichSu, không lấy nhân vật hay ảnh của hai kho đó sang.

Mỗi tập làm HAI bản cùng hình: tiếng Việt (giọng kênh Hồ Sơ Lịch Sử, giọng 3 tốc độ 95) đăng YouTube + Facebook, tiếng Anh (giọng AI rõ chữ) đăng YouTube. Không bản dọc, không Short, không TikTok.

## Cấu trúc kho

```
QUY_TRINH.md
_nhan_vat/                     (Muse đưa lên một lần, dùng cho mọi tập)
  nha_khoa_hoc.png             ảnh chuẩn
  phong_vien.png               ảnh chuẩn
  nha_khoa_hoc_mieng_khep.png / _mieng_he / _mieng_to / _mieng_tron / _mat_nham
  phong_vien_mieng_khep.png / _mieng_he / _mieng_to / _mieng_tron / _mat_nham
KH01_DieuHoa/                  (mỗi tập một thư mục: mã tập + tên không dấu, không khoảng trắng)
  01_KICH_BAN_VI.txt
  01_KICH_BAN_EN.txt
  02_BRIEF_DUNG.txt
  am_thanh_vi.mp3
  am_thanh_en.mp3
  anh/KH01_01.jpg, KH01_02.jpg ...
  SAN_SANG_DUNG.txt            Muse đẩy SAU CÙNG
  video/KH01_DieuHoa_VI.mp4    Claude đẩy
  video/KH01_DieuHoa_EN.mp4    Claude đẩy
  XONG.txt                     Claude đẩy SAU CÙNG, khi đủ cả hai bản
```

## Muse chuẩn bị

1. **Kịch bản** (`01_KICH_BAN_VI.txt`, `01_KICH_BAN_EN.txt`): bản đã duyệt (DeepSeek hỗ trợ hook, Muse viết/kiểm chứng, Claude API duyệt 1 lần), đúng từng chữ với audio của từng bản. Đầu mỗi lời thoại ghi người nói: `[NKH]` nhà khoa học, `[PV]` phóng viên, `[DAN]` lời dẫn không có nhân vật nói trên hình. Các nhãn này không đọc thành tiếng. Nhãn quyết định miệng của ai cử động. Hai bản cùng cấu trúc cảnh, cùng thứ tự câu để dùng chung hình.
2. **Audio** (`am_thanh_vi.mp3`, `am_thanh_en.mp3`): mỗi bản một file trọn tập, chưa trộn nhạc nền, để khớp miệng và phụ đề chính xác.
3. **Ảnh nhân vật** (`_nhan_vat/`): PNG nền trong suốt, cao từ 1500 px, nhìn thẳng hoặc hơi nghiêng, thấy rõ toàn bộ miệng; micro không che miệng phóng viên. Có thêm, vẽ đúng hai mẫu chuẩn, cùng tư thế và cùng cỡ: miệng khép, miệng hé, miệng mở to, miệng tròn (o/u), mắt nhắm, đặt tên như cấu trúc trên.
   - **Bộ rig diễn xuất (chốt 29/12/2026, theo mẫu hoạt hình rig/puppet chuyển động liên tục):** mỗi nhân vật tách lớp đầu, thân, tay trên/tay dưới hai bên, chân hai bên, mắt (mở/lim dim/nhắm/liếc/trợn), miệng (khép/hé/to/tròn/cười/mếu/nghiến răng), kèm điểm neo khớp vai–khuỷu–hông–gối để xoay lớp không hở. Thư viện pose dùng lại mọi tập: đứng nói, chỉ tay, giơ hai tay, gãi đầu, khoanh tay, cầm micro, cầm đạo cụ, giật mình, chạy tại chỗ, cúi xem vật, ngã/ngồi bệt. Đạo cụ thường dùng tách lớp riêng (micro, kính lúp, tua vít, nhiệt kế, cốc nước, bảng chỉ).
4. **Ảnh cảnh** (`anh/`): 16:9, 1920x1080, không có chữ. Cảnh có nhân vật nói thì để nền trống, chừa chỗ đứng; Claude ghép nhân vật từ `_nhan_vat/` vào.
5. **Brief** (`02_BRIEF_DUNG.txt`): cảnh nào đi với câu nào, câu nào cần sơ đồ hoặc mô hình chuyển động, danh sách từ khóa tô vàng cho từng bản.
6. Đủ hết rồi mới đẩy `SAN_SANG_DUNG.txt` (file rỗng).

## Claude dựng

- Hai video ngang 16:9 (VI và EN), mỗi bản 4–6 phút, cùng hình, khác giọng và phụ đề. Không bản dọc, không Short, không làm bìa.
- 1920x1080, H.264, 30 fps, âm thanh AAC 128 kbps, dưới 95MB mỗi bản.
- Phụ đề cứng chữ lớn, từ khóa tô vàng.
- **Diễn xuất rig liên tục, không slideshow:** nhân vật không đứng yên quá khoảng 2 giây. Lớp nền chuyển động thường trực gồm nhún thân nhẹ, đầu nghiêng/lắc theo nhịp câu, chớp mắt, liếc mắt, miệng mở–đóng theo lời; nhân vật không nói vẫn phản ứng (gật, trợn mắt, gãi đầu, nhìn theo đạo cụ). Kịch bản/brief gắn thẻ hành động cho từng câu, ví dụ `[NKH:chi_tay]`, `[PV:giat_minh]`, `[NKH:cam_nhiet_ke]`, để Claude keyframe đúng pose thay vì tự đoán.
- Mỗi tập có ít nhất 3–5 cảnh diễn đặc biệt viết trong brief: nhân vật tương tác đạo cụ/mô hình (cầm, chỉ, kéo, thổi, bước vào sơ đồ), đổi biểu cảm ngay trong cảnh, hoặc gag hình ảnh ngắn minh họa ý khoa học. Cảnh nhiều nhân vật thì cả hai cùng diễn, không để một người đóng băng.
- Camera zoom/pan/rung nhẹ có chủ đích theo nhịp câu; nền tách lớp tiền cảnh–hậu cảnh để parallax khi camera dịch. Sơ đồ, mô hình chuyển động đúng lúc lời giải thích nhắc tới; mũi tên/dòng chảy/nhãn bật theo từng ý, không hiện toàn bộ sơ đồ một lúc.
- Kiểm tra trước khi đẩy XONG.txt: xem lại toàn bộ video, cảnh nào nhân vật đứng yên, miệng không khớp người nói, tay/đạo cụ hở khớp hoặc biểu cảm không đổi suốt một câu dài thì sửa rồi mới đẩy.
- Khung hình đầu tiên là cảnh khớp câu hook. Không thẻ tiêu đề đầu video.
- Kết bằng câu hỏi bình luận.
- Thiếu đồ, audio lệch kịch bản hoặc thấy chi tiết khoa học sai: không đẩy video, ghi lý do vào `LOI_DUNG.txt` trong thư mục tập và báo Thưởng. Sửa xong thì Muse xóa file này để Claude dựng lại.
- Dựng xong đẩy hai video trước, `XONG.txt` sau cùng, ghi tên tập, thời lượng và dung lượng từng bản.

## Muse đăng

Thấy `XONG.txt` thì tải hai video về, kiểm ffprobe, làm bìa JPG riêng từng bản, hẹn đăng 20:00 (bản Việt YouTube + Facebook, bản Anh YouTube), ghim bình luận, mở link kiểm chứng công khai. Hẹn xong thì Muse xóa hai video trong kho và giữ lại `XONG.txt` để tập đó không bị dựng lại. Claude không xóa gì trong kho.

Không đưa mật khẩu, mã truy cập hay file riêng tư lên kho.
