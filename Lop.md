# sp_TIMLOP
```
CREATE procedure [dbo].[sp_TIMLOP]
  @MALOP NVARCHAR(255)
AS
	 if exists(select MALOP from LOP where MALOP = @MALOP)
		 RETURN 1
	else if exists(select MALOP from LINK_QLDSV.QLDSV.dbo.LOP where MALOP = @MALOP)
		 RETURN 1
	else
		 RETURN 0
```

# sp_InsertLop  /// Dùng khi undo Xóa
```
CREATE PROCEDURE [dbo].[sp_InsertLop]
@maLop NVARCHAR(255),
@tenLop NVARCHAR(255),
@maKH NVARCHAR(255)

AS
	DECLARE @t INT
	EXEC @t = [dbo].[sp_KiemTraTenLop] @TENLOP = @tenLop  -- nvarchar(40)
	
	if (exists(select MALOP from LOP where MALOP =@MALOP)
		OR @t = 0)
		 RETURN 1
	else if (exists(select MALOP from LINK_QLDSV.QLDSV.dbo.LOP where MALOP =@maLop)
				OR @t = 0)
		 RETURN 1
	ELSE IF exists(select MAKH from dbo.KHOA where MAKH = @maKH)
	BEGIN
		INSERT INTO dbo.LOP
		        ( MALOP, TENLOP, MAKH)
		VALUES  ( @maLop, -- MALOP - nchar(8)
		          @tenLop, -- TENLOP - nvarchar(40)
		          @maKH -- MAKH - nchar(8)
		          )
		
		SELECT MALOP, TENLOP, MAKH FROM dbo.LOP WHERE MALOP = @maLop
	
	END	
	ELSE
	BEGIN
		INSERT INTO LINK_QLDSV.QLDSV.dbo.LOP
		        ( MALOP, TENLOP, MAKH)
		VALUES  ( @maLop, -- MALOP - nchar(8)
		          @tenLop, -- TENLOP - nvarchar(40)
		          @maKH -- MAKH - nchar(8)
		          )

		SELECT MALOP, TENLOP, MAKH FROM LINK_QLDSV.QLDSV.dbo.LOP WHERE MALOP = @maLop
		
	END
	RETURN 0
```

# sp_KiemTraLopTonTaiSinhVien
```
CREATE procedure [dbo].[sp_KiemTraLopTonTaiSinhVien]
  @MALOP NVARCHAR(255)
AS
	if exists(select MALOP from dbo.SINHVIEN where MALOP =@MALOP)
		RETURN 1
	ELSE IF (EXISTS(SELECT MALOP FROM LINK_QLDSV.QLDSV.dbo.LOP WHERE MALOP = @MALOP))
		RETURN 1

	RETURN 0
```

# sp_KiemTraTenLop
```
CREATE PROCEDURE [dbo].[sp_KiemTraTenLop] @TENLOP NVARCHAR(40)
AS
	 if exists(select TENLOP from LOP where TENLOP = @TENLOP)
	 BEGIN	
		 SELECT TENLOP FROM dbo.LOP WHERE TENLOP = @TENLOP
                 RETURN 0
	 END
                 
	 ELSE if exists(select TENLOP from LINK_QLDSV.QLDSV.dbo.LOP where TENLOP = @TENLOP)
	 BEGIN
	 	SELECT TENLOP FROM LINK_QLDSV.QLDSV.dbo.LOP WHERE TENLOP = @TENLOP
	        RETURN 0
         END
		RETURN 1
```
# sp_UndoHieuChinh
```
CREATE PROCEDURE [dbo].[sp_UndoHieuChinh] 
(@MALOP NCHAR(8), @TENLOP NVARCHAR(40))
AS
	IF (EXISTS(SELECT 1 FROM dbo.LOP WHERE MALOP = @MALOP))
	BEGIN
		UPDATE dbo.LOP
		SET TENLOP = @TENLOP
		WHERE MALOP = @MALOP
    END
	ELSE IF (EXISTS(SELECT 1 FROM LINK_QLDSV.QLDSV.dbo.LOP WHERE MALOP = @MALOP))
	BEGIN
		UPDATE LINK_QLDSV.QLDSV.dbo.LOP
		SET TENLOP = @TENLOP
		WHERE MALOP = @MALOP
	END

```

# sp_UndoThemLop
```
CREATE PROCEDURE [dbo].[sp_UndoThemLop] @MALOP NVARCHAR(255)
AS
	IF (EXISTS(SELECT 1 FROM dbo.LOP WHERE MALOP = @MALOP))
		DELETE FROM dbo.LOP WHERE MALOP = @MALOP
	ELSE IF (EXISTS(SELECT 1 FROM LINK_QLDSV.QLDSV.dbo.LOP WHERE MALOP = @MALOP))
		DELETE FROM LINK_QLDSV.QLDSV.dbo.LOP WHERE MALOP = @MALOP
```

# sp_LayMaKhoaTheoTenKhoa
```
CREATE PROCEDURE [dbo].[sp_LayMaKhoaTheoTenKhoa]
@TENKHOA nchar(40)
AS
	if exists(select MAKH from dbo.KHOA where TENKH = @TENKHOA)
	BEGIN
		select MAKH from dbo.KHOA where TENKH = @TENKHOA
		RETURN 1
	END
	else if exists(select MAKH from LINK_QLDSV.QLDSV.dbo.KHOA WHERE TENKH = @TENKHOA)
	BEGIN
		select MAKH from LINK_QLDSV.QLDSV.dbo.KHOA where TENKH = @TENKHOA		
		RETURN 1
	END

	RETURN 0		
```