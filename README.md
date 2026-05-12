# BÀI TẬP VỀ NHÀ SỐ 3 – HỆ QUẢN TRỊ CƠ SỞ DỮ LIỆU
# Thông tin sinh viên
- Họ và tên: Nguyễn Văn Mạnh
- Mã số sinh viên: K235480106082
- Đề tài: THIẾT KẾ VÀ CÀI ĐẶT CSDL QUẢN LÝ CẦM ĐỒ

---

# NHIỆM VỤ 2: CÀI ĐẶT SQL SERVER 2022
# PHẦN 1: TẠO DATABASE
## Ảnh 1: Tạo Database
- Ý nghĩa: Tạo cơ sở dữ liệu quản lý cầm đồ trên SQL Server 2022.
- Tác dụng: Khởi tạo hệ thống lưu trữ dữ liệu.
Chuẩn bị môi trường triển khai bài tập lớn.
```sql
CREATE DATABASE QLCamDo_K235480106082;
GO

USE QLCamDo_K235480106082;
GO
```

<img src="Screenshots/1.png" width="100%">

---

# PHẦN 2: XÓA OBJECT CŨ
## Ảnh 2: Xóa bảng cũ tránh lỗi
- Ý nghĩa: Xóa các bảng đã tồn tại trong database.
- Tác dụng: Tránh lỗi object already exists.
Cho phép chạy lại script nhiều lần.

```sql
IF OBJECT_ID('dbo.LichSuThanhToan','U') IS NOT NULL
DROP TABLE dbo.LichSuThanhToan;

IF OBJECT_ID('dbo.ChiTietHopDong','U') IS NOT NULL
DROP TABLE dbo.ChiTietHopDong;

IF OBJECT_ID('dbo.TaiSan','U') IS NOT NULL
DROP TABLE dbo.TaiSan;

IF OBJECT_ID('dbo.HopDong','U') IS NOT NULL
DROP TABLE dbo.HopDong;

IF OBJECT_ID('dbo.KhachHang','U') IS NOT NULL
DROP TABLE dbo.KhachHang;
GO
```

<img src="Screenshots/2.png" width="100%">

---

# PHẦN 3: TẠO BẢNG
## Ảnh 3: Tạo bảng KhachHang
- Ý nghĩa: Lưu thông tin khách hàng cầm đồ.
- Tác dụng: Quản lý khách hàng.
Liên kết với hợp đồng vay.

```sql
CREATE TABLE KhachHang
(
    MaKH INT IDENTITY(1,1) PRIMARY KEY,
    HoTen NVARCHAR(100) NOT NULL,
    SoDT VARCHAR(15) UNIQUE,
    CCCD VARCHAR(20) UNIQUE,
    DiaChi NVARCHAR(200)
);
GO
```

<img src="Screenshots/3.png" width="100%">

---

## Ảnh 4: Tạo bảng HopDong
- Ý nghĩa: Lưu thông tin hợp đồng vay tiền.
- Tác dụng:
Quản lý tiền gốc.
Theo dõi deadline.
Theo dõi trạng thái hợp đồng.
Theo dõi dư nợ.

```sql
CREATE TABLE HopDong
(
    MaHD INT IDENTITY(1,1) PRIMARY KEY,

    MaKH INT NOT NULL,

    NgayVay DATE DEFAULT GETDATE(),

    TienGoc DECIMAL(18,2) NOT NULL,

    Deadline1 DATE NOT NULL,

    Deadline2 DATE NOT NULL,

    TrangThai NVARCHAR(50)
    DEFAULT N'Đang vay',

    SoTienConNo DECIMAL(18,2),

    IsSold BIT DEFAULT 0,

    CONSTRAINT FK_HopDong_KhachHang
    FOREIGN KEY(MaKH)
    REFERENCES KhachHang(MaKH)
);
GO
```

<img src="Screenshots/4.png" width="100%">

## Ảnh 5: Tạo bảng TaiSan
- Ý nghĩa: Lưu thông tin tài sản thế chấp.
- Tác dụng:
Quản lý tài sản cầm cố.
Theo dõi trạng thái tài sản.

