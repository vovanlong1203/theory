# Đáp án 04

```bash
docker volume create pgdata
docker run --name pg -d \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=minishop \
  -v pgdata:/var/lib/postgresql/data \
  -p 5432:5432 postgres:16-alpine

docker exec -it pg psql -U postgres -d minishop \
  -c "CREATE TABLE notes(id serial primary key, body text); INSERT INTO notes(body) VALUES ('hello');"

docker rm -f pg

docker run --name pg -d \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=minishop \
  -v pgdata:/var/lib/postgresql/data \
  -p 5432:5432 postgres:16-alpine

docker exec -it pg psql -U postgres -d minishop -c "SELECT * FROM notes;"
```

Data nằm volume, không nằm writable layer container đã xóa.
