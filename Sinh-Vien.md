# sp_LayDsLopTheoKhoa
```
CREATE PROCEDURE [dbo].[sp_LayDsLopTheoKhoa] @MaKhoa NVARCHAR(255)
AS
	IF (EXISTS(SELECT 1 FROM dbo.LOP WHERE MAKH = @MaKhoa))
	BEGIN
		 SELECT dbo.LOP.MALOP, dbo.LOP.TENLOP FROM dbo.LOP WHERE MAKH = @MaKhoa
	END
	ELSE IF (EXISTS(SELECT 1 FROM LINK_QLDSV.QLDSV.dbo.LOP WHERE MAKH = @MaKhoa))
	BEGIN
		 SELECT MALOP, TENLOP FROM LINK_QLDSV.QLDSV.dbo.LOP WHERE MAKH = @MaKhoa		
	END
```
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
ALTER PROCEDURE [dbo].[sp_LayDsSinhVienTheoLop] @MaLop NVARCHAR(255)
AS
	IF (EXISTS(SELECT 1 FROM dbo.LOP WHERE MALOP = @MaLop))
		SELECT * FROM dbo.SINHVIEN WHERE MALOP = @MaLop
    ELSE IF (EXISTS(SELECT 1 FROM LINK_QLDSV.QLDSV.dbo.LOP WHERE MALOP = @MaLop))
		SELECT * FROM LINK_QLDSV.QLDSV.dbo.SINHVIEN WHERE MALOP = @MaLop
		
```
# sp_DanhSachSinhVienTheoLop_Insert
```
CREATE PROCEDURE [dbo].[sp_DanhSachSinhVienTheoLop_Insert] (@MASV NCHAR(8),
@HO	NVARCHAR(40),
@TEN NVARCHAR(10),
@MALOP NVARCHAR(8),
@PHAI BIT,
@NGAYSINH DATETIME,
@NOISINH NVARCHAR(40),
@DIACHI NVARCHAR(80),
@NGHIHOC BIT
)
AS
	IF (EXISTS(SELECT 1 FROM dbo.LOP WHERE MALOP = @MALOP))
	BEGIN
		INSERT INTO dbo.SINHVIEN 
				( MASV ,
				  HO ,
				  TEN ,
				  MALOP,
				  PHAI ,
				  NGAYSINH ,
				  NOISINH ,
				  DIACHI ,
				  NGHIHOC
				)
		VALUES  ( @MASV , -- MASV - nchar(8)
				  @HO , -- HO - nvarchar(40)
				  @TEN , -- TEN - nvarchar(10)
				  @MALOP,  -- MALOP - nchar(8)
				  @PHAI , -- PHAI - bit
				  @NGAYSINH , -- NGAYSINH - datetime
				  @NOISINH , -- NOISINH - nvarchar(40)
				  @DIACHI , -- DIACHI - nvarchar(80)
				  @NGHIHOC -- NGHIHOC - bit
				)
	END
	ELSE IF (EXISTS(SELECT 1 FROM LINK_QLDSV.QLDSV.dbo.LOP WHERE MALOP = @MALOP))
	BEGIN
		INSERT INTO LINK_QLDSV.QLDSV.dbo.SINHVIEN 
					( MASV ,
					  HO ,
					  TEN ,
					  MALOP,
					  PHAI ,
					  NGAYSINH ,
					  NOISINH ,
					  DIACHI ,
					  NGHIHOC
					)
			VALUES  ( @MASV , -- MASV - nchar(8)
					  @HO , -- HO - nvarchar(40)
					  @TEN , -- TEN - nvarchar(10)
					  @MALOP,  -- MALOP - nchar(8)
					  @PHAI , -- PHAI - bit
					  @NGAYSINH , -- NGAYSINH - datetime
					  @NOISINH , -- NOISINH - nvarchar(40)
					  @DIACHI , -- DIACHI - nvarchar(80)
					  @NGHIHOC -- NGHIHOC - bit
					)
	END

```    

# sp_DanhSachSinhVienTheoLop_Update
```
CREATE PROCEDURE [dbo].[sp_DanhSachSinhVienTheoLop_Update] (@MASV NCHAR(8),
@HO	NVARCHAR(40),
@TEN NVARCHAR(10),
@PHAI BIT,
@NGAYSINH DATETIME,
@NOISINH NVARCHAR(40),
@DIACHI NVARCHAR(80),
@NGHIHOC BIT
)
AS
	IF (EXISTS(SELECT 1 FROM dbo.SINHVIEN WHERE MASV = @MASV))
	BEGIN
		UPDATE dbo.SINHVIEN
		Set	HO = @HO,
			TEN = @TEN,
			PHAI = @PHAI,
			NGAYSINH  = @NGAYSINH,
			NOISINH = @NOISINH,
			DIACHI = @DIACHI,
			NGHIHOC = @NGHIHOC
		WHERE MASV = @MASV
	END
	ELSE IF (EXISTS(SELECT 1 FROM LINK_QLDSV.QLDSV.dbo.SINHVIEN WHERE MASV = @MASV))
	BEGIN
		UPDATE LINK_QLDSV.QLDSV.dbo.SINHVIEN
		Set	HO = @HO,
			TEN = @TEN,
			PHAI = @PHAI,
			NGAYSINH  = @NGAYSINH,
			NOISINH = @NOISINH,
			DIACHI = @DIACHI,
			NGHIHOC = @NGHIHOC
		WHERE MASV = @MASV
	END
```
# sp_DanhSachSinhVienTheoLop_Delete
```
CREATE PROCEDURE [dbo].[sp_DanhSachSinhVienTheoLop_Delete] 
@MASV NCHAR(8)
AS
	IF (EXISTS( SELECT 1 FROM dbo.SINHVIEN WHERE MASV = @MASV))
	BEGIN
		DELETE FROM dbo.SINHVIEN WHERE MASV = @MASV
		RETURN 1
	END
        ELSE IF (EXISTS( SELECT 1 FROM LINK_QLDSV.QLDSV.dbo.SINHVIEN WHERE MASV = @MASV))
	BEGIN
		DELETE FROM LINK_QLDSV.QLDSV.dbo.SINHVIEN WHERE MASV = @MASV
		RETURN 1
	END
	RETURN 0
```

# sp_KiemTraMaSV
```
CREATE PROCEDURE [dbo].[sp_KiemTraMaSV] @MASV NVARCHAR(255)
AS
	 if exists(select MASV from dbo.SINHVIEN WHERE MASV =@MASV)
		 RETURN 1
	else if exists(select MASV from LINK_QLDSV.QLDSV.dbo.SINHVIEN WHERE MASV = @MASV)
		 RETURN 1
	else
		 RETURN 0
```

# sp_TimSinhVienTheoMa
```
ALTER procedure [dbo].[sp_TimSinhVienTheoMa]
  @MASV NVARCHAR(10)
AS
	if exists(select HO, TEN from dbo.SINHVIEN where MASV =  @MASV)
		select HO, TEN from dbo.SINHVIEN where MASV =  @MASV
	ELSE IF (EXISTS(SELECT  HO, TEN  FROM LINK_QLDSV.QLDSV.dbo.SINHVIEN WHERE MASV = @MASV))
		SELECT  HO, TEN  FROM LINK_QLDSV.QLDSV.dbo.SINHVIEN WHERE MASV = @MASV
```