```sql
CREATE TABLE TaiSan
(
    MaTS INT IDENTITY(1,1) PRIMARY KEY,

    TenTaiSan NVARCHAR(200),

    GiaTriDinhGia DECIMAL(18,2),

    TrangThai NVARCHAR(50)
    DEFAULT N'Đang cầm cố'
);
GO
```

<img src="Screenshots/5.png" width="100%">

---
## Ảnh 6: Tạo bảng ChiTietHopDong
- Ý nghĩa: Liên kết hợp đồng và tài sản.

- Tác dụng:
Một hợp đồng có nhiều tài sản.
Quản lý quan hệ nhiều-nhiều.

```sql
CREATE TABLE ChiTietHopDong
(
    MaHD INT,
    MaTS INT,

    PRIMARY KEY(MaHD, MaTS),

    CONSTRAINT FK_CTHD_HD
    FOREIGN KEY(MaHD)
    REFERENCES HopDong(MaHD),

    CONSTRAINT FK_CTHD_TS
    FOREIGN KEY(MaTS)
    REFERENCES TaiSan(MaTS)
);
GO
```

<img src="Screenshots/6.png" width="100%">

---

## Ảnh 7: Tạo bảng LichSuThanhToan
- Ý nghĩa: Lưu lịch sử khách trả tiền.
- Tác dụng: 
Audit log dòng tiền.
Theo dõi trả góp.
Theo dõi số nợ còn lại.

```sql
CREATE TABLE LichSuThanhToan
(
    MaTT INT IDENTITY(1,1) PRIMARY KEY,

    MaHD INT,

    NgayTra DATETIME DEFAULT GETDATE(),

    SoTienTra DECIMAL(18,2),

    SoTienConLai DECIMAL(18,2),

    NguoiThu NVARCHAR(100),

    CONSTRAINT FK_LSTT_HD
    FOREIGN KEY(MaHD)
    REFERENCES HopDong(MaHD)
);
GO
```

<img src="Screenshots/7.png" width="100%">

---

# PHẦN 4: INSERT DỮ LIỆU
## Ảnh 8: Insert KhachHang
- Ý nghĩa: Thêm dữ liệu khách hàng mẫu.
- Tác dụng: Phục vụ test hệ thống.

```sql
INSERT INTO KhachHang
(
    HoTen,
    SoDT,
    CCCD,
    DiaChi
)
VALUES
(N'Nguyễn Văn A','0911111111','111111111',N'Hà Nội'),
(N'Trần Văn B','0922222222','222222222',N'Thái Nguyên');
GO
```

<img src="Screenshots/8.png" width="100%">

---

## Ảnh 9: Insert HopDong
- Ý nghĩa: Thêm dữ liệu hợp đồng vay.
- Tác dụng: Kiểm tra function tính nợ.

```sql
INSERT INTO HopDong
(
    MaKH,
    TienGoc,
    Deadline1,
    Deadline2,
    SoTienConNo
)
VALUES
(1,10000000,'2026-05-20','2026-06-05',10000000),
(2,5000000,'2026-05-18','2026-06-01',5000000);
GO
```

<img src="Screenshots/9.png" width="100%">

---

## Ảnh 10: Insert TaiSan
- Ý nghĩa: Thêm dữ liệu tài sản.
- Tác dụng: Phục vụ test nghiệp vụ cầm đồ.

```sql
INSERT INTO TaiSan
(
    TenTaiSan,
    GiaTriDinhGia
)
VALUES
(N'iPhone 15 Pro Max',25000000),
(N'Laptop Gaming ASUS',18000000),
(N'Honda Vision',30000000);
GO
```

<img src="Screenshots/10.png" width="100%">

---

## Ảnh 11: Insert ChiTietHopDong
- Ý nghĩa: Liên kết tài sản với hợp đồng.
- Tác dụng: Xác định tài sản thuộc hợp đồng nào.

```sql
INSERT INTO ChiTietHopDong
(
    MaHD,
    MaTS
)
VALUES
(1,1),
(1,2),
(2,3);
GO
```

