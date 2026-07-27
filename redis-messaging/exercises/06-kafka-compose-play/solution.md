# Đáp án 06

```bash
C=redis-messaging/exercises
docker compose -f $C/_shared/compose.redpanda.yaml exec redpanda \
  rpk topic create orders -p 3

# produce (gõ dòng, Ctrl+D kết thúc; -k set key)
docker compose -f $C/_shared/compose.redpanda.yaml exec -it redpanda \
  rpk topic produce orders -k user-1
# ... nhập vài dòng, rồi lặp với -k user-2

docker compose -f $C/_shared/compose.redpanda.yaml exec -it redpanda \
  rpk topic consume orders -g g1 -o start

# 2 terminal cùng group:
rpk topic consume orders -g g2
```

Cùng key → hash → **cùng partition** → thứ tự theo key (trong 1 partition).  
2 consumer cùng group → mỗi partition tối đa 1 consumer active trong group.
