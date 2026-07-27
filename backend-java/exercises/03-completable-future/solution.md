# Đáp án 03

```java
var a = CompletableFuture.supplyAsync(() -> sleepRet("a"));
var b = CompletableFuture.supplyAsync(() -> sleepRet("b"));
CompletableFuture.allOf(a, b).join();
```
