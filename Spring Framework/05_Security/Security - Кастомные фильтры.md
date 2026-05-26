  
**Способ защиты контроллеров через собственные фильтры — самый низкоуровневый и гибкий.**
## Определение

Фильтр — это компонент, который перехватывает HTTP-запрос **до того, как он попадёт в контроллер**, и может:
- Проверить права
- Изменить запрос/ответ
- Прервать обработку (вернуть 401, 403,  [[Редирект|редирект]])
- Добавить свои заголовки
## Базовая структура фильтра

```java
@Component
public class CustomSecurityFilter extends OncePerRequestFilter {
    
    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain chain) throws IOException, ServletException {
        
        // 1. Логика ДО прохода по цепочке
        String path = request.getRequestURI();
        
        // 2. Проверка прав
        if (path.startsWith("/admin/")) {
            Authentication auth = SecurityContextHolder.getContext().getAuthentication();
            
            if (auth == null || !auth.isAuthenticated()) {
                response.sendError(HttpServletResponse.SC_UNAUTHORIZED, "Not authenticated");
                return;  // Прерываем цепочку
            }
            
            boolean isAdmin = auth.getAuthorities().stream()
                .anyMatch(a -> a.getAuthority().equals("ROLE_ADMIN"));
            
            if (!isAdmin) {
                response.sendError(HttpServletResponse.SC_FORBIDDEN, "Admin access required");
                return;
            }
        }
        
        // 3. Передаём запрос дальше по цепочке
        chain.doFilter(request, response);
        
        // 4. Логика ПОСЛЕ прохода (редко используется)
        System.out.println("Response status: " + response.getStatus());
    }
}
```
## Почему OncePerRequestFilter?

```java
// Обычный Filter может быть вызван несколько раз за один запрос
// (например, при внутренних forward/dispatcher)
// OncePerRequestFilter гарантирует:
// ✅ Один вызов на запрос
// ✅ Работает во всех контейнерах сервлетов
```
## Регистрация фильтра в Spring Security

### Способ 1: Через @Component (автоматически)

```java
@Component  // Spring сам найдёт и добавит в цепочку
public class CustomSecurityFilter extends OncePerRequestFilter {
    // ...
}
```
### Способ 2: Явно через HttpSecurity

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http,
                                           CustomSecurityFilter customFilter) throws Exception {
        http
            .addFilterBefore(customFilter, UsernamePasswordAuthenticationFilter.class)
            // ИЛИ
            .addFilterAfter(customFilter, BasicAuthenticationFilter.class)
            // ИЛИ
            .addFilterAt(customFilter, BasicAuthenticationFilter.class);
        
        return http.build();
    }
}
```
### Позиции фильтров (порядок важен!)

|Метод|Значение|
|---|---|
|`addFilterBefore(f, X.class)`|До фильтра X|
|`addFilterAfter(f, X.class)`|После фильтра X|
|`addFilterAt(f, X.class)`|На позицию X (замена)|

### Стандартные фильтры Spring Security (порядок)

1. DisableEncodeUrlFilter
2. WebAsyncManagerIntegrationFilter
3. SecurityContextHolderFilter (или SecurityContextPersistenceFilter)
4. HeaderWriterFilter
5. CsrfFilter
6. LogoutFilter
7. UsernamePasswordAuthenticationFilter  ← сюда вставляют кастомные
8. BasicAuthenticationFilter
9. RequestCacheAwareFilter
10. SecurityContextHolderAwareRequestFilter
11. AnonymousAuthenticationFilter
12. SessionManagementFilter
13. ExceptionTranslationFilter
14. FilterSecurityInterceptor  ← последний (проверяет URL-правила)

## Пример: фильтр для проверки API-ключа

```java
@Component
public class ApiKeyFilter extends OncePerRequestFilter {
    
