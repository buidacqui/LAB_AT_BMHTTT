# LAB 6 -- AN TOÀN MẠNG VÀ GIÁM SÁT HỆ THỐNG

> Link YouTube quá trình thực hiện bài lab: https://www.youtube.com/watch?v=KWpdBTnn1Q0 

## Thông tin sinh viên

  Mục               Nội dung
  ----------------- --------------------------------------------
  Họ và tên         Bùi Đắc Quí
  Mã số sinh viên   1150080033
  Lớp               CNPM1
  Học phần          Thực hành An toàn Hệ thống thông tin
  Tên bài Lab       LAB 6 -- AN TOÀN MẠNG VÀ GIÁM SÁT HỆ THỐNG

## Phần 1 -- Các bài thực hành

-   **Bài 1 -- Web Server:** Xây dựng và chạy Web Server cục bộ bằng
    Python.
-   **Bài 2 -- ARP Scanner:** Kiểm tra địa chỉ IP và MAC của thiết bị
    trong mạng nội bộ.
-   **Bài 3 -- TCP Packet Capture:** Bắt và phân tích các gói tin TCP.
-   **Bài 4 -- Port Scanner:** Kiểm tra trạng thái các cổng TCP.
-   **Bài 5 -- ICMP:** Bắt và phân tích gói tin ICMP, thực hành xử lý dữ
    liệu ngoại tuyến.
-   **Bài 6 -- System Monitoring:** Theo dõi tài nguyên CPU và RAM, thực
    hành gửi thông báo Telegram hoặc hiển thị kết quả ngoại tuyến.

## Phần 2 -- Bài tập mở rộng

### A. Tkinter Port Scanner

-   Tạo giao diện `mo_rong/port_gui.py` bằng thư viện Tkinter.
-   Sử dụng Socket kiểm tra các cổng TCP `80`, `443` và cổng LAB 6 (mặc
    định `8080`).
-   Kiểm tra trên máy cục bộ `127.0.0.1`.
-   Xác nhận cổng `8080` chuyển từ `OPEN` sang `CLOSED` khi dừng Web
    Server.

Chạy chương trình:

``` powershell
.\.venv\Scripts\python.exe .\mo_rong\port_gui.py
```

### B. Mở rộng giám sát Disk

-   Tạo bản sao chương trình giám sát, giữ nguyên file gốc.
-   Sử dụng `psutil.disk_usage()` để lấy phần trăm dung lượng ổ đĩa.
-   Hiển thị thông tin Disk cùng CPU và RAM.

``` python
disk = psutil.disk_usage(str(Path.home())).percent
text += f"\nDisk: {disk:.1f}%"
```

## Phần 3 -- Công nghệ sử dụng

  -----------------------------------------------------------------------
  Công nghệ/thư viện                  Chức năng
  ----------------------------------- -----------------------------------
  Python                              Xây dựng các chương trình thực hành

  Socket                              Kiểm tra kết nối và cổng TCP

  Tkinter                             Xây dựng giao diện đồ họa

  psutil                              Giám sát CPU, RAM và Disk

  Scapy/Wireshark                     Hỗ trợ bắt và phân tích gói tin
                                      (nếu được sử dụng trong bài)
  -----------------------------------------------------------------------

## Phần 4 -- Cấu trúc dự án

``` text
Lab06/
├── requirements.txt
├── hello.py
├── python_co_ban.py
├── kiem_tra_moi_truong.py
├── webserver/
├── netscanner/
├── netcapture/
├── portscanner/
├── icmp/
├── monitor/
└── mo_rong/
    └── port_gui.py
```

