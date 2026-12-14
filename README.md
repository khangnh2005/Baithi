# Baithi - ASP.NET Core MVC (.NET 8.0)

Project ASP.NET Core MVC không sử dụng database, được tạo bằng lệnh:

```powershell
dotnet new mvc -n Baithi -f net8.0
```

## Chạy thử ở local

```powershell
dotnet run
```

Hoặc build & publish bản Release:

```powershell
dotnet build -c Release
dotnet publish -c Release -o ./publish
```

## Cấu hình GitHub Actions CI/CD (FTP Hosting)

Workflow nằm tại `.github/workflows/deploy.yml`, tự động chạy mỗi khi push lên nhánh `main` (hoặc chạy thủ công qua `workflow_dispatch`).

Trong repo GitHub, vào **Settings → Secrets and variables → Actions → New repository secret** và thêm các biến sau:

| Secret Name | Bắt buộc | Mô tả | Ví dụ (Somee.com) |
| --- | --- | --- | --- |
| `FTP_SERVER` | Có | Địa chỉ FTP server | `ftp.somee.com` |
| `FTP_USERNAME` | Có | Tài khoản FTP | `ten_tai_khoan` |
| `FTP_PASSWORD` | Có | Mật khẩu FTP | `mat_khau_ftp` |
| `FTP_SERVER_DIR` | Tùy chọn | Thư mục gốc trên hosting (mặc định `./`) | `/www.tenweb.somee.com/` |

## Push lên GitHub

```powershell
git remote add origin https://github.com/<github-username>/Baithi.git
git branch -M main
git push -u origin main
```
