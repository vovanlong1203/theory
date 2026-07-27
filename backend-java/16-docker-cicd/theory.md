# 16 — Docker & CI (Java)

```dockerfile
FROM eclipse-temurin:21-jdk-alpine AS build
WORKDIR /src
COPY mvnw pom.xml ./
COPY .mvn .mvn
RUN ./mvnw -q -B dependency:go-offline
COPY src ./src
RUN ./mvnw -q -B -DskipTests package

FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=build /src/target/*.jar app.jar
USER 1000
EXPOSE 8080
ENTRYPOINT ["java","-jar","/app/app.jar"]
```

```yaml
# Actions
- uses: actions/setup-java@v4
  with: { distribution: temurin, java-version: "21", cache: maven }
- run: ./mvnw -B test
```

Env: `SPRING_DATASOURCE_URL`, `SPRING_DATA_REDIS_HOST`.

## Checklist

- [ ] Multi-stage JDK→JRE  
- [ ] CI test  
- [ ] Compose api+db  

→ [17 — Interview](../17-interview-qa/theory.md)
