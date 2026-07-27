# Đáp án 09

`bcrypt.hash` + `jwt.sign({ sub, role })`. Middleware verify. `403` nếu role/ownership sai; `401` nếu thiếu/sai token.
