# sp_KiemTraTaiKhoanDaDangKy

```

Create PROC [dbo].[sp_KiemTraTaiKhoanDaDangKy]
@TENUSER NCHAR(8)
AS
BEGIN 
IF (EXISTS(SELECT MAGV FROM dbo.GIAOVIEN WHERE GIAOVIEN.MAGV = @TENUSER))
BEGIN
	IF EXISTS (SELECT USERNAME = @TENUSER
	   FROM sys.sysusers 
	   WHERE UID = (SELECT GROUPUID 
					 FROM SYS.SYSMEMBERS 
				   WHERE MEMBERUID= (SELECT UID FROM sys.sysusers  WHERE NAME=@TENUSER)))
		RETURN 1 -- TON TAI
	ELSE 
		RETURN 0 -- CHUA TON TAI
END
ELSE
	RETURN -1 --KHONG CO ID
END

```

# sp_TaoTaiKhoan

```
ALTER PROC [dbo].[sp_TaoTaiKhoan]
	@LGNAME VARCHAR(50),
	@PASS VARCHAR(50),
	@USERNAME INT,
	@ROLE VARCHAR(50)
AS
BEGIN
  DECLARE @RET INT
  EXEC @RET= sys.sp_addlogin @LGNAME, @PASS,'QLDSV'                     

  IF (@RET =1)  -- LOGIN NAME BI TRUNG
     RETURN 1

  EXEC @RET= sys.sp_grantdbaccess @LGNAME, @USERNAME
  IF (@RET =1)  -- USER  NAME BI TRUNG
  BEGIN
       EXEC sys.sp_droplogin @LGNAME
       RETURN 2
  END
  EXEC sp_addrolemember @ROLE, @USERNAME

  IF @ROLE= 'PGV' 
	BEGIN
		EXEC sp_addsrvrolemember @LGNAME, 'sysadmin'
		EXEC sp_addsrvrolemember @LGNAME, 'SecurityAdmin'
	END

  IF @ROLE= 'KHOA'
	BEGIN 
		EXEC sp_addsrvrolemember @LGNAME, 'SecurityAdmin'
	END
RETURN 0 --thanh cong
END
```

# sp_LayDsGiaoVienTheoTenKhoa
```
Create PROCEDURE [dbo].[sp_LayDsGiaoVienTheoTenKhoa] @TenKhoa NVARCHAR(50)
AS
	DECLARE @maKhoa NVARCHAR(10)
	SET @maKhoa = (SELECT dbo.KHOA.MAKH FROM dbo.KHOA WHERE TENKH = @TenKhoa)
	PRINT @maKhoa
	IF (@maKhoa IS NOT NULL and @maKhoa <> '')
		BEGIN
			SELECT dbo.GIAOVIEN.MAGV, dbo.GIAOVIEN.TEN FROM dbo.GIAOVIEN WHERE MAKH = @maKhoa
		END
	ELSE
		BEGIN
			SET @maKhoa = (SELECT MAKH FROM LINK_QLDSV.QLDSV.dbo.KHOA WHERE TENKH = @TenKhoa)
            IF (@maKhoa IS NOT NULL and @maKhoa <> '')
				BEGIN
					SELECT MAGV, TEN FROM LINK_QLDSV.QLDSV.dbo.GIAOVIEN WHERE MAKH = @maKhoa
				END
		END
```