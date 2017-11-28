# sp_LayDiemSinhVien
```
ALTER PROCEDURE [dbo].[sp_LayDiemSinhVien]
@maLop NVARCHAR(255),
@maMH NCHAR(8),
@lan SMALLINT
AS
	if exists(select MALOP from LOP where MALOP =@maLop)
		SELECT a.MASV AS MASV, a.HOTEN AS HOTEN, ISNULL(b.Diem, -1 )
		FROM (SELECT MASV, (HO + ' ' + TEN) AS HOTEN FROM dbo.SINHVIEN WHERE MALOP = @maLop) a LEFT OUTER JOIN
			 (SELECT DIEM AS Diem, MASV FROM dbo.DIEM WHERE LAN = @lan AND MAMH = @maMH) b
			ON a.MASV = b.MASV 
	else if exists(select MALOP from LINK_QLDSV.QLDSV.dbo.LOP where MALOP =@maLop)
		SELECT a.MASV AS MASV, a.HOTEN AS HOTEN, ISNULL(b.Diem, -1 )
		FROM (SELECT MASV, (HO + ' ' + TEN) AS HOTEN FROM LINK_QLDSV.QLDSV.dbo.SINHVIEN WHERE MALOP = @maLop) a 
		LEFT OUTER JOIN (SELECT DIEM AS Diem, MASV from LINK_QLDSV.QLDSV.dbo.DIEM WHERE LAN = @lan AND MAMH = @maMH) b
			ON a.MASV = b.MASV 
```
