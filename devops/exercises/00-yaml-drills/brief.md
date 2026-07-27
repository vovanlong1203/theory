# Bài 00 — YAML drills

Viết file `drills.yaml` gồm:

1. Map `app`: `name`, `port` (số), `debug` (bool).  
2. List `features` 3 string.  
3. List of maps `env` với `name` + `value` (value port quote `"3000"`).  
4. Multiline `readme` dùng `|`.  

Validate bằng VS Code / `python -c "import yaml; yaml.safe_load(open('drills.yaml'))"` nếu có PyYAML.

[`solution.md`](./solution.md)