    @Value("${api.key:my-secret-key}")
    private String validApiKey;
    
    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain chain) throws IOException, ServletException {
        
        String path = request.getRequestURI();
        
        // Пропускаем публичные эндпоинты
        if (path.startsWith("/public/")) {
            chain.doFilter(request, response);
            return;
        }
        
        // Берём API-ключ из заголовка
        String apiKey = request.getHeader("X-API-Key");
        
        if (apiKey == null || !apiKey.equals(validApiKey)) {
            response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
            response.setContentType("application/json");
            response.getWriter().write("{\"error\":\"Invalid or missing API key\"}");
            return;
        }
        
        // Можно добавить атрибут в request для контроллера
        request.setAttribute("apiKeyValid", true);
        
        chain.doFilter(request, response);
    }
}
```
## Пример: фильтр для логирования

```java
@Component
@Slf4j
public class LoggingFilter extends OncePerRequestFilter {
    
    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain chain) throws IOException, ServletException {
        
        long startTime = System.currentTimeMillis();
        String uri = request.getRequestURI();
        String method = request.getMethod();
        
        log.info("Request: {} {}", method, uri);
        
        try {
            chain.doFilter(request, response);
        } finally {
            long duration = System.currentTimeMillis() - startTime;
            log.info("Response: {} {} - {} ms - Status: {}", 
                     method, uri, duration, response.getStatus());
        }
    }
}
```
## Пример: фильтр для добавления пользователя в контекст из JWT

```java
@Component
public class JwtAuthenticationFilter extends OncePerRequestFilter {
    
    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain chain) throws IOException, ServletException {
        
        String header = request.getHeader("Authorization");
        
        if (header != null && header.startsWith("Bearer ")) {
            String token = header.substring(7);
            
            try {
                String username = parseJwtAndGetUsername(token);
                List<GrantedAuthority> authorities = getAuthoritiesFromToken(token);
                
                Authentication auth = new UsernamePasswordAuthenticationToken(
                    username, null, authorities
                );
                
                SecurityContextHolder.getContext().setAuthentication(auth);
                
            } catch (Exception e) {
                response.sendError(HttpServletResponse.SC_UNAUTHORIZED, "Invalid token");
                return;
            }
        }
        
        chain.doFilter(request, response);
    }
}
```
## Сравнение всех способов

|Аспект|Аннотации|URL-конфиг|Программно|Фильтры|
|---|---|---|---|---|
|Уровень|Метод|URL|Внутри метода|HTTP-запрос|
|Гибкость|Средняя|Низкая|Высокая|Макс.|
|Сложность|Низкая|Низкая|Средняя|Высокая|
|Доступ до контроллера|Нет|Да|Нет|Да|
|Может изменить запрос|Нет|Нет|Нет|Да|
|Когда использовать|Обычная защита|Глобальные правила|Бизнес-логика|Низкоуровневые задачи|

## Преимущества

- ✅ Полный контроль над запросом/ответом
- ✅ Можно добавить логирование, аудит
- ✅ Можно обрабатывать кастомные заголовки (API-key, JWT)
- ✅ Работает до того, как запрос попадёт в контроллер

## Недостатки

- ❌ Сложность (нужно понимать цепочку фильтров)
- ❌ Легко нарушить порядок фильтров
- ❌ Много boilerplate кода
- ❌ Трудно тестировать

## Связанные понятия

- [[Security - URL-конфигурация (HttpSecurity)]]
- [[Security - Аннотации (PreAuthorize)]]
- [[FilterChainProxy]]
- [[OncePerRequestFilter]]

## Типичные вопросы на собеседовании

1. В чем разница между обычным Filter и OncePerRequestFilter?
2. Как добавить свой фильтр в цепочку Spring Security?
3. В каком порядке выполняются фильтры?
4. Что произойдёт, если не вызвать `chain.doFilter()`?
5. Как прервать обработку запроса и вернуть ответ из фильтра?
6. Какой фильтр в Spring Security самый последний?
7. Можно ли в фильтре изменить тело запроса или ответа?