<img src="Screenshots/11.png" width="100%">

---

## Ảnh 12: Kiểm tra dữ liệu hệ thống
- Ý nghĩa: Kiểm tra dữ liệu sau khi insert.
- Tác dụng:
Kiểm tra liên kết giữa các bảng.
Đảm bảo dữ liệu đã thêm thành công.

```sql
SELECT *
FROM KhachHang;

SELECT *
FROM HopDong;

SELECT *
FROM TaiSan;

SELECT *
FROM ChiTietHopDong;
GO
```

<img src="Screenshots/12.png" width="100%">

---

# PHẦN 5: FUNCTION
## Ảnh 13: Function tính lãi đơn
- Ý nghĩa: Tính lãi đơn trước Deadline1.
- Tác dụng: 
Tính lãi theo ngày.
Hỗ trợ function công nợ.

```sql
CREATE OR ALTER FUNCTION fn_TinhLaiDon
(
    @TienGoc DECIMAL(18,2),
    @SoNgay INT
)
RETURNS DECIMAL(18,2)
AS
BEGIN

    RETURN
    (
        (@TienGoc / 1000000) * 5000 * @SoNgay
    );

END;
GO
```

<img src="Screenshots/13.png" width="100%">

---

## Ảnh 14: Test function lãi đơn
- Ý nghĩa: Kiểm tra hoạt động function lãi đơn.
- Tác dụng: Đảm bảo công thức tính đúng.

```sql
SELECT dbo.fn_TinhLaiDon
(
    10000000,
    10
) AS LaiDon;
GO
```

<img src="Screenshots/14.png" width="100%">

---

## Ảnh 15: Function tính công nợ giao dịch
- Ý nghĩa:
Tính tổng tiền phải trả đến ngày chỉ định.
- Tác dụng:
Tính lãi đơn.
Tính lãi kép.
Mô phỏng nghiệp vụ cầm đồ.

```sql
CREATE OR ALTER FUNCTION fn_CalcMoneyTransaction
(
    @TransactionID INT,
    @TargetDate DATE
)
RETURNS DECIMAL(18,2)
AS
BEGIN

    DECLARE @TienGoc DECIMAL(18,2);
    DECLARE @NgayVay DATE;
    DECLARE @Deadline1 DATE;

    SELECT
        @TienGoc = TienGoc,
        @NgayVay = NgayVay,
        @Deadline1 = Deadline1
    FROM HopDong
    WHERE MaHD = @TransactionID;

    IF @TargetDate <= @Deadline1
    BEGIN

        RETURN
        (
            @TienGoc +
            dbo.fn_TinhLaiDon
            (
                @TienGoc,
                DATEDIFF(DAY,@NgayVay,@TargetDate)
            )
        );

    END

    DECLARE @Tong DECIMAL(18,2);

    SET @Tong =
    (
        @TienGoc +
        dbo.fn_TinhLaiDon
        (
            @TienGoc,
            DATEDIFF(DAY,@NgayVay,@Deadline1)
        )
    );

    RETURN
    (
        @Tong *
        POWER
        (
            1.005,
            DATEDIFF(DAY,@Deadline1,@TargetDate)
        )
    );

END;
GO
```

<img src="Screenshots/15.png" width="100%">

---

## Ảnh 16: Function tổng công nợ hợp đồng
- Ý nghĩa: Tính tổng công nợ của hợp đồng.
- Tác dụng:
Tái sử dụng xử lý công nợ.
Hỗ trợ query và procedure.

```sql
CREATE OR ALTER FUNCTION fn_CalcMoneyContract
(
    @ContractID INT,
    @TargetDate DATE
)
RETURNS DECIMAL(18,2)
AS
BEGIN

    RETURN
    (
        dbo.fn_CalcMoneyTransaction
        (
            @ContractID,
            @TargetDate
        )
    );

END;
GO
```

<img src="Screenshots/16.png" width="100%">

---

## Ảnh 17: Test function công nợ
- Ý nghĩa: Kiểm tra function tính công nợ.
- Tác dụng: Đảm bảo tính lãi hoạt động chính xác.

