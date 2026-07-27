# 11 — Spring Security JWT

## Password

```java
@Bean
PasswordEncoder passwordEncoder() {
  return new BCryptPasswordEncoder();
}
```

## SecurityFilterChain (Boot 3)

```java
@Bean
SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
  http.csrf(csrf -> csrf.disable())
      .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
      .authorizeHttpRequests(auth -> auth
          .requestMatchers("/api/auth/**", "/actuator/health").permitAll()
          .requestMatchers(HttpMethod.DELETE, "/api/products/**").hasRole("ADMIN")
          .anyRequest().authenticated())
      .oauth2ResourceServer(oauth -> oauth.jwt(Customizer.withDefaults()));
  // hoặc JWT filter tự viết
  return http.build();
}
```

## Ownership

Trong service: so sánh `order.getUserId()` với `Authentication.getName()` / principal id.

```java
@PreAuthorize("hasRole('ADMIN') or #userId == principal.id")
```

## Checklist

- [ ] BCrypt + JWT resource server hoặc filter  
- [ ] Role ADMIN  
- [ ] 401 vs 403  
- [ ] Ownership  

→ [12 — Testing](../12-testing/theory.md)
