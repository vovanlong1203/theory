# Đáp án 14

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY Lab14.Api/*.csproj Lab14.Api/
RUN dotnet restore Lab14.Api/Lab14.Api.csproj
COPY . .
RUN dotnet publish Lab14.Api -c Release -o /app/publish --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS final
WORKDIR /app
COPY --from=build /app/publish .
ENV ASPNETCORE_URLS=http://+:8080
EXPOSE 8080
ENTRYPOINT ["dotnet", "Lab14.Api.dll"]
```

```yaml
# .github/workflows/ci.yml
name: ci
on: [push, pull_request]
jobs:
  build-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with: { dotnet-version: "8.0.x" }
      - run: dotnet restore
      - run: dotnet build --no-restore -c Release
      - run: dotnet test --no-build -c Release
```

**Copy csproj trước:** layer `restore` cache khi chỉ đổi code.  
**aspnet không sdk:** image nhỏ hơn, không cần compiler trên prod, bề mặt tấn công hẹp hơn.