```sql
SELECT dbo.fn_CalcMoneyContract
(
    1,
    GETDATE()
) AS TongCongNo;
GO
```

<img src="Screenshots/17.png" width="100%">

---

# PHẦN 6: STORE PROCEDURE
## Ảnh 18: Procedure tạo hợp đồng mới
- Ý nghĩa: Tiếp nhận khách hàng tạo hợp đồng cầm đồ.
- Tác dụng: 
Tạo khách hàng.
Tạo hợp đồng.
Tạo tài sản.
Liên kết tài sản với hợp đồng.

```sql
CREATE OR ALTER PROCEDURE sp_TaoHopDong
(
    @HoTen NVARCHAR(100),
    @SoDT VARCHAR(15),
    @CCCD VARCHAR(20),
    @DiaChi NVARCHAR(200),

    @TienGoc DECIMAL(18,2),

    @Deadline1 DATE,
    @Deadline2 DATE,

    @TenTaiSan NVARCHAR(200),
    @GiaTriDinhGia DECIMAL(18,2)
)
AS
BEGIN

    INSERT INTO KhachHang
    (
        HoTen,
        SoDT,
        CCCD,
        DiaChi
    )
    VALUES
    (
        @HoTen,
        @SoDT,
        @CCCD,
        @DiaChi
    );

    DECLARE @MaKH INT =
    (
        SELECT MAX(MaKH)
        FROM KhachHang
    );

    INSERT INTO HopDong
    (
        MaKH,
        TienGoc,
        Deadline1,
        Deadline2,
        SoTienConNo
    )
    VALUES
    (
        @MaKH,
        @TienGoc,
        @Deadline1,
        @Deadline2,
        @TienGoc
    );

    DECLARE @MaHD INT =
    (
        SELECT MAX(MaHD)
        FROM HopDong
    );

    INSERT INTO TaiSan
    (
        TenTaiSan,
        GiaTriDinhGia
    )
    VALUES
    (
        @TenTaiSan,
        @GiaTriDinhGia
    );

    DECLARE @MaTS INT =
    (
        SELECT MAX(MaTS)
        FROM TaiSan
    );

    INSERT INTO ChiTietHopDong
    (
        MaHD,
        MaTS
    )
    VALUES
    (
        @MaHD,
        @MaTS
    );

END;
GO
```

<img src="Screenshots/18.png" width="100%">

---

## Ảnh 19: Test Procedure tạo hợp đồng
- Ý nghĩa:
Kiểm tra procedure tạo hợp đồng mới.
- Tác dụng:
Test thêm khách hàng.
Test tạo hợp đồng.
Test thêm tài sản.

```sql
EXEC sp_TaoHopDong
    N'Lê Văn C',
    '0933333333',
    '333333333',
    N'Bắc Ninh',
    15000000,
    '2026-05-25',
    '2026-06-10',
    N'Macbook Pro M3',
    35000000;
GO
```

<img src="Screenshots/19.png" width="100%">

---

## Ảnh 20: Procedure xử lý trả nợ
- Ý nghĩa: Xử lý nghiệp vụ khách mang tiền đến trả nợ.
- Tác dụng:
Kiểm tra thanh lý.
Ghi log thanh toán.
Cập nhật dư nợ.
Cập nhật trạng thái hợp đồng.
Trả tài sản nếu thanh toán đủ.

```sql
CREATE OR ALTER PROCEDURE sp_TraNo
(
    @MaHD INT,
    @SoTienTra DECIMAL(18,2),
    @NguoiThu NVARCHAR(100)
)
AS
BEGIN

    DECLARE @TongNo DECIMAL(18,2);
    DECLARE @ConNo DECIMAL(18,2);
    DECLARE @IsSold BIT;

    SELECT
        @TongNo =
        dbo.fn_CalcMoneyContract
        (
            MaHD,
            GETDATE()
        ),

        @ConNo = SoTienConNo,

        @IsSold = IsSold

    FROM HopDong
    WHERE MaHD = @MaHD;

    IF @IsSold = 1
    BEGIN
        PRINT N'Tài sản đã bị thanh lý';
        RETURN;
    END

    SET @ConNo = @TongNo - @SoTienTra;

    INSERT INTO LichSuThanhToan
    (
        MaHD,
        SoTienTra,
        SoTienConLai,
        NguoiThu
    )
    VALUES
    (
        @MaHD,
        @SoTienTra,
        @ConNo,
        @NguoiThu
    );

    UPDATE HopDong
    SET SoTienConNo = @ConNo
    WHERE MaHD = @MaHD;

    IF @ConNo <= 0
    BEGIN

        UPDATE HopDong
        SET TrangThai = N'Đã thanh toán đủ',
            SoTienConNo = 0
        WHERE MaHD = @MaHD;

        UPDATE TaiSan
        SET TrangThai = N'Đã trả khách'
        WHERE MaTS IN
        (
            SELECT MaTS
            FROM ChiTietHopDong
            WHERE MaHD = @MaHD
        );

        PRINT N'Đã thanh toán toàn bộ';

    END

    ELSE
    BEGIN

        UPDATE HopDong
        SET TrangThai = N'Đang trả góp'
        WHERE MaHD = @MaHD;

        PRINT N'Còn nợ: '
            + CAST(@ConNo AS NVARCHAR);

    END

END;
GO
```

<img src="Screenshots/20.png" width="100%">

---

## Ảnh 21: Test Procedure trả nợ
- Ý nghĩa: Kiểm tra xử lý khách trả tiền.
- Tác dụng:
Test trả góp.
Test cập nhật dư nợ.
Test log thanh toán.

```sql
EXEC sp_TraNo
    1,
    3000000,
    N'Admin';
GO
```

<img src="Screenshots/21.png" width="100%">

---

## Ảnh 22: Kiểm tra lịch sử thanh toán
- Ý nghĩa: Kiểm tra audit log dòng tiền.
- Tác dụng:
Theo dõi lịch sử trả tiền.
Kiểm tra số nợ còn lại.

```sql
SELECT *
FROM LichSuThanhToan;
GO
```

<img src="Screenshots/22.png" width="100%">

---

## Ảnh 23: Gợi ý tài sản có thể trả cho khách
- Ý nghĩa: Kiểm tra tài sản đủ điều kiện hoàn trả.
- Đảm bảo: Giá trị tài sản còn lại >= dư nợ

```sql
SELECT
    ts.MaTS,
    ts.TenTaiSan,
    ts.GiaTriDinhGia,
    hd.SoTienConNo

FROM TaiSan ts

INNER JOIN ChiTietHopDong ct
ON ts.MaTS = ct.MaTS

INNER JOIN HopDong hd
ON ct.MaHD = hd.MaHD

WHERE
    hd.MaHD = 1
    AND ts.GiaTriDinhGia >= hd.SoTienConNo;
GO
```

<img src="Screenshots/23.png" width="100%">

---

# PHẦN 7: TRIGGER
## Ảnh 24: Trigger chuyển nợ xấu
- Ý nghĩa: Tự động chuyển trạng thái hợp đồng thành nợ xấu.
- Tác dụng:
Quản lý quá hạn tự động.
Theo dõi hợp đồng khó đòi.

```sql
CREATE OR ALTER TRIGGER trg_NoXau
ON HopDong
AFTER INSERT, UPDATE
AS
BEGIN

    UPDATE HopDong
    SET TrangThai = N'Quá hạn (nợ xấu)'
    WHERE
        Deadline1 < GETDATE()
        AND TrangThai IN
        (
            N'Đang vay',
            N'Đang trả góp'
        );

END;
GO
```

<img src="Screenshots/24.png" width="100%">

---

## Ảnh 25: Trigger sẵn sàng thanh lý
- Ý nghĩa: Chuyển tài sản sang trạng thái thanh lý.
- Tác dụng:
Đúng quy trình cầm đồ.
Quản lý tài sản nợ xấu.

```sql
CREATE OR ALTER TRIGGER trg_SanSangThanhLy
ON HopDong
AFTER INSERT, UPDATE
AS
BEGIN

    UPDATE TaiSan
    SET TrangThai = N'Sẵn sàng thanh lý'
    WHERE MaTS IN
    (
        SELECT ct.MaTS
        FROM ChiTietHopDong ct
        INNER JOIN HopDong hd
        ON ct.MaHD = hd.MaHD
        WHERE
            hd.TrangThai = N'Quá hạn (nợ xấu)'
            AND hd.Deadline2 < GETDATE()
    );

END;
GO
```

<img src="Screenshots/25.png" width="100%">

---

## Ảnh 26: Trigger đã bán thanh lý
- Ý nghĩa: Tự động cập nhật trạng thái tài sản sau thanh lý.
- Tác dụng:
Đồng bộ dữ liệu tài sản.
Quản lý tài sản đã bán.

```sql
CREATE OR ALTER TRIGGER trg_DaBanThanhLy
ON HopDong
AFTER UPDATE
AS
BEGIN

    UPDATE TaiSan
    SET TrangThai = N'Đã bán thanh lý'
    WHERE MaTS IN
    (
        SELECT ct.MaTS
        FROM ChiTietHopDong ct
        INNER JOIN inserted i
        ON ct.MaHD = i.MaHD
        WHERE i.TrangThai = N'Đã thanh lý tài sản'
    );

END;
GO
```

<img src="Screenshots/26.png" width="100%">

---

## Ảnh 27: Test Trigger
- Ý nghĩa: Kiểm tra trigger hoạt động.
- Tác dụng:
Test nợ xấu.
Test thanh lý tài sản.

```sql
UPDATE HopDong
SET Deadline1 = '2026-01-01'
WHERE MaHD = 1;

UPDATE HopDong
SET Deadline2 = '2026-01-10'
WHERE MaHD = 1;

UPDATE HopDong
SET TrangThai = N'Đã thanh lý tài sản'
WHERE MaHD = 1;
GO
```

<img src="Screenshots/27.png" width="100%">

---

# PHẦN 8: QUERY NGHIỆP VỤ
## Ảnh 28: Danh sách nợ xấu
- Ý nghĩa: Xuất danh sách khách hàng quá hạn.
- Tác dụng: Theo dõi nợ khó đòi.

```sql
SELECT
    kh.HoTen,
    kh.SoDT,
    hd.TienGoc,

    DATEDIFF
    (
        DAY,
        hd.Deadline1,
        GETDATE()
    ) AS SoNgayQuaHan,

    dbo.fn_CalcMoneyContract
    (
        hd.MaHD,
        GETDATE()
    ) AS TongNoHienTai,

    dbo.fn_CalcMoneyContract
    (
        hd.MaHD,
        DATEADD(MONTH,1,GETDATE())
    ) AS TongNoSau1Thang

FROM HopDong hd

INNER JOIN KhachHang kh
ON hd.MaKH = kh.MaKH

WHERE
    hd.Deadline1 < GETDATE();
GO
```

<img src="Screenshots/28.png" width="100%">

---

## Ảnh 29: Danh sách tài sản sẵn sàng thanh lý
- Ý nghĩa: Hiển thị các tài sản đã quá hạn và đủ điều kiện thanh lý.
- Tác dụng:
Hỗ trợ quản lý kho thanh lý.
Theo dõi tài sản nợ xấu.

```sql
SELECT
    ts.MaTS,
    ts.TenTaiSan,
    ts.GiaTriDinhGia,
    ts.TrangThai,
    hd.TrangThai AS TrangThaiHopDong

FROM TaiSan ts

INNER JOIN ChiTietHopDong ct
ON ts.MaTS = ct.MaTS

INNER JOIN HopDong hd
ON ct.MaHD = hd.MaHD

WHERE
    ts.TrangThai = N'Sẵn sàng thanh lý';
GO
```

<img src="Screenshots/29.png" width="100%">

---

## Ảnh 30: Tổng hợp công nợ hợp đồng
- Ý nghĩa: Thống kê tổng nợ hiện tại của toàn bộ hợp đồng.
- Tác dụng:
Hỗ trợ quản lý tài chính.
Theo dõi tình trạng công nợ.

