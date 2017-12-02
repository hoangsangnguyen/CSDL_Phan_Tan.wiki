# sp_KiemTraTaiKhoanDaDangKy

```
CREATE PROCEDURE [dbo].[sp_KiemTraTaiKhoanDaDangKy] @TENUSER NCHAR(10)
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
	ELSE IF (EXISTS(SELECT MAGV FROM LINK_QLDSV.QLDSV.dbo.GIAOVIEN WHERE GIAOVIEN.MAGV = @TENUSER))
	BEGIN
		IF EXISTS (SELECT USERNAME = @TENUSER
		   FROM LINK_QLDSV.QLDSV.sys.sysusers 
		   WHERE UID = (SELECT GROUPUID 
						 FROM LINK_QLDSV.QLDSV.SYS.SYSMEMBERS 
					   WHERE MEMBERUID= (SELECT UID FROM LINK_QLDSV.QLDSV.sys.sysusers  WHERE NAME=@TENUSER)))
			RETURN 1 -- TON TAI
		ELSE 
			RETURN 0 -- CHUA TON TAI
	END

	RETURN -1 --KHONG CO ID
END

```

# sp_TaoTaiKhoan

```
CREATE PROCEDURE [dbo].[sp_TaoTaiKhoan] @LGNAME VARCHAR(50),
  @PASS VARCHAR(50),
  @USERNAME VARCHAR(50),
  @ROLE VARCHAR(50)
AS
  DECLARE @RET INT
  EXEC @RET= SP_ADDLOGIN @LGNAME, @PASS,'QLDSV'
   EXEC @RET= SP_DEFAULTDB @LGNAME, 'QLDSV'
  IF (@RET = 1)  -- LOGIN NAME BI TRUNG
     RETURN 1

  EXEC @RET= SP_GRANTDBACCESS @LGNAME, @USERNAME
  IF (@RET =1)  -- USER  NAME BI TRUNG
  BEGIN
       EXEC SP_DROPLOGIN @LGNAME
       RETURN 2
  END
  IF(@ROLE ='PGV')
  BEGIN
  EXEC sp_addsrvrolemember @LGNAME ,'sysadmin'
  EXEC sp_addsrvrolemember @LGNAME ,'SecurityAdmin'
  EXEC sp_addsrvrolemember @LGNAME ,'DBCreator'
  EXEC sp_addsrvrolemember @LGNAME ,'ProcessAdmin'
  EXEC sp_addrolemember 'PGV', @USERNAME
  END
  ELSE IF(@ROLE='KHOA')
  BEGIN
	EXEC sp_addrolemember 'KHOA', @USERNAME
	EXEC sp_addsrvrolemember @LGNAME ,'sysadmin'
	EXEC sp_addsrvrolemember @LGNAME ,'SecurityAdmin'
	EXEC sp_addsrvrolemember @LGNAME ,'ProcessAdmin'
  END
  ELSE IF(@ROLE='USER')
  BEGIN
	EXEC sp_addrolemember 'USER', @USERNAME
	EXEC sp_addsrvrolemember @LGNAME ,'ProcessAdmin'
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