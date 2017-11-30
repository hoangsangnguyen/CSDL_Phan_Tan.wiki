# sp_LayDiemSinhVien
```
ALTER PROCEDURE [dbo].[sp_LayDiemSinhVien]
@maLop NVARCHAR(255),
@maMH NCHAR(8),
@lan SMALLINT
AS
	if exists(select MALOP from LOP where MALOP =@maLop)
		SELECT a.MASV AS MASV, a.HOTEN AS HOTEN, b.Diem
		FROM (SELECT MASV, (HO + ' ' + TEN) AS HOTEN FROM dbo.SINHVIEN WHERE MALOP = @maLop) a LEFT OUTER JOIN
			 (SELECT DIEM AS Diem, MASV FROM dbo.DIEM WHERE LAN = @lan AND MAMH = @maMH) b
			ON a.MASV = b.MASV 
	else if exists(select MALOP from LINK_QLDSV.QLDSV.dbo.LOP where MALOP =@maLop)
		SELECT a.MASV AS MASV, a.HOTEN AS HOTEN, b.Diem
		FROM (SELECT MASV, (HO + ' ' + TEN) AS HOTEN FROM LINK_QLDSV.QLDSV.dbo.SINHVIEN WHERE MALOP = @maLop) a 
		LEFT OUTER JOIN (SELECT DIEM AS Diem, MASV from LINK_QLDSV.QLDSV.dbo.DIEM WHERE LAN = @lan AND MAMH = @maMH) b
			ON a.MASV = b.MASV 
```

# sp_InsertAndUpdateDiem
```
/*
-- Run this code first, then comment and run the code below
CREATE TYPE DIEM_UPDATE AS TABLE
(
	MANV NCHAR(8) NOT NULL,
	MAMH NCHAR(8) NOT NULL,
	LAN SMALLINT NOT NULL,
	DIEM FLOAT
)
*/
ALTER PROCEDURE [dbo].[sp_InsertAndUpdateDiem]
@table_temp dbo.DIEM_UPDATE READONLY,
@maKhoa NCHAR(8)
AS
	DECLARE @s NVARCHAR(100)
	DECLARE @MyTableVar table(  
		MASV NCHAR(8) NOT NULL,  
		MAMH NCHAR(8) NOT NULL,  
		LAN SMALLINT NOT NULL,  
		DIEM FLOAT);  
	
	INSERT INTO @MyTableVar
	        ( MASV, MAMH, LAN, DIEM )
	SELECT MASV, MAMH, LAN, DIEM FROM @table_temp 
	UNION
	SELECT MASV, MAMH, LAN, DIEM from dbo.DIEM	 
		WHERE ( rtrim(MASV) + RTRIM(MAMH) + ' ' + RTRIM(TRY_CONVERT(NVARCHAR(8),LAN))) NOT IN 
		(SELECT (rtrim(MASV) + RTRIM(MAMH) + ' ' + RTRIM(TRY_CONVERT(NVARCHAR(8),LAN))) FROM @table_temp)
	
	DELETE FROM dbo.DIEM
	INSERT INTO dbo.DIEM
	        ( MASV, MAMH, LAN, DIEM )
	SELECT MASV, MAMH, LAN, DIEM FROM  @MyTableVar

	SELECT * FROM dbo.DIEM

```