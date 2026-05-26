
**Способ защиты на уровне URL-паттернов в конфигурации безопасности.**
## Определение

Глобальная конфигурация, которая определяет, какие URL требуют каких прав доступа. Проверка происходит **до того, как запрос дойдёт до контроллера**.
## Базовая конфигурация

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                // Публичные страницы
                .requestMatchers("/", "/home", "/login", "/register").permitAll()
                
                // Статика
                .requestMatchers("/css/**", "/js/**", "/images/**").permitAll()
                
                // Только для ADMIN
                .requestMatchers("/admin/**", "/users/**").hasRole("ADMIN")
                
                // ADMIN или USER
                .requestMatchers("/dashboard/**").hasAnyRole("ADMIN", "USER")
                
                // По конкретному праву
                .requestMatchers("/api/write/**").hasAuthority("WRITE_PRIVILEGE")
                
                // Всё остальное требует аутентификации
                .anyRequest().authenticated()
            )
            .formLogin(Customizer.withDefaults())
            .httpBasic(Customizer.withDefaults());
        
        return http.build();
    }
}
```
## Методы для авторизации

|Метод|Что делает|Пример|
|---|---|---|
|`permitAll()`|Доступно всем (включая анонимов)|`.requestMatchers("/home").permitAll()`|
|`denyAll()`|Запрещено всем|`.requestMatchers("/secret").denyAll()`|
|`authenticated()`|Только аутентифицированным|`.anyRequest().authenticated()`|
|`hasRole("ROLE")`|Только с указанной ролью|`.hasRole("ADMIN")`|
|`hasAnyRole("R1","R2")`|С любой из ролей|`.hasAnyRole("ADMIN","USER")`|
|`hasAuthority("AUTH")`|С указанным правом|`.hasAuthority("WRITE")`|
|`hasAnyAuthority("A1","A2")`|С любым из прав|`.hasAnyAuthority("READ","WRITE")`|
|`access("SpEL")`|Сложное выражение SpEL|`.access("hasRole('ADMIN') and isAuthenticated()")`|

## Порядок важен (от частного к общему!)

```java
// 🔴 ПЛОХО — широкий паттерн перехватит раньше
.requestMatchers("/admin/**").hasRole("ADMIN")
.requestMatchers("/admin/settings/**").hasRole("SUPER_ADMIN")  // НЕ СРАБОТАЕТ!
// ✅ ХОРОШО — сначала узкие, потом широкие
.requestMatchers("/admin/settings/**").hasRole("SUPER_ADMIN")
.requestMatchers("/admin/**").hasRole("ADMIN")
.requestMatchers("/**").authenticated()
```
## requestMatchers против antMatchers

|Метод|Что делает|Актуальность|
|---|---|---|
|`antMatchers()`|Старый синтаксис (AntPathMatcher)|Устаревший|
|`mvcMatchers()`|Работает как @RequestMapping|Устаревший|
|`requestMatchers()`|Новый, универсальный|**Актуальный**|

## Примеры паттернов

```java
// Точное совпадение
.requestMatchers("/admin").hasRole("ADMIN")
// Все, что начинается с /admin/
.requestMatchers("/admin/**").hasRole("ADMIN")
// С параметрами
.requestMatchers("/user/*/edit").hasRole("ADMIN")
// Несколько путей
.requestMatchers("/login", "/register", "/forgot").permitAll()
```
## Под капотом

Запрос приходит
         ↓
FilterChainProxy (цепочка фильтров)
         ↓
FilterSecurityInterceptor (последний фильтр)
         ↓
Сравнивает URL с requestMatchers (в порядке объявления)
         ↓
Находит совпадение → проверяет права
         ↓
Если прав достаточно → пропускает к контроллеру
Если нет → 403 Forbidden

## Преимущества

- ✅ Не нужно ставить аннотации на каждый метод
- ✅ Работает для статических ресурсов
- ✅ Легко видеть все правила в одном месте
- ✅ Быстрее аннотаций (нет AOP)

## Недостатки

- ❌ Только по URL (нельзя проверить параметры метода)
- ❌ Все правила в одном месте — может стать большим
- ❌ Нельзя использовать сложную бизнес-логику

## Комбинация с аннотациями

```java
@Configuration
@EnableMethodSecurity  // аннотации тоже включены
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public/**").permitAll()  // URL-защита
                .anyRequest().authenticated()
            );
        return http.build();
    }
}
@RestController
public class MyController {
    
    @GetMapping("/api/data")
    @PreAuthorize("hasRole('ADMIN')")  // Аннотация — дополнительная защита
    public String getData() {
        return "data";
    }
}
```
## Связанные понятия

- [[Security - Аннотации (PreAuthorize)]]
- [[Security - Программная проверка]]
- [[Security - Кастомные фильтры]]
- [[FilterSecurityInterceptor]]

## Типичные вопросы на собеседовании

1. Какой фильтр отвечает за проверку URL-правил?
2. Почему порядок `requestMatchers` важен?
3. Чем отличается `hasRole` от `hasAuthority` в конфигурации?
4. Как сделать публичный доступ к папке `/css/**`?
5. Можно ли комбинировать URL-конфигурацию с `@PreAuthorize`?
6. Что будет, если ни один `requestMatchers` не совпал с URL?