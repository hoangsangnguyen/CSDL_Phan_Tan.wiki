# sp_TIMLOP
```
CREATE procedure [dbo].[sp_TIMLOP]
  @X NVARCHAR(255)
AS
	 if exists(select MALOP from LOP where MALOP =@X)
		 RETURN 1
	else if exists(select MALOP from LINK_QLDSV.QLDSV.dbo.LOP where MALOP =@X)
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
	 if exists(select MALOP from LOP where MALOP =@MALOP)
		 RETURN 0
	else if exists(select MALOP from LINK_QLDSV.QLDSV.dbo.LOP where MALOP =@maLop)
		 RETURN 0
	else
		INSERT INTO dbo.LOP
		        ( MALOP, TENLOP, MAKH)
		VALUES  ( @maLop, -- MALOP - nchar(8)
		          @tenLop, -- TENLOP - nvarchar(40)
		          @maKH -- MAKH - nchar(8)
		          )
	
	RETURN 1

```

# sp_KiemTraLopTonTaiSinhVien
```
ALTER procedure [dbo].[sp_KiemTraLopTonTaiSinhVien]
  @MALOP NVARCHAR(255)
AS
	 if exists(select MALOP from dbo.SINHVIEN where MALOP =@MALOP)
		 --BEGIN
   --			SELECT TENLOP, TENKH=
			--	(Select TENKH from KHOA
			--	where MAKH = (select MAKH from LOP WHERE MALOP = @X))
			--FROM LOP WHERE MALOP = @X
		 --END
		RETURN 1
		
		RETURN 0
```

# sp_KiemTraTenLop
```
CREATE PROCEDURE [dbo].[sp_KiemTraTenLop] @TENLOP NVARCHAR(255)
AS
	 if exists(select TENLOP from LOP where TENLOP =@TENLOP)
		 RETURN 1
	else if exists(select TENLOP from LINK_QLDSV.QLDSV.dbo.LOP where TENLOP =@TENLOP)
		 RETURN 1
	else
		 RETURN 0
```