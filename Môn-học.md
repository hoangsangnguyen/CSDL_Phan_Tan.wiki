# sp_TIMMONHOC
```
CREATE procedure [dbo].[sp_TIMMONHOC]
  @X NVARCHAR(255)
AS
	 if exists(select MAMH from MONHOC where MAMH =@X)
		 RETURN 1
	else
		 RETURN 0
```

# sp_KiemTraTenMonHoc
```
CREATE PROCEDURE [dbo].[sp_KiemTraTenMonHoc] @TENMH NVARCHAR(255)
AS
	if exists(select TENMH from MONHOC where TENMH  = @TENMH)
		 RETURN 1
	else
		 RETURN 0
```

# sp_KiemTraMonHocTonTaiDiem
```
Create procedure [dbo].[sp_KiemTraMonHocTonTaiDiem]
  @MAMH NVARCHAR(255)
AS
	if exists(select MAMH from dbo.DIEM where MAMH =@MAMH)
		RETURN 1
	else
		RETURN 0
```