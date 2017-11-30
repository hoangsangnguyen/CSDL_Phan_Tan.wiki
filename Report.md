# sp_InDanhSachSinhVien
```
CREATE procedure [dbo].[sp_InDanhSachSinhVien]
@MALOP NVARCHAR(10)
AS
Begin
	if (exists(select 1 from LOP where MALOP = @MALOP))
		select HO, TEN, PHAI, NGAYSINH, NOISINH, DIACHI from SINHVIEN where MALOP = @MALOP  Order By HO, TEN asc
	else if (exists(select 1 from LINK_QLDSV.QLDSV.dbo.LOP where MALOP = @MALOP))
		select HO, TEN, PHAI, NGAYSINH, NOISINH, DIACHI from LINK_QLDSV.QLDSV.dbo.SINHVIEN where MALOP = @MALOP  Order By HO, TEN asc

End
	
```