```sql
SELECT
    hd.MaHD,
    kh.HoTen,
    hd.TienGoc,
    hd.SoTienConNo,
    hd.TrangThai

FROM HopDong hd

INNER JOIN KhachHang kh
ON hd.MaKH = kh.MaKH;
GO
```

<img src="Screenshots/30.png" width="100%">

---

# PHẦN 9: CURSOR
## Ảnh 31: Cursor duyệt hợp đồng
- Ý nghĩa: Duyệt toàn bộ hợp đồng trong hệ thống.
- Tác dụng:
Minh họa kỹ thuật CURSOR.
Kiểm tra trạng thái hợp đồng.

```sql
DECLARE @MaHD INT,
        @TrangThai NVARCHAR(50);

DECLARE cur_HopDong CURSOR FOR

SELECT
    MaHD,
    TrangThai
FROM HopDong;

OPEN cur_HopDong;

FETCH NEXT FROM cur_HopDong
INTO @MaHD, @TrangThai;

WHILE @@FETCH_STATUS = 0
BEGIN

    PRINT N'Hợp đồng: '
        + CAST(@MaHD AS NVARCHAR)
        + N' - '
        + @TrangThai;

    FETCH NEXT FROM cur_HopDong
    INTO @MaHD, @TrangThai;

END;

CLOSE cur_HopDong;
DEALLOCATE cur_HopDong;
GO
```

<img src="Screenshots/31.png" width="100%">

---

# PHẦN 10: GIA HẠN HỢP ĐỒNG
## Ảnh 32: Procedure gia hạn hợp đồng
- Ý nghĩa: Gia hạn Deadline1 và Deadline2 khi khách trả đủ lãi hiện tại.
Tác dụng:
Tránh bị tính lãi kép.
Hỗ trợ nghiệp vụ gia hạn.

```sql
CREATE OR ALTER PROCEDURE sp_GiaHanHopDong
(
    @MaHD INT,
    @SoNgayGiaHan INT
)
AS
BEGIN

    UPDATE HopDong
    SET
        Deadline1 =
        DATEADD
        (
            DAY,
            @SoNgayGiaHan,
            Deadline1
        ),

        Deadline2 =
        DATEADD
        (
            DAY,
            @SoNgayGiaHan,
            Deadline2
        )

    WHERE MaHD = @MaHD;

END;
GO
```

<img src="Screenshots/32.png" width="100%">

---

## Ảnh 33: Test gia hạn hợp đồng
- Ý nghĩa: Kiểm tra chức năng gia hạn hợp đồng.
- Tác dụng:
Test cập nhật deadline.
Kiểm tra procedure hoạt động.

```sql
EXEC sp_GiaHanHopDong
    1,
    15;
GO
```

<img src="Screenshots/33.png" width="100%">

---

# PHẦN 11: KIỂM TRA KẾT QUẢ
## Ảnh 34: Kiểm tra trạng thái hợp đồng
- Ý nghĩa: Kiểm tra dữ liệu sau toàn bộ xử lý nghiệp vụ.
- Tác dụng:
Kiểm tra trigger.
Kiểm tra trả góp.
Kiểm tra thanh lý.

```sql
SELECT *
FROM HopDong;
GO
```

<img src="Screenshots/34.png" width="100%">

---

## Ảnh 35: Kiểm tra trạng thái tài sản
- Ý nghĩa: Kiểm tra trạng thái tài sản cuối cùng.
- Tác dụng:
Theo dõi tài sản đã trả.
Theo dõi tài sản thanh lý.

```sql
SELECT *
FROM TaiSan;
GO
```

<img src="Screenshots/35.png" width="100%">

---

# Kết luận
- Kết quả đạt được
- Xây dựng hệ thống quản lý cầm đồ bằng SQL Server 2022.
- Thiết kế cơ sở dữ liệu chuẩn hóa 3NF.
- Xây dựng đầy đủ:
- Function
- Procedure
- Trigger
- Query nghiệp vụ
- Cursor
- Audit Log