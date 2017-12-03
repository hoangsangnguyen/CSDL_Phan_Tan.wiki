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

# sp_InPhieuDiemCaNhan
```
Create PROCEDURE [dbo].[sp_InPhieuDiemCaNhan]
@MASV char(8)
as
if exists(select MASV from DIEM where MASV = @MASV)
BEGIN
select TENMH, maxDIEM 
from (select MASV ,MAMH, MAX(DIEM) as maxDIEM from DIEM GROUP BY MAMH,MASV) as x, MONHOC
where MASV = @MASV and x.MAMH = MONHOC.MAMH 
order by TENMH
END
else if exists(select MASV from LINK_QLDSV.QLDSV.dbo.DIEM where MASV = @MASV)
BEGIN
select TENMH, maxDIEM 
from (select MASV, MAMH, MAX(DIEM) as maxDIEM from LINK_QLDSV.QLDSV.dbo.DIEM group by MAMH,MASV) as x, LINK_QLDSV.QLDSV.dbo.MONHOC 
where  MASV = @MASV and  x.MAMH = MONHOC.MAMH 
order by TENMH
END

```

# sp_InDsSinhVienTheoLop
```
create PROCEDURE [dbo].[sp_InDsSinhVienTheoLop] @MaLop NVARCHAR(255)
AS
	IF (EXISTS(SELECT 1 FROM dbo.LOP WHERE MALOP = @MaLop))
		SELECT MASV, HO + '' + TEN as HOTEN  FROM dbo.SINHVIEN WHERE MALOP = @MaLop
    ELSE IF (EXISTS(SELECT 1 FROM LINK_QLDSV.QLDSV.dbo.LOP WHERE MALOP = @MaLop))
		SELECT MASV, HO + '' + TEN as HOTEN FROM LINK_QLDSV.QLDSV.dbo.SINHVIEN WHERE MALOP = @MaLop
```