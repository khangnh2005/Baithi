# Baithi - ASP.NET Core MVC (.NET 8.0)

Project ASP.NET Core MVC không sử dụng database, được tạo bằng lệnh:

```powershell
dotnet new mvc -n Baithi -f net8.0
```

- **GitHub Repo:** https://github.com/khangnh2005/Baithi
- **Live Vercel URL:** https://baithi-seven.vercel.app/

## Chạy thử ở local

```powershell
dotnet run
```

Hoặc build & publish bản Release:

```powershell
dotnet build -c Release
dotnet publish -c Release -o ./publish
```

## Cấu hình GitHub Actions CI/CD (Vercel Container Deploy)

Workflow nằm tại `.github/workflows/deploy.yml`, tự động chạy mỗi khi push lên nhánh `main` (hoặc chạy thủ công qua `workflow_dispatch`):
1. Restore, build (`Release`) và publish ứng dụng .NET 8.0.
2. Gọi Deploy Hook (`VERCEL_DEPLOY_HOOK`) để Vercel tự động build container từ `Dockerfile.vercel` (`vercel.json`: `"framework": "container"`) và triển khai bản Production.

Trong repo GitHub, vào **Settings → Secrets and variables → Actions → New repository secret** và thêm:

| Secret Name | Bắt buộc | Mô tả |
| --- | --- | --- |
| `VERCEL_DEPLOY_HOOK` | Có | URL Deploy Hook từ Vercel (**Settings → Git → Deploy Hooks**) |

## Push lên GitHub

```powershell
git push -u origin main
```
