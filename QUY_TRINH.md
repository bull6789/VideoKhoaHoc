# QUY TRÌNH KHO VideoKhoaHoc — Mật Mã Khoa Học

Cập nhật 01/01/2027 (Thưởng chốt 31/12/2026): CHỈ dựng MỘT bản ngang 16:9 tiếng Việt 1920x1080 mỗi tập, đăng cả YouTube + Facebook. KHÔNG bản dọc trọn bộ, KHÔNG bản Anh trong giai đoạn này, KHÔNG Short, KHÔNG TikTok. Các tập cũ KH05/KH09 có bản dọc đã công khai thì giữ nguyên, không dựng lại.

## Gói mỗi tập
- Thư mục KHxx_TenTap/ gồm 01_KICH_BAN_VI.txt, am_thanh_vi.mp3 (một file trộn sẵn hai giọng: nhà khoa học giọng 3 tốc độ 105, phóng viên giọng 2 tốc độ 105), 02_BRIEF_DUNG.txt, SAN_SANG_DUNG.txt (file rỗng, dấu sẵn sàng).
- _nhan_vat/: 12 pose PNG trong suốt hai nhân vật. PHONG_CACH_PHET.md: phong cách hình. BRIEF_NGAN_GON_KHxx.md ở gốc kho: tóm tắt bắt buộc của tập.
- Brief ghi rõ tập dùng mấy nhân vật (1, 2 hay nhiều hơn). Câu [PV] đọc thành tiếng giọng riêng, miệng khớp lời, KHÔNG bong bóng câu hỏi, chỉ phụ đề cứng.

## Dựng
- Claude tự quét kho, thấy gói có SAN_SANG_DUNG.txt mà chưa có XONG.txt/LOI_DUNG.txt thì dựng.
- Phòng mô hình giàu chi tiết: cửa sổ, kệ sách/đạo cụ, đồng hồ, tranh, cây, lọ thí nghiệm, thảm; bảng có nội dung thật theo tập. Hai nhân vật trước bàn tương tác mô hình. Khung đầu khớp hook, không thẻ tiêu đề, không fade từ đen. Đổi hình/cắt/zoom mỗi 8–15 giây, nhân vật không đứng yên quá 2 giây.
- Đầu ra: KHxx_TenTap_VI.mp4 ngang 1920x1080, 30fps, H.264, AAC 128kbps, dưới 95MB, phụ đề cứng tô vàng từ khóa, kết câu hỏi bình luận.
- Xong đẩy video trước, XONG.txt sau cùng (ghi thời lượng/dung lượng). Lỗi/thiếu đồ ghi LOI_DUNG.txt. Claude không xóa gì trong kho.
- Muse tải video về kiểm ffprobe, làm bìa JPG, hẹn đăng 20:00 thứ Hai/Tư/Sáu/Chủ nhật YouTube + Facebook, kiểm chứng công khai rồi mới xóa video khỏi kho, giữ XONG.txt.

Kho này chỉ dùng cho Mật Mã Khoa Học. Không lẫn VideoMa/VideoLichSu, không đưa mật khẩu/token/file riêng tư lên kho.
