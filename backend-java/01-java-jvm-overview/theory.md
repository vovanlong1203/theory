# 01 — Java & JVM overview

## JDK vs JRE vs JVM

| | Nghĩa |
|---|--------|
| **JVM** | Chạy bytecode |
| **JRE** | JVM + libs (ít dùng riêng từ Java 11+) |
| **JDK** | Compiler `javac` + tools — **cần để dev** |

```bash
java -version     # 17 hoặc 21 LTS
javac -version
```

## Build tool

```bash
# Maven
mvn -v
mvn spring-boot:run

# Gradle
./gradlew bootRun
```

Spring Initializr: https://start.spring.io — chọn Java 17/21, Spring Boot 3.x, Web, JPA, Validation, Security, PostgreSQL.

## Layout Maven

```text
src/main/java/com/shop/api/
src/main/resources/application.yml
src/test/java/
pom.xml
```

## Checklist

- [ ] JDK 17+ chạy  
- [ ] Tạo project Spring Boot từ Initializr  
- [ ] `./mvnw spring-boot:run` hoặc Gradle tương đương  

→ [02 — Java language](../02-java-language-essentials/theory.md)
