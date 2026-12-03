# BÁO CÁO MÔN HỌC LẬP TRÌNH .NET

# XÂY DỰNG PHẦN MỀM QUẢN LÝ SỬA CHỮA THIẾT BỊ ĐIỆN TỬ

## 1. Thông tin đề tài

- **Tên đề tài:** Xây dựng phần mềm quản lý sửa chữa thiết bị điện tử.
- **Ngôn ngữ lập trình:** C# (.NET WinForms).
- **Cơ sở dữ liệu:** SQL Server.
- **Kiến trúc phần mềm:** 3-Tier Architecture.
- **Môi trường phát triển:** Visual Studio 2026, SQL Server Management Studio.

## 2. Giới thiệu đề tài

Phần mềm quản lý sửa chữa thiết bị điện tử được xây dựng nhằm hỗ trợ các cửa hàng sửa chữa thiết bị điện tử quản lý thông tin khách hàng, thiết bị, quá trình tiếp nhận và sửa chữa.

Phần mềm giúp nhân viên dễ dàng theo dõi tình trạng sửa chữa, quản lý linh kiện, nhân viên và thanh toán, đồng thời hỗ trợ thống kê doanh thu và hoạt động của cửa hàng.

## 3. Các chức năng chính

Hệ thống bao gồm 9 chức năng chính:

### UC01 – Quản lý khách hàng
- Thêm thông tin khách hàng mới.
- Cập nhật thông tin khách hàng.
- Xóa thông tin khách hàng.
- Tìm kiếm khách hàng theo tên hoặc số điện thoại.

### UC02 – Quản lý thiết bị
- Thêm thiết bị điện tử.
- Cập nhật thông tin thiết bị.
- Xóa thiết bị.
- Tìm kiếm thiết bị.
- Quản lý thiết bị theo từng khách hàng.

### UC03 – Tiếp nhận sửa chữa
- Tiếp nhận thiết bị từ khách hàng.
- Ghi nhận thông tin khách hàng và thiết bị.
- Ghi nhận tình trạng ban đầu của thiết bị.
- Lập phiếu tiếp nhận sửa chữa.
- Cập nhật trạng thái tiếp nhận.

### UC04 – Kiểm tra và chẩn đoán lỗi
- Chọn phiếu tiếp nhận cần kiểm tra.
- Ghi nhận lỗi của thiết bị.
- Xác định nguyên nhân hỏng hóc.
- Đề xuất phương án sửa chữa.
- Lưu kết quả kiểm tra.

### UC05 – Lập phiếu sửa chữa
- Lập phiếu sửa chữa cho thiết bị.
- Phân công kỹ thuật viên.
- Ghi nhận nội dung sửa chữa.
- Nhập chi phí sửa chữa dự kiến.
- Cập nhật trạng thái sửa chữa.

### UC06 – Quản lý linh kiện
- Thêm linh kiện mới.
- Cập nhật thông tin linh kiện.
- Xóa linh kiện.
- Tìm kiếm linh kiện.
- Theo dõi số lượng và đơn giá linh kiện.

### UC07 – Quản lý nhân viên
- Thêm thông tin nhân viên.
- Cập nhật thông tin nhân viên.
- Xóa nhân viên.
- Tìm kiếm nhân viên.
- Quản lý thông tin và chức vụ nhân viên.

### UC08 – Thanh toán và lập hóa đơn
- Tìm kiếm phiếu sửa chữa đã hoàn thành.
- Tính tổng chi phí sửa chữa.
- Ghi nhận số tiền khách hàng thanh toán.
- Lưu thông tin thanh toán.
- Lập hóa đơn cho khách hàng.

### UC09 – Thống kê và báo cáo
- Thống kê số lượng thiết bị tiếp nhận.
- Thống kê tình trạng sửa chữa.
- Thống kê doanh thu.
- Thống kê số lượng linh kiện tồn kho.
- Lọc dữ liệu theo ngày, tháng và năm.

## 4. Cấu trúc thư mục dự án

Dự án được xây dựng theo mô hình 3-Tier Architecture gồm các tầng:

```text
Solution/
│
├── Database/
│   └── ScriptDB.sql
│
└── ProjectName/
    │
    ├── DTO/
    │   └── Các lớp đối tượng dữ liệu
    │
    ├── DAL/
    │   └── Các lớp truy cập cơ sở dữ liệu
    │
    ├── BUS/
    │   └── Các lớp xử lý nghiệp vụ
    │
    ├── GUI/
    │   └── Các Form giao diện WinForms
    │
    ├── App.config
    └── Program.cs
```

**Chức năng của từng tầng:**

- **DTO (Data Transfer Object):** Lưu trữ và truyền dữ liệu giữa các tầng.
- **DAL (Data Access Layer):** Kết nối SQL Server và thực hiện các thao tác truy vấn dữ liệu bằng ADO.NET.
- **BUS (Business Logic Layer):** Xử lý các nghiệp vụ của phần mềm.
- **GUI (Graphical User Interface):** Xây dựng giao diện và tương tác với người sử dụng.

## 5. Công nghệ sử dụng

| Công nghệ | Mục đích |
|---|---|
| C# | Ngôn ngữ lập trình chính |
| .NET WinForms | Xây dựng giao diện |
| SQL Server | Quản lý cơ sở dữ liệu |
| ADO.NET | Kết nối và truy vấn dữ liệu |
| Visual Studio 2026 | Môi trường lập trình |
| 3-Tier Architecture | Tổ chức cấu trúc phần mềm |

## 6. Hướng dẫn cài đặt và chạy chương trình

### Bước 1: Chuẩn bị môi trường
- Cài đặt Visual Studio 2026.
- Cài đặt SQL Server Express.
- Cài đặt SQL Server Management Studio (SSMS).

### Bước 2: Tạo cơ sở dữ liệu
- Mở SQL Server Management Studio.
- Kết nối đến SQL Server.
- Mở file `Database/ScriptDB.sql`.
- Chạy toàn bộ câu lệnh SQL để tạo cơ sở dữ liệu và các bảng.

### Bước 3: Mở project
- Mở file `ProjectName.csproj` bằng Visual Studio.
- Thực hiện Restore NuGet Packages.
- Kiểm tra chuỗi kết nối trong file `App.config` để phù hợp với SQL Server đang sử dụng.

### Bước 4: Chạy chương trình
- Nhấn Start hoặc phím F5 trong Visual Studio.
- Giao diện chính của phần mềm sẽ xuất hiện.
- Chọn chức năng tương ứng để sử dụng.

## 7. Cơ sở dữ liệu

Cơ sở dữ liệu `RepairShopDB` bao gồm các bảng chính:

- Customers: Lưu thông tin khách hàng.
- Devices: Lưu thông tin thiết bị.
- Intakes: Lưu thông tin tiếp nhận sửa chữa.
- Diagnostics: Lưu kết quả kiểm tra và chẩn đoán.
- Repairs: Lưu thông tin phiếu sửa chữa.
- Parts: Lưu thông tin linh kiện.
- Employees: Lưu thông tin nhân viên.
- Payments: Lưu thông tin thanh toán.

## 8. Link GitHub Repository

**Link GitHub:** https://github.com/nttk5406/BaoCaoLapTrinh.Net.git

Repository chứa mã nguồn chương trình, file ScriptDB.sql và tài liệu hướng dẫn cài đặt, sử dụng phần mềm.

## 9. Kết luận

Phần mềm quản lý sửa chữa thiết bị điện tử được xây dựng nhằm hỗ trợ quản lý các hoạt động của cửa hàng sửa chữa một cách thuận tiện và có hệ thống. Việc sử dụng C# WinForms kết hợp SQL Server và kiến trúc 3-Tier giúp chương trình dễ quản lý, bảo trì và phát triển thêm các chức năng trong tương lai.
