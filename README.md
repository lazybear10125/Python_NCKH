# ỨNG DỤNG THUẬT TOÁN DI TRUYỀN TRONG TỐI ƯU HÓA BIỂU ĐỒ CHẠY TÀU ĐƯỜNG SẮT ĐÔ THỊ
## Nghiên Cứu Thử Nghiệm Trên Tuyến 2A Cát Linh – Hà Đông
**Mã đề tài NCKH:** ĐTSV2526-289  
**Nhóm tác giả:** Phạm Anh Đức, Nguyễn Bá Trung Cường, Trần Đức Anh, Nguyễn Tiến Đoàn, Nguyễn Văn Hoà, Lê Thị Chi  
*Bộ môn Hệ thống thông tin, Khoa Công nghệ thông tin, Trường Đại học Công nghệ Giao thông Vận tải*

---

## 📌 Giới Thiệu
Nghiên cứu ứng dụng **Giải thuật Di truyền (Genetic Algorithm - GA)** trong việc tự động hóa và tối ưu hóa biểu đồ chạy tàu trong điều kiện vận hành bình thường (UTTP) và tái lập lịch khôi phục tối ưu thời gian thực khi xảy ra sự cố (TTRP) trên tuyến Metro 2A Cát Linh – Hà Đông.

### 🌟 Kết Quả Nổi Bật
* **Thời gian di chuyển toàn tuyến:** Giảm **10.5%** (từ 25.5 phút xuống **22.8 phút**).
* **Tiêu thụ điện năng:** Tiết kiệm **8.6%** (tương đương giảm từ 24,500 kWh xuống **22,400 kWh/ngày**).
* **Thời gian chờ của hành khách:** Giảm **14.3%** (từ 4.2 phút xuống **3.6 phút**).
* **Tốc độ thuật toán GA:** Đạt **18.5 giây** cho lập lịch cơ sở (nhanh hơn MILP **608 lần**); **5.8 giây** cho tái lập lịch sự cố (đạt chuẩn thời gian thực < 10s).
* **Khôi phục sự cố trễ 10 phút:** Đưa toàn bộ tuyến trở lại trạng thái cân bằng sau **24 phút** (nhanh gấp 3.5 lần so với không điều chỉnh 84 phút).

---

## 📂 Cấu Trúc Dự Án
```text
├── CatLinh_HaDong_Railway_Scheduling.ipynb   # Jupyter Notebook nghiên cứu đầy đủ
├── CatLinh_HaDong_Railway_Scheduling.py      # Mã nguồn Python chạy độc lập
├── CatLinh_HaDong_Timetable_AI.csv           # Toàn bộ biểu đồ chạy tàu cả ngày (2,688 lượt dừng đỗ)
├── CatLinh_HaDong_Terminal_Departures.csv     # Giờ xuất bến 2 đầu ga Cát Linh & Yên Nghĩa
├── CatLinh_HaDong_Rescheduled_Timetable.csv  # Bảng giờ chạy khôi phục sau sự cố (Bảng 4 NCKH)
├── Hinh_2_Do_Thi_Hoi_Tu_GA.png               # Đồ thị hội tụ GA qua 50 thế hệ
├── Hinh_3_Bieu_Do_Chay_Tau_GA.png            # Biểu đồ chạy tàu Marey (Time-Space) 06:30 - 09:30
├── Hinh_4_Bieu_Do_Khoi_Phuc_Su_Co_GA.png     # Biểu đồ Space-Time khôi phục sự cố
├── Hinh_Tong_Hop_Chi_So_NCKH.png             # Dashboard đối chuẩn kết quả
├── NCKH.docx                                 # Báo cáo toàn văn NCKH
└── README.md
```

---

## 🚀 Hướng Dẫn Cài Đặt & Chạy

### 1. Cài đặt môi trường
Yêu cầu Python 3.10+ (khuyến nghị Python 3.11 hoặc 3.13):
```bash
pip install numpy pandas matplotlib seaborn scipy tabulate ipykernel
```

### 2. Chạy chương trình
* **Chạy bằng Python trực tiếp:**
  ```bash
  python CatLinh_HaDong_Railway_Scheduling.py
  ```
* **Chạy bằng Jupyter Notebook:** Mở file `CatLinh_HaDong_Railway_Scheduling.ipynb` trong VS Code hoặc Jupyter Lab và chọn Kernel Python 3 để chạy.
