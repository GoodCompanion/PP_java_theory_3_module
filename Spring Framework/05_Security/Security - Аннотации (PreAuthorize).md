**Способ защиты контроллеров через аннотации над методами.**
## Что нужно включить сначала

```java
@Configuration
@EnableMethodSecurity  // Spring Security 5.6+
public class SecurityConfig {
    // Можно оставить пустым
}
```


Для старых версий:

```java

@Configuration
@EnableGlobalMethodSecurity(prePostEnabled = true)  // Spring Security 5.5 и ниже
public class SecurityConfig { }
```
## Основные аннотации

|Аннотация|Когда проверяет|Когда использовать|
|---|---|---|
|`@PreAuthorize`|**ДО** выполнения метода|90% случаев — стандартная проверка|
|`@PostAuthorize`|**ПОСЛЕ** выполнения метода|Когда нужно проверить результат|
|`@Secured`|ДО выполнения|Устаревший вариант (только роли)|

## Примеры в контроллере

### 1. Только для ADMIN

```java
@GetMapping("/admin")
@PreAuthorize("hasRole('ADMIN')")
public String adminPage() {
    return "Admin only";
}
```
### 2. ADMIN или USER

```java
@GetMapping("/dashboard")
@PreAuthorize("hasAnyRole('ADMIN', 'USER')")
public String dashboard() {
    return "Dashboard";
}
```
### 3. Проверка конкретного права

```java
@GetMapping("/write")
@PreAuthorize("hasAuthority('WRITE_PRIVILEGE')")
public String write() {
    return "Write allowed";
}
```
### 4. Сложное условие (SpEL)

```java
@GetMapping("/user/{id}")
@PreAuthorize("hasRole('ADMIN') or #id == authentication.principal.id")
public String getUser(@PathVariable Long id) {
    return "User " + id;
}
```
### 5. Проверка после выполнения

```java
@GetMapping("/my-profile")
@PostAuthorize("returnObject.username == authentication.name")
public UserProfile getMyProfile() {
    return userService.findByUsername(getCurrentUser());
}
```
## Доступные выражения (SpEL)

|Выражение|Пример|Что проверяет|
|---|---|---|
|`hasRole('ROLE')`|`hasRole('ADMIN')`|Есть роль (добавляет `ROLE_` автоматически)|
|`hasAnyRole('R1','R2')`|`hasAnyRole('ADMIN','USER')`|Есть хотя бы одна из ролей|
|`hasAuthority('AUTH')`|`hasAuthority('WRITE')`|Есть конкретное право|
|`hasAnyAuthority('A1','A2')`|`hasAnyAuthority('READ','WRITE')`|Есть хотя бы одно из прав|
|`isAuthenticated()`|`isAuthenticated()`|Пользователь аутентифицирован|
|`isAnonymous()`|`isAnonymous()`|Пользователь не аутентифицирован|
|`authentication`|`authentication.name`|Объект Authentication|
|`principal`|`principal.username`|UserDetails пользователя|
|`#paramName`|`#id`|Параметр метода|

## Под капотом


Вызов метода контроллера
AOP-перехватчик (MethodSecurityInterceptor)
         ↓
Читает аннотацию @PreAuthorize
         ↓
Достаёт из SecurityContextHolder объект Authentication
         ↓
Вычисляет SpEL-выражение
         ↓
Если TRUE → выполняет метод
Если FALSE → AccessDeniedException (403)

## Преимущества

- ✅ Гибкость (SpEL выражения)
- ✅ Читаемость (видно сразу над методом)
- ✅ Работает на любых Spring-бинах (не только контроллеры)
- ✅ Можно проверять параметры метода

## Недостатки

- ❌ Нужно включать отдельно (`@EnableMethodSecurity`)
- ❌ Не работает для статических ресурсов (CSS, JS)
- ❌ Чуть медленнее URL-конфигурации (AOP overhead)

## Ошибки новичков

> [!warning]  
> Забыл включить `@EnableMethodSecurity` → Аннотации игнорируются!

> [!warning]  
> Путает `hasRole('ADMIN')` и `hasAuthority('ADMIN')`:
> 
> - `hasRole('ADMIN')` → ищет `ROLE_ADMIN`
>     
> - `hasAuthority('ADMIN')` → ищет `ADMIN` (без префикса)
>     

## Связанные понятия

- [[Security - URL-конфигурация (HttpSecurity)]]
- [[Security - Программная проверка]]
- [[Security - Кастомные фильтры]]
- [[GrantedAuthority]]

## Типичные вопросы на собеседовании

1. Какую аннотацию нужно добавить в конфигурацию, чтобы заработал `@PreAuthorize`?
2. Чем отличается `@PreAuthorize` от `@PostAuthorize`?
3. Можно ли использовать `@PreAuthorize` на сервисе, а не на контроллере?
4. Что такое SpEL в контексте Spring Security?
5. Как в `@PreAuthorize` обратиться к параметру метода?
6. Как проверить, что пользователь имеет роль ADMIN ИЛИ является владельцем ресурса?