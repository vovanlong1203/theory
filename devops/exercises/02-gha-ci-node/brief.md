# Bài 02 — GitHub Actions CI Node

Trong repo (có thể repo nhỏ hoặc folder demo):

1. `.github/workflows/ci.yml`  
2. Trigger: `push` + `pull_request` vào `main`  
3. Steps: checkout, setup-node 22 + cache npm, `npm ci`, `npm test` (script test tối thiểu `echo ok` hoặc vitest 1 test)  
4. Pin `actions/checkout@v4`, `setup-node@v4`  
5. Push lên GitHub và chụp/run workflow xanh (hoặc `act` nếu dùng local — optional)

[`solution.md`](./solution.md)
