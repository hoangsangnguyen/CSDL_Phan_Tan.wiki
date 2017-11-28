# sp_InDanhSachSinhVien
```
Create procedure [dbo].[sp_InDanhSachSinhVien]
AS
Begin
	select HO, TEN, PHAI, NGAYSINH, NOISINH, DIACHI from SINHVIEN Order By HO, TEN asc
End
```