BẢN ĐỒ HẠN HÁN XÃ DẦU GIÂY
Chạy: bấm đúp "chay_web.bat"  (hoặc: python -m http.server 8000 rồi mở http://localhost:8000)
Không mở trực tiếp index.html. Cần Internet (thư viện, nền bản đồ, ảnh/ghi âm Epicollect).

Thanh công cụ bên phải: Về trung tâm | Các lớp bản đồ (mở/đóng bảng) | In bản đồ | Phóng to / Thu nhỏ | Toàn màn hình.
In bản đồ: chọn khổ giấy, hướng, định dạng (PNG/JPEG/PDF), DPI -> "Tạo bản in". Vùng in là khung nét đứt trên bản đồ.
Ảnh in lấy từ khung nhìn hiện tại: phóng to bản đồ trước khi in để ảnh nét hơn.

Cập nhật điểm thực địa:  python tools/tao_du_lieu_thuc_dia.py form-1__nhom-29.csv [vi_tri_dung.csv]
Cập nhật raster: thay data/<LỚP>/<năm>.tif (CLASS, CLASS_CHN, CLASS_CLN, TVDI, LST, NDVI) và data/thong_ke.json.

Hiệu chỉnh vị trí hiển thị theo file chia mẫu:
  Cần Python và các gói rasterio, openpyxl, shapely.
  Chạy thử: python tools/hieu_chinh_toa_do.py chia_mau_DAGIS.xlsx
  Áp dụng: python tools/hieu_chinh_toa_do.py chia_mau_DAGIS.xlsx --apply
Chỉ điểm đã có GPS nằm ngoài mặt nạ đúng nhóm được đưa về mẫu thiết kế cùng nhóm gần nhất.
Đây là tọa độ tham chiếu để hiển thị, không phải GPS đã xác minh hay xác nhận ghép mẫu.
GPS gốc lưu trong toa_do_goc và data/thuc_dia_truoc_hieu_chinh.json.
Chi tiết dịch chuyển: data/bao_cao_hieu_chinh_toa_do.csv. 

Lớp gộp cây hàng năm và lâu năm: sau khi thay raster nguồn, chạy python tools/gop_mat_na_cay.py để cập nhật data/CLASS_CROPS/ và nhóm CROPS trong data/thong_ke.json.

Ghi âm bổ sung từ Drive nằm trong data/ghi_am/. manifest.json lưu tên gốc, Drive ID,
SHA-256 và STT đối chiếu với sheet Đức/Hoan trong chia_mau_DAGIS.xlsx.
Ba ghi âm gắn với mẫu thiết kế 32, 85 (Đức) và 64 (Hoan). Popup điểm thực địa
hiển thị thêm ghi âm khi đang tham chiếu STT đó; không thay liên kết ghi âm gốc
trong CSV/JSON khảo sát và không dùng số “mẫu” trong tên file làm số phiếu.
