# Bài 14 — Docker multi-stage + GitHub Actions

**★★☆** · ~2 giờ · Lý thuyết 16 · Nền [docker](../../../docker/) · [devops](../../../devops/)

## Yêu cầu

1. Dockerfile multi-stage:  
   - stage `build`: `sdk:8.0` (hoặc 9), copy `.csproj` → restore → publish Release  
   - stage `final`: `aspnet:8.0`, copy publish, `ASPNETCORE_URLS=http://+:8080`, EXPOSE 8080  
2. `.dockerignore` có `bin/`, `obj/`, `.git`.  
3. `compose.yaml`: api + postgres (+ redis nếu có), env `ConnectionStrings__Default=…`.  
4. Health: `GET /health` → 200.  
5. GitHub Actions workflow:  
   - setup-dotnet  
   - `dotnet restore` / `build` / `test`  
   - (optional) build-push image  
6. `my-answer.md`: vì sao copy csproj trước source; vì sao final không dùng image SDK.

## Acceptance

- [ ] `docker build` + `compose up` + curl health OK  
- [ ] Workflow YAML hợp lệ  
- [ ] Image final không chứa SDK (giải thích / ước lượng)  

[`solution.md`](./solution.md)
