# 04 — GitHub Actions

File: `.github/workflows/*.yml`

---

## 1. Skeleton

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: "22"
          cache: npm

      - name: Install
        run: npm ci

      - name: Test
        run: npm test
```

---

## 2. `uses` vs `run`

- `uses: actions/checkout@v4` — action có sẵn  
- `run: npm test` — shell trên runner  

---

## 3. Secrets

Repo → Settings → Secrets → `DOCKER_PASSWORD`, `DATABASE_URL` (cẩn thận).

```yaml
- name: Login
  run: echo "${{ secrets.REGISTRY_TOKEN }}" | docker login ghcr.io -u USER --password-stdin
```

**Không** `echo` secret ra log cố ý. Masking có nhưng đừng lạm.

---

## 4. Job phụ thuộc

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps: [...]
  docker:
    needs: test
    runs-on: ubuntu-latest
    steps: [...]
```

---

## 5. Matrix (biết)

```yaml
strategy:
  matrix:
    node: [20, 22]
```

Chạy test nhiều version.

---

## 6. Permissions (GHCR)

```yaml
permissions:
  contents: read
  packages: write
```

---

## Checklist

- [ ] Viết workflow test Node  
- [ ] Biết secrets + needs  
- [ ] Pin action version  

→ [05 — CI Docker registry](../05-cicd-docker-registry/theory.md)
