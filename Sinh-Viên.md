# sp_LayDsLopTheoTenKhoa
```
CREATE PROCEDURE [dbo].[sp_LayDsLopTheoTenKhoa] @TenKhoa NVARCHAR(255)
AS
	DECLARE @maKhoa NVARCHAR(8)
	SET @maKhoa = (SELECT dbo.KHOA.MAKH FROM dbo.KHOA WHERE TENKH = @TenKhoa)
	PRINT @maKhoa
	IF (@maKhoa IS NOT NULL and @maKhoa <> '')
		BEGIN
			SELECT dbo.LOP.MALOP, dbo.LOP.TENLOP FROM dbo.LOP WHERE MAKH = @maKhoa
		END
	ELSE
		BEGIN
			SET @maKhoa = (SELECT MAKH FROM LINK_QLDSV.QLDSV.dbo.KHOA WHERE TENKH = @TenKhoa)
            IF (@maKhoa IS NOT NULL and @maKhoa <> '')
				BEGIN
					SELECT MALOP, TENLOP FROM LINK_QLDSV.QLDSV.dbo.LOP WHERE MAKH = @maKhoa
				END
		END
```

# sp_LayDsSinhVienTheoLop
```
CREATE PROCEDURE [dbo].[sp_LayDsSinhVienTheoLop] @MaLop NVARCHAR(255)
AS
	SELECT * FROM dbo.SINHVIEN WHERE MALOP = @MaLop
